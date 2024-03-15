# INSTALLATION

Depending on if you use the open-source project, the RBXL file or the RBXM file, the installation might defer slightly.

## USING THE OPEN SOURCE PROJECT

If you have Rojo installed, you might have an easier time.

If it is not the case, you might prefer to use the RBXL or RBXM file for an easier install. I will not document on how to install the open-source folder into your Roblox project IF you do not have Visual Studio Code with the Rojo extension installed.

### Using Rojo

It is quite simple. Create a new project on VS Code and configure Rojo correctly. Once done, copy the content of the BLOURCE Framework folder onto the Client folder of your Rojo project. Next, connect your Rojo plugin in Roblox Studio to your VS Code install by following instructions.

The content of BLOURCE should appear in your Roblox place under the Client module under the ReplicatedStorage service.

Once done, transfer all the instances (which means "Blource_Main" and the "Resource" folder) onto the ReplicatedStorage root.

## USING ROBLOX'S PROPRIETARY FILE FORMATS

### Using the RBXL file

Just download the file and open it with Roblox Studio. Save it under Roblox's servers if you wish to. The BLOURCE Framework should be ready to run.

### Using the RBXM file

The best way to add the BLOURCE Framework to your existing project.

Simply drag the RBXM file to your Roblox Studio window. You might need to rework most of your scripts so they can work with BLOURCE, and drag the corresponding folders to their corresponding locations (ex: "Blource_Main" and "Resources" under Replicated Storage).

# After install

It is needed to add extra scripts, which is contained in a different file, such as the client and main GUI scripts

After a full install, your roblox place must look like:

> ReplicatedStorage
>> Blource_Main

>> Resources
>>> Components; Scripts; Models

>> Maps

> StarterGUI
>> LocalScripts
>>> Menu; Client