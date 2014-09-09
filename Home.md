The Java TestNG plugins allows you to execute TestNG tests in a Java project.

**LATEST VERSION: 0.1.2**


# Loading the Plugin

Here is how you load this plugin:

```groovy
javaTestNG = loadPlugin(id: "org.savantbuild.plugin:java-testng:0.1.2")
```


# Settings

The Java TestNG plugin has one required setting, which specifies the Java version used to execute the tests with. The settings for the plugin are configured via the **JavaTestNGSettings** class. The **JavaTestNGPlugin** class has a field named **settings** that is the main instance of this class. Here is an example of configuring the plugin:

```groovy
javaTestNG.settings.javaVersion = "1.7"
```

This property specifies the Java version to use, but you must also configure the location of the JDK on your computer. The location of the JDK is configured in the file **~/.savant/plugins/org.savantbuild.plugin.java.properties**.

Here's an example of the **~/.savant/plugins/org.savantbuild.plugin.java.properties** file for a Mac:

```
1.6=/Library/Java/JavaVirtualMachines/1.6.0_65-b14-462.jdk/Contents/Home
1.7=/Library/Java/JavaVirtualMachines/jdk1.7.0_10.jdk/Contents/Home
1.8=/Library/Java/JavaVirtualMachines/jdk1.8.0.jdk/Contents/Home
```

This class has additional fields that allow you to configure the command-line arguments passed to the Java when it is run, the verbosity of the TestNG output, and the location of the test reports. You can refer to the JavaDoc for that class for more information.


# Executing Tests

This plugin provides a single method to run the tests. Here is an example of calling this method:

```groovy
javaTestNG.test()
```