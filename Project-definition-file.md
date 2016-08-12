## Project definition file
Beside a main configuration, you have to prepare XML file that describes your project (possibly multi-target: ios, android, webapp)
It's name is up to you, just use it when you call createIconsFromImages() method.
Let's assume we're developing a project called greatApp, so we will create XML definition for it in greatApp.xml:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- "greatApp" project definition file -->
<projectDef>

  <project name="greatApp" sourceFolder="media/">

     <branch type="android" destinationFolder="android/greatApp/resources/">
     </branch>

     <branch type="ios" destinationFolder="ios/greatApp/resources/">
       <images>
         <image mask="*.svg" devices="iphone,iphone-2x" />
       </images>
     </branch>

  </project>

</projectDef>
```
Here we tell that we're developping our application for android and ios, all source image files located in "media/" folder.
For "android" project we want to create sets for all registered screen/device resolutions (because we didn't specify "image" tag with "devices" attribute)
For "ios" we want create images just from "svg" source files and only for two resolutions - "iphone" and "iphone-2x".
It is possible to set many "image" block in one "images" branch, specifying separated parameters for different files

Note that we explicitly defined `destinationFolder` for all branches. So they will "overwrite" default "project" folder that could be defined in the [[main configuration file|Main-configuration-file-structure]]

## **branch** tag
Attribute `type` of `branch` tag must be one of application types defined in the main configuration file, otherwise this item will be skipped during image generation.

`image` tag: 
* attribute **mask** is a comma delimited file masks for images that will be handled in **sourceFolder** folder. If omitted, "\*.png,\*.jpg,\*img,\*.svg" will be used. It is possible to have more than one "mask" tag, for example if you want to generate only selected device resolution files for specific filename, you can make something like this:
```xml
   <image mask="BigLogo*.png" devices="mdpi,hdpi" />
   <image mask="button*.png" devices="mdpi,hdpi,xhdpi,xxhdpi" />
```
* attribute **devices** sets comma delimited list of devices you want to create image sets for. Every "device" must exist in main configuration for this application type, otherwise it will be ignored.