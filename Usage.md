# Usage

```Java
LightningFile lightning = LightningStorage.create(FILE).asLightningFile();
```
This would be the most rudimentary way of creating a usable File-Object.
<br>You can use create as follows:
```Java
create(File file)
create(Path file)
create(String directory, String name)
create(File directory, String name)
create(Path directory, String name)
```
There are also additional arguments, with which you can define the ReloadSetting, the DataType, the ConfigSetting and import Data directly on creation of the file.