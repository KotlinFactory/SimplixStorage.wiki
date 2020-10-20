The usage is generic for every FileType.

### Instantiation:

You can either use the internal constructors of the ***FileTypes*** or the ***LightningBuilder***

Valid constructors (For all FileTypes) are:

```java
new FILETYPE-HERE(FILE)
new FILETYPE-HERE(NAME, PATH)
new FILETYPE-HERE(FILETYPE) //Copy-constructor
new FILETYPE-HERE(NAME, PATH, INPUTSTREAM)
```

![](https://i.ibb.co/c60ppZs/LS-2.png)

### Usage:
#### Basic-Operations:
![Basic operations]
 ```java
Yaml yaml = new Yaml("Name", "Path");
Config config = new Config("Name", "Path"); //Special version of YAML
Json json = new Json("Name", "Path");
Toml toml = new Toml("Name", "Path");

 Config configUsingLightningBuilder = LightningBuilder
      .fromFile("")
      .addInputStreamFromResource() //Optional
      .setDataType()
      .setReloadSettings()
      .createConfig(); // Building
```
#### Getting values out of our file.
![Getters](https://i.ibb.co/yFDZ5Sz/Bildschirmfoto-2020-04-16-um-09-38-26.png)
#### More advanced getters:
![More advanced operations](https://ibb.co/BrYN708)
#### IO-Stuff:
#### Misc-Operations: