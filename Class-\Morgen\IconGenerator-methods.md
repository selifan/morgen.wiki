Here is a list of public methods in class `IconGenerator`.

`setSvgConvertor(string)` : setting full coomand line for installed SVG-to-PNG convertor. For example, if your inkscape installed into folder "D:/app/inkscape" (Windows), this should be :

```php
$generator = new \Morgen\IconGenerator();
$generator->setSvgConvertor('D:/app/inkscape/inkscape.exe -z {from} -e {to}');
```
`loadConfig($fname = false)` - loading main configuration from XML file. If parameter is empty, default morgen.cfg.xml is used. But you can pass specific file name to override it. Method is called in class constructor, so usually you don't need to call it manually.

* **{from}** is a placeholder for full path+filename of a source image file.
* **{to}** is a placeholder for full path+filename of a generatd (resized) image file.

`loadProjectDef($xmlName)` : loads project definition from passed filename (or full XML string).
It is called automatically when you call `createIconsFromImages()` with passed project file name.

`createIconsFromImages($params)` : creates all image sets in all application types listed in your project definition file.
$params can be a string, in that case it should contain project file definition name or full XML string with definition.
Or $params can be an associative array:
* $params['project'] - project definition file name (or XML string)
* $params[forced'] - creating images mode: if `forced` is set to **true** (or any non-empty PHP value), all images will be recreated. By default `forced` is **false**, it means that if some image in "destination folder" already exists and have modification time greater that time of source image, generation will be skipped.

When your project definition is ready, you can call `createIconsFromImages()` method to create all picture sets in all types of application :
```php
$options = array(
  'project' => 'greatApp.xml',
  'forced'  => true
);

$generator->createIconsFromImages($options);
```