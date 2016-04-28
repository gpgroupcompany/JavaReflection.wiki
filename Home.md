# JavaReflection:

## Step 0:
Use [this link](https://github.com/gpgroupcompany/JavaReflection/archive/master.zip) to download ZIP of this repo. There one should find the JAR file which we shall analyze in this code lab. Unarchive the ZIP file and go the folder in a terminal.
Run it using:

`
java -jar secret.jar
` 

**Troubleshoot**: Make sure that the java bin folder is in your PATH environment variable. 
`java -version` 
may be used to verify. 
## Step 1:
JAR file is just another archive of (mainly) java class files. Unarchive it. Now we can use `jdb` to debug it.
Open a terminal and go to the main folder in which the JAR file was unarchived. You shuold see two folders there: `META-INF` and `demo`. 
Type:

`
java -Xdebug -Xrunjdwp:transport=dt_socket,server=y,address=4571 demo.secret.MainSecret
`

In a different terminal, type:

`
jdb -connect com.sun.jdi.SocketAttach:hostname=localhost,port=4571
`

**note**: You can choose any port that you'd like as long as it is free and the numbers match.