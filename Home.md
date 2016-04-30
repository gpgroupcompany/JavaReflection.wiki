# JavaReflection:

## Intro
This is a wiki for a code lab given in GDG MichiganDevFest, April 30, 2016. It contains all the technical details for "circumventing" a password checking mechanism written in Java. Is is assumed that one has JDK installed on a machine. 


## Step 0: play with JAR
Use [this link](https://github.com/gpgroupcompany/JavaReflection/archive/master.zip) to download ZIP of this repo. There, one should find the JAR file which we shall analyze in this code lab. Unarchive the ZIP file and go the folder in a terminal.
Run it using:

`
java -jar secret.jar
` 

**Troubleshoot**: Make sure that the java bin folder is in your PATH environment variable. 
`java -version` 
may be used to verify. 
## Step 1: Debugging
JAR file is just another archive of (mainly) java class files. Unarchive it. Now we can use `jdb` to debug it.
Open a terminal and go to the main folder in which the JAR file was unarchived. You should see two folders there: `META-INF` and `demo`. 
Type:

`
java -Xdebug -Xrunjdwp:transport=dt_socket,server=y,address=7777 demo.secret.MainSecret
`

In a different terminal, type:

`
jdb -connect com.sun.jdi.SocketAttach:hostname=localhost,port=7777
`

**Note**: You can choose any port that you'd like as long as it is free and the numbers match.

Use `step` and `where` to figure out the entry point of the program. 

## Step 2: Enumerate all classes
Create a new  JAVA project.
Create `files` folder and place `secret.jar` in the folder.

We need to traverse the JAR archive and get all the .class files

    
	public static List<String> enumerateClasses(String path) throws Exception{
		List<String> names = new ArrayList<String>();
		JarFile jarFile = new JarFile(path);
		Enumeration<JarEntry> entries = jarFile.entries();
		while(entries.hasMoreElements()) {
			JarEntry entry = entries.nextElement();
			if(!entry.isDirectory() && entry.getName().endsWith(".class")) {
				String className = entry.getName().substring(0,entry.getName().length()-6);
			    className = className.replace('/', '.');
			    System.out.println(className);
			    names.add(className);
			}
		}
		jarFile.close();
		return names;
	}
    
Now we can run it in the `main` method:

    	public static void main(String[] args) throws Exception {
	        List<String> names = enumerateClasses("files/secret.jar");
        }
**Note**: We will not concentrate on proper exception handling. Just add `throws Exception` when needed.

Next, we wish to enumerate all the methods, c'tors, and fields of the classes.

## Step 3: ClassLoader

To get a class loader of the above JAR, create the following method:

	public static ClassLoader getClassLoader(String path) throws Exception {
		URL[] urls = { new URL("jar:file:" + path + "!/") };
		URLClassLoader cl = URLClassLoader.newInstance(urls);
		return cl;
	}

Add 

        ClassLoader cl = getClassLoader("files/secret.jar");

To the `main` method.


## Step 4 - Enumerate Methods and C'tors.
Now, using the class loader we can enumerate class properties, we wish to create two more methods and add the following lines to the `main` method:

		for (String name: names) {
			Class c = cl.loadClass(name);
			enumerateMethods(c);
			enumerateCtors(c);
		}
**Note:** `c` is an object for class `class`. Got it?

The following code will print the methods and the c'tors:

	public static void enumerateMethods(Class c) {
		System.out.println("Methods for:  " + c.getName());
		for (Method m : c.getDeclaredMethods()) {
			System.out.print(m.getName());
			for (Class c1 : m.getParameterTypes()) {
				System.out.print(" " + c1.getName() + " ");
			}
			System.out.print("\n");
		}
	}
	public static void enumerateCtors(Class c) {
		System.out.println("C'tors for:  " + c.getName());
		for (Constructor m : c.getDeclaredConstructors()) {
			System.out.print(m.getName());
			for (Class c1 : m.getParameterTypes()) {
				System.out.print(" " + c1.getName() + " ");
			}
			System.out.print("\n");
		}
	}

**Note:** We get all the private and public methods and c'tors which were not inherited. 

## Step 5 - Debug using breakpoints
We can see what is a good place for a breakpoint by using `javap -c demo.secret.Class2` and tracking down the strings. 

Using `jdb` as before, type:

`
stop in demo.secret.Class2.unlock
`

and then `run`.
Once we hit the breakpoint, type `where` to get the stack:


        [1] demo.secret.Class2.unlock (Class2.java:32)
        [2] demo.secret.Class2.call (Class2.java:27)
        [3] demo.secret.MainSecret$InnerClass.function1 (MainSecret.java:25)
        [4] demo.secret.MainSecret.main (MainSecret.java:12)


**Suspicion**: the `call` function may be used for initialization.

## Step 6 - Running the Program Using Reflection
The rest of the code goes to the `main` method. For simplicity, put all code in a giant `try-catch` block.
For example, let's use reflection to create an instance of the main class and then invoke the method `go(void)` of this instance.
Create an instance of the main class:

			Class MainSecretClass = cl.loadClass("demo.secret.MainSecret");
			Object mainInstace = MainSecretClass.newInstance();

Then we need to crate an object representing the method we wish to use:

			Class[] voidClassArray = new Class[0];
			Method goMethod = MainSecretClass.getMethod("go", voidClassArray);

Finally, invokation using `void` argument:

			Object [] voidObjectArray = new Object[0];
			goMethod.invoke(mainInstace, voidObjectArray);

## Step 7 - Run the Unlock function
comment out the invocation of the `go`method.
We need to create the instance and invoke the method. Create the instance using:

			Class class2 = cl.loadClass("demo.secret.Class2");
			Object class2Inst2 = class2.newInstance();

But then, we get an exception:

`Class Demo.reflection.MainClass can not access a member of class demo.secret.Class2 with modifiers "private"`

This is because the default c'tor is a private method. The class might be a singleton. 

So we need to invoke the constructor directly after changing accecibility. Then invoke the unlock method:

			Class class2 = cl.loadClass("demo.secret.Class2");
			Constructor constructor =  class2.getDeclaredConstructor(voidClassArray);
			//Unaccessible c'tor? probably a singleton
			constructor.setAccessible(true);	
			Object class2Inst = constructor.newInstance();			
			Method unlockMethod = class2.getMethod("unlock", voidClassArray);
			unlockMethod.invoke(class2Inst, voidObjectArray);


We get `Error - uninit class`. OK, that progress....

##Step 8 - Init using Call
comment out the invocation of the `unlock` method.
Now we can init using the `call` method:

			Class[] oneStringArray = new Class[1];
			oneStringArray[0]=String.class;
			Object[] oneStringInput = new Object[1];
			oneStringInput[0] = new String("abc");
			Method callMethod = class2.getMethod("call",oneStringArray);
			callMethod.invoke(class2Inst, oneStringInput);

We get:

`Error - password incorrect`

## Step 9 - Enumerate Fields and Creating Hash
Enumerate using a new method:

	public static void enumerateFields(Class c) {
		System.out.println("Fields for:  " + c.getName());
		for (Field m : c.getDeclaredFields()) {
			System.out.print(m.getName());
			System.out.print(" " + m.getType());
			
			System.out.print("\n");
		}
	}

Then add it to the `for` loop and the top of the `main`, so it looks like:

		for (String name: names) {
			Class c = cl.loadClass(name);
			enumerateMethods(c);
			enumerateCtors(c);
			enumerateFields(c);
		}


Now, we can guess that the password is compared to `HASHED`.
So create new hashed string using one of the methods from the main class:

			Method hashMethod = MainSecretClass.getMethod("hash", oneStringArray);
			String result = (String) hashMethod.invoke(null, oneStringInput);
			
			Field hasedField = class2.getDeclaredField("HASHED");
			hasedField.setAccessible(true);
			hasedField.set(class2Inst,result);

**Note**: By naming convention, `HASHED` is probably static, so we can set it using `null` as the instance.

## Step 10 - Break the Code!

Now, just invoke `call` using the input we used for the hashed string:

			callMethod.invoke(class2Inst, oneStringInput);


## - Misc

The complete list of Imports:

    import java.lang.reflect.Constructor;
    import java.lang.reflect.Field;
    import java.lang.reflect.Method;
    import java.net.URL;
    import java.net.URLClassLoader;
    import java.util.ArrayList;
    import java.util.Enumeration;
    import java.util.List;
    import java.util.jar.JarEntry;
    import java.util.jar.JarFile;
