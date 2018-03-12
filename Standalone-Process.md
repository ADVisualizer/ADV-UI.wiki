- Java9 Feature
- Each JVM takes up one process. 
- You can start other processes with other JVM instances; these exist completely separate in memory, and generally are unrelated from each other. 
- [Process and Processhandle](https://www.javaworld.com/article/3176874/java-language/java-9s-other-new-enhancements-part-3.html)

# Communication
- Socket
- Write Files
- RMI
- Streams (using ProcessBuilder)

# Variante 1
```java
String[] startOptions = new String[] {"java", "-jar", "adv-root-1.0.jar"};
Process ps = Runtime.getRuntime().exec(startOptions);
ps.isAlive();

// ps.waitFor();
```

# Variante 2
```java
String[] startOptions = new String[] {"java", "-jar", "adv-root-1.0.jar"};
Process ps= new ProcessBuilder().command(startOptions).start();
ps.isAlive();

// ps.waitFor();

```

# Process Information
```java
ProcessHandle handle = ProcessHandle.current();
handle.pid();
handle.children().count();
```