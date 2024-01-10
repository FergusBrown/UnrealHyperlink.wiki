You can find per-project settings for the plugin under Project Settings/Plugins/Hyperlink

![image](https://github.com/FergusBrown/UnrealHyperlink/assets/43826955/8803b14f-1b56-4342-b74c-77b7e021dd8f)

# Registered Definitions

This is the list of link types which are available in your project. These are automatically discovered on startup so if you create a new Hyperlink Definition then it will appear here without any additional work. Likewise, if a definition class is removed from the project then it will be automatically removed on startup.

## Enabling/Disabling a Definition

By default all definitions are enabled but if you want to disable one (for example, if it is causing bugs or you never use it) you can use the checkbox.

## Changing the Definition Identifier

The definition identifier is used when copying a link from the commandline. The default identifier is extracted from the definition class' name. For example, from "Hyperlink Viewport" the identifier is extracted to be "Viewport". If we wanted to copy a Viewport link using the command line we'd use the command "uhl.CopyLink Viewport". However, you can change the identifier if you want to use another string to identify the link type.

![image](https://github.com/FergusBrown/UnrealHyperlink/assets/43826955/1db20899-5c84-426f-a47c-55e23de31b03)

For example, here we've changed the identidier to "V" so now if we wanted to copy a Viewport link from the command line we'd just have to type "uhl.CopyLink V"

# Project

## Project Identifier

The project identifier is pulled from your project name by default. This is used to ensure only links for your project are serviced. See below how the link has "/Lyra/" after the port number. When a link is clicked this is matched with what is set for project identifier and if it matches then the link is executed. 

http://localhost:10416/Lyra/{"class":"/Script/CoreUObject.Class'/Script/HyperlinkEditor.HyperlinkEdit'","definitionPayload":{"name":"/Game/B_LyraGameInstance"}}](http://localhost:10416/Lyra/%7B%22class%22%3A%22/Script/CoreUObject.Class%27/Script/Hyperlink.HyperlinkEdit%27%22%2C%22definitionPayload%22%3A%7B%22name%22%3A%22/Game/B_LyraGameInstance%22%7D%7D

## Local Server Port

When the plugin starts it spins up a web server to service links when you click on them. This is a randomly chosen server port which shouldn't be in use. However, if you find that links are not working when you click on them then you should change this port to a different number which is not in use.

