<br>
Welcome to the LightningStorage wiki!

This is the official wiki to learn everything about this powerful library.
Learning basic stuff:
<br>

- [FileTypes](https://github.com/JavaFactoryDev/LightningStorage/wiki/FileTypes) <br>
- [Usage](https://github.com/JavaFactoryDev/LightningStorage/wiki) <br>
<br>

**You can check out the latest builds [here](https://jitpack.io/#javafactorydev/lightningstorage):** 
<br>
<br>
![](https://www.bilder-upload.eu/upload/c3d3e3-1577809880.png)

<br>
<br>

**Maven-Setup**

1. Place this in your repository-section: 

```xml
<!-- JitPack-Repo -->
<repository>
  <id>jitpack.io</id>
  <url>https://jitpack.io</url>
</repository>
```       


2. Place this in your dependency-section: 

```xml
<dependency>
  <groupId>com.github.JavaFactoryDev</groupId>
  <artifactId>LightningStorage</artifactId>
  <version>3.0.0</version>
</dependency>
```       
    

3. Important! Use a shade plugin to make sure that the library is shaded into your final .jar file when your
plugin is compiled. 
The relocation is optional but heavily recommended. (Just change 'yourpackage.yourname') 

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
