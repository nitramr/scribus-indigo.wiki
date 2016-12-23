# Iconsets 

It is really simple to add new iconsets to Scribus-Indigo. Currently there are two ways to add new iconsets:<br>
1. as developer in offical releases<br>
2. as end-user on local system

## Create a New Iconsets
Every iconset needs a specific folder structure and files to work. Recommended icon formats are PNG and XPM (Gimp) files. Have in mind if you want to add completely new icons or you uses different file names (or file extensions) you have to add these files in source code too.

### Structure
It is recommended to use underscore chars in folder name. Following structure is needed for every iconset:<br>
```
Name_of_iconset/
    16/
    22/
    32/
    64/
    stylesheet/
```
Every iconset need a xml file which contains addtional informations about the iconset, like name, author, translations, etc.

Content of xml file:
```
<?xml version="1.0" encoding="utf8"?>
<iconset>
	<author>Dezso Markon</author>
	<license>GPLv2+</license>
	<path>1_5_1_light</path>
	<activeversion>1.5.1</activeversion>
	<nametext lang="en_US">Scribus 1.5.1 Light</nametext>
	<nametext lang="fr">Scribus 1.5.1 Brillant</nametext>
	<nametext lang="de_DE">Scribus 1.5.1 Hell</nametext>
</iconset>
```

## Add new Sets as Developer
Create a new icon set as described above and add your folder on following location:<br>
`scribus-master/resources/iconsets`

Now tell Scribus that there is new content which have to copy to new location by installing Scribus. To do that modify CMakeLists.txt in iconset folder. Add following snippet at the end of the file:

```
#Install our 1.5.1_light icons
file( GLOB SCRIBUS_ICONS_1_5_1_LIGHT_UNSORTED 1_5_1_light/*.jpg 1_5_1_light/*.png 1_5_1_light/*.xpm )
install(FILES ${SCRIBUS_ICONS_1_5_1_LIGHT_UNSORTED} DESTINATION ${ICONDIR}/1_5_1_light/)

#Install our 16x16 icons
file( GLOB SCRIBUS_ICONS_1_5_1_LIGHT_10 1_5_1_light/10/*.jpg 1_5_1_light/10/*.png 1_5_1_light/10/*.xpm )
install(FILES ${SCRIBUS_ICONS_1_5_1_LIGHT_10} DESTINATION ${ICONDIR}/1_5_1_light/10)

#Install our 16x16 icons
file( GLOB SCRIBUS_ICONS_1_5_1_LIGHT_16 1_5_1_light/16/*.jpg 1_5_1_light/16/*.png 1_5_1_light/16/*.xpm )
install(FILES ${SCRIBUS_ICONS_1_5_1_LIGHT_16} DESTINATION ${ICONDIR}/1_5_1_light/16)

#Install our 22x22 icons
file( GLOB SCRIBUS_ICONS_1_5_1_LIGHT_22 1_5_1_light/22/*.jpg 1_5_1_light/22/*.png 1_5_1_light/22/*.xpm )
install(FILES ${SCRIBUS_ICONS_1_5_1_LIGHT_22} DESTINATION ${ICONDIR}/1_5_1_light/22)

#Install our 32x32 icons
file( GLOB SCRIBUS_ICONS_1_5_1_LIGHT_32 1_5_1_light/32/*.jpg 1_5_1_light/32/*.png 1_5_1_light/32/*.xpm )
install(FILES ${SCRIBUS_ICONS_1_5_1_LIGHT_32} DESTINATION ${ICONDIR}/1_5_1_light/32)

#Install our 64x64 icons
file( GLOB SCRIBUS_ICONS_1_5_1_LIGHT_64 1_5_1_light/64/*.jpg 1_5_1_light/64/*.png 1_5_1_light/64/*.xpm )
install(FILES ${SCRIBUS_ICONS_1_5_1_LIGHT_64} DESTINATION ${ICONDIR}/1_5_1_light/64)

#Install our stylesheet icons
file( GLOB SCRIBUS_ICONS_1_5_1_LIGHT_STYLE 1_5_1_light/stylesheet/*.png )
install(FILES ${SCRIBUS_ICONS_1_5_1_LIGHT_STYLE} DESTINATION ${ICONDIR}/1_5_1_light/stylesheet)

#Install our XML
file( GLOB SCRIBUS_XML_1_5_1_LIGHT 1_5_1_light/*.xml )
install(FILES ${SCRIBUS_XML_1_5_1_LIGHT} DESTINATION ${ICONDIR})
```

Replace in all lines '1_5_1_LIGHT' with the name of your folder name.


## Add new Sets as End-User (Linux)
At first create a new iconset which you will use in Scribus as described above.

Now, you have to add your new iconset in Scribus installation. To add a new iconset copy your iconset folder to following location on your local system:
`/usr/share/scribus/icons`

Hint: this folder should already contain some preinstalled icon sets. If you don't have this folder check your Scribus installation and search for the right folder.

Move the xml file from your iconset in same location. Now you should have your iconset folder and xml file on same level.

## Testing
Open Scribus and go to: File->Preferences and change the iconset. Choose your iconset. Restart Scribus.