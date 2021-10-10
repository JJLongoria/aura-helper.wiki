# [**Salesforce Permissions Management**](#permissions)
Aura Helper are designed with **DevOps**, **GIT and Version Control** and **Continous Integration** in mind, and with this purpose has to many tools to work and handle to much Metadata files from local. To make easy work with **Salesforce Permissions** from the local project, ensure the permissions integrity and modify permissions without errors. Aura Helper implements two importan tools to work with permission files (Profiles, Permission Sets and Muting Permission Sets):

## [**AuraHelper: Permission Editor**](#aurahelper-permission-editor)

To simplify modify permissions without errors from VSCode (not from Salesforce Interface), Aura Helper provide the [**Permission Editor Tool**](#aurahelper-permission-editor) to edit **any permission file** (*Profiles*, *Permission Sets* and *Muting Permission Sets*). This tool can work with all permissions API Verion, for example, if you work with API 45.0, the [**Permission Editor Tool**](#aurahelper-permission-editor) only will show and modify the permissions available on API 45.

To use the [**Permission Editor Tool**](#aurahelper-permission-editor) can execute the command [**AuraHelper: Permission Editor**](#aurahelper-permission-editor) with the permission file opened on the editor, or press `right click` on the permission file from File Explorer and select [**AuraHelper: Permission Editor**](#aurahelper-permission-editor) option.

![Permission Editor Example](https://media.giphy.com/media/WMjhfAwy8h6QXCmw4U/giphy.gif)

The permission editor tool has the **same behaviour than salesforce** with fields validations and controlled fields. For example, if you choose ModifyAll permission to one object, Aura Helper will select Automatically the Read, Create, Edit and ViewAll Permissions like Salesfoce (works equals if you unselect permissions)

## [**AuraHelper: Modify Permissions**](#aurahelper-modify-permissions)

If the Permission Editor tool allow to the user to edit the permissions files, the **Modify Permissions** tool allow to the user to modify the permissions from any available Metadata Types. For example, in Permission Editor you can edit one permission to edit one or several Apex Classes permissions to the selected file. With the Modify Permissions tool yo can choose one Apex file to modify permissions on one or several permissions files.

To use the [**Modify Permissions Tool**](#aurahelper-modify-permissions) can execute the command [**AuraHelper: Modify Permissions**](#aurahelper-modify-permissions) with the any file to edit permissions opened on the editor, or press `right click` on the file from File Explorer and select [**AuraHelper: Modify Permissions**](#aurahelper-modify-permissions) option.


![Modify Permissions Example](https://media.giphy.com/media/kygRXnOPLS3w1MzVmA/giphy.gif)

Like the Permission Editor, the Modify Permissions tool has the same behaviour of Salesfoce with validations and controlled fields. For example, if you choose ModifyAll permission to one object, Aura Helper will select Automatically the Read, Create, Edit and ViewAll Permissions like Salesfoce (works equals if you unselect permissions)