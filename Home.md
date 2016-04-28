# JavaReflection:

## Step 0: play with JAR
Use [this link](https://github.com/gpgroupcompany/JavaReflection/archive/master.zip) to download ZIP of this repo. There one should find the JAR file which we shall analyze in this code lab. Unarchive the ZIP file and go the folder in a terminal.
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
java -Xdebug -Xrunjdwp:transport=dt_socket,server=y,address=4571 demo.secret.MainSecret
`

In a different terminal, type:

`
jdb -connect com.sun.jdi.SocketAttach:hostname=localhost,port=4571
`

**note**: You can choose any port that you'd like as long as it is free and the numbers match.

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
Next, we wish to enumerate all the methods, c'tors and fields of the classes.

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
**note:** `c` is an object for class `class`. Got it?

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
		for (Constructor<?> m : c.getDeclaredConstructors()) {
			System.out.print(m.getName());
			for (Class c1 : m.getParameterTypes()) {
				System.out.print(" " + c1.getName() + " ");
			}
			System.out.print("\n");
		}
	}

**note:** We get all the private and public methods and c'tor which were not inherited. 