Main configuration file (morgen.cfg.xml) must be placed in one folder with the main module morgen.php , it contains few "common" parameters and definitions for all desired "application types":

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Configuration file for morgen.php Icon generator -->
<morgen version="1.0">
    <svgexportCmd>inkscape -z {from} -e {to}</svgexportCmd>
    <commonParams jpgQuality="80" pngQuality="0" />
    <configurations>

		<configuration id="android">
			  <folderProjects>/android/projects/</folderProjects>
			  <projectFolderTpl>{projectname}/resources</projectFolderTpl>
			  <devices>
			    <device name="mdpi" folder="drawable-mdpi" width="48" />
			    <device name="hdpi" folder="drawable-hdpi" width="72" />
			    <device name="xhdpi" folder="drawable-xhdpi" width="96" />
			    <device name="xxhdpi" folder="drawable-xxhdpi" width="144" />
			  </devices>
		</configuration>

		<configuration id="ios">
			  <folderProjects>/ios/projects/</folderProjects>
			  <projectFolderTpl>{projectname}/Resources</projectFolderTpl>
			  <devices>
			    <device name="iphone" width="57" namePostfix="" />
			    <device name="iphone-2x" width="114" namePostfix="@2x" />
			    <device name="ipad" width="72" namePostfix="@72"/>
			    <device name="retina-ipad" width="144" namePostfix="@144"/>
			  </devices>
		</configuration>

		<configuration id="webapp">
			  <folderProjects>/webapp/projects/</folderProjects>
			  <projectFolderTpl>{projectname}/images/</projectFolderTpl>
			  <devices>
			    <device name="low" width="32" namePostfix="-32"/>
			    <device name="mid" width="48" namePostfix="-48"/>
			    <device name="high" width="64" namePostfix="-64"/>
			  </devices>
		</configuration>
	</configurations>
</morgen>
```
## Common parameters
**svgexportCmd** should contain full "shell" command that performs exporting from SVG to PNG format.
{from} will be replaced with full source SVG file path/name, and {to} is a place for destination (created) PNG filename.

**commonParams** is a place for the following attributes:

* **jpgQuality** sets quality for created (resized) JPG pictures, (in percents, 100 is max, default 75)
* **pngquality** (range 0-10, 0 meas best quality, no shrinking) - quality for PNG files

## Defining application type (configuration tag)
"configuration" defines "default" folders for projects and all possible device types (screen resolutions):
* **folderProjects** defines "parent" folder where all projects of this type (android for example) placed
* **projectFolderTpl** defines a pattern for real folder for one project including project name, "{projectname} to be replaced with real project name. Final destination folder will be combined from folderProjects and subfolder calculated "calculated" projectFolderTpl string.

Note that these are just "default" paths and can be overrided in project definition XML file.
**devices** contains list of all supported "devices resolutions", with can contain the following parameters (attributes):
* `name` - symbolic name for device (must be unique in this application type)
* `folder` - subfolder name for this device (for example, you should know that android apps contains "mdpi", "xhdpi" resource sub-folders etc.) folder parameter can be empty or omitted, in that case images created in calculated "resource" folder.
* `width` is a width in pixels of target image
* `namePostfix` : in iOS projects images for different resolutions look like image@2x.png, image@4x.png, or image@144.png and so on. So instead of placing each image in personal sub-folder, we have to create specific file names and save images in the same resource folder. For that cases you can use `namePostfix` attribute (and `folder` attribute should be empty or omitted). 