Welcome to the LightningStorage wiki!

This is the official wiki to learn everything about this powerful library.
The Wiki is designed to make it as easy as possible for you to learn
how to use **LightningStorage** to improve the way you store data.
<br>

### Table of contents:
> - Setting up (covered here)
>
> Learn basic stuff:
> - [FileTypes](https://github.com/JavaFactoryDev/LightningStorage/wiki/FileTypes) (Which filetypes are supported. When to use which one?) <br>
> - [Usage](https://github.com/JavaFactoryDev/LightningStorage/wiki/usage) (Generic usage for all filetypes.) <br>
>
> More advanced stuff:
> - [Serializable's](https://github.com/JavaFactoryDev/LightningStorage/wiki/Serializables) (How to register serilizables)<br>
> - [Time-Saver](https://github.com/JavaFactoryDev/LightningStorage/wiki/Time-Saver) (Read 5 minutes to save hours of time & tons of boilerplate code.) <br>
> - [Performance-Saver](https://github.com/JavaFactoryDev/LightningStorage/wiki/Performance-Saver) (Maximum performance for your application!) <br>
> - [Internal Explanation](https://github.com/JavaFactoryDev/LightningStorage/wiki/Explanation's-&-Deeper-understanding)(Learning always helps;) ) <br>

### Setting up:
**You can check out the latest builds [here](https://github.com/JavaFactoryDev/LightningStorage/releases):** 
<br>
<br>
![](https://www.bilder-upload.eu/upload/c3d3e3-1577809880.png)

<br>

1. Place this in your repository-section: 

```xml
<!-- JitPack-Repo -->
<repository>
  <id>jitpack.io</id>
  <url>https://jitpack.io</url>
</repository>
```       


2. Place this in your dependency-section: 

Version:
Find the latest version of LightningStorage [here](https://jitpack.io/#javafactorydev/lightningstorage)

Maven:

```xml
<dependency>
  <groupId>com.github.JavaFactoryDev</groupId>
  <artifactId>LightningStorage</artifactId> 
  <version>VERSION <!-- Replace me with the current version --></version> 
</dependency>
```       

Gradle:
```groovy
dependencies {
    compile 'com.github.JavaFactoryDev:LightningStorage:VERSION'/* Replace me with the current version */
}
```

3. Important! Use a shade plugin to make sure that the library is shaded into your final .jar file when your
plugin is compiled. 
The relocation is optional but heavily recommended. (Just change 'yourpackage.yourname' to the needed values) 

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-shade-plugin</artifactId>
  <version>3.1.0</version>
  <executions>
    <execution>
    <phase>package</phase>
    <goals>
      <goal>shade</goal>
    </goals>
    </execution>
  </executions>
  <configuration>
    <createDependencyReducedPom>false</createDependencyReducedPom>
    <relocations>
      <relocation>
        <pattern>de.leonhard.storage</pattern>
        <shadedPattern>yourpackage.yourname.storage</shadedPattern>
      </relocation>
    </relocations>
  </configuration>
</plugin>
```       
