# YADS
Yuri's Abstract Data Syntax (or Yet Another if you prefer)

## Use as text ".properties" file
```
YES = 'Yes'
NO = 'No'
LONG_MULTILINE_TEXT = 'Hello!
Multi-line world!'
```
Parsing: `YADSSerializer.deserializeMap(file)` gives Map with keys YES, NO, LONG_MULTILINE_TEXT and corresponding values.

Slightly another syntax:
```
{
  YES = 'Yes'
  NO = 'No'
  LONG_MULTILINE_TEXT = 'Hello!
Multi-line world!'
}
```
Parsing: `YADSSerializer.deserialize(file)` gives List with one element - Map with keys and values.

You must always supply single or double quotes. You have much simpler than "\" syntax for multiple lines.

## Use as data ".properties" file
For example, you have next java class which you want to init with data:
TODO example with complex child data
```
public class ServerProperties {
  public int port;
  public String address;
}
```
Corresponding .yads file:
```
port = 8080
address = 'http://localhost'
```
With `YADSSerializer.deserializeClass(ServerProperties.class, file)` you'll get object of your class.

You can also use next approach:
```
import = your.package.name
ServerProperties {
  port = 8080
  address = 'http://localhost'
}
```
With `YADSSerializer.deserialize(file)` you'll get List with one element - object of your class.
Or you can avoid explicit import stating in a config file by supplying it to the serializer as in `YADSSerializer.deserialize(al("your.package.name"), file)`
Pay attention that serializer will perfectly deserialize all data and sub-data and will create objects of needed types.