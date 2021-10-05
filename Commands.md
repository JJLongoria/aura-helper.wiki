# [**Aura Helper Commands**](#commands)
Aura Helper has to many commands to execute several operations to make your work easy and faster.

---
## ***Table of Contents***

- [**AuraHelper: Implement Interfaces**](#aurahelper-implement-interfaces)

    Command to implement all missing methods from inherited interfaces

- [**AuraHelper: Implement Extended Methods**](#aurahelper-implement-extended-methods)

    Command to implement all missing methods from extended class

- [**AuraHelper: Compress XML File**](#aurahelper-compress-xml-file)

    Command to compress one XML File

- [**AuraHelper: Compress ALL XML Files**](#aurahelper-compress-all-xml-files)

    Command to compress All XML Files from the project or from one folder

- [**AuraHelper: Package Generator**](#aurahelper-package-generator)

    Command to open the powerfull Aura Helper Package Generator tool

- [**AuraHelper: Permission Editor**](#aurahelper-permission-editor)

    Command to open Aura Helper Permission Editor to edit Profiles, Permission Sets or Muting Permission Sets.

- [**AuraHelper: Modify Permissions**](#aurahelper-modify-permissions)

    Command to modify permissions from one Metadata type on several Profiles, Permission Sets or Muting Permission Sets.

- [**AuraHelper: Retrieve Special Types**](#aurahelper-retrieve-special-types)

    Command to Retrieve Special Types (Profiles, Translations, Record Types...) to the local project

- [**AuraHelper: Metadata Comparator**](#aurahelper-metadata-comparator)

    Command to Compare the Metadata Types between Local project and Auth Org or between two Orgs.

- [**AuraHelper: Custom Labels Editor**](#aurahelper-custom-labels-editor)

    Command to open the Custom Label Editor to create, edit, delete and deploy Custom Labels from custom labels file.

- [**AuraHelper: Repair Project Dependencies**](#aurahelper-repair-project-dependencies)

    Command to repair or check errors on Metadata Types dependencies on your project according the Downloaded Local types.

- [**AuraHelper: Ignore Metadata from Project**](#aurahelper-ignore-metadata-from-project)

    Command to ignore any Metadata Type from the project. Use `.ahignore.json` to specify Metadata Types to ignore.

- [**AuraHelper: Edit Apex Comment Template**](#aurahelper-edit-apex-comment-template)

    Command to edit Apex Comment Template to create your own Apex Comments and tags.

- [**AuraHelper: Edit Aura Documentation Template**](#aurahelper-edit-aura-documentation-template)

    Command to edit the Aura Documentation Template to create Aura Documentation Automatically as you like.

- [**AuraHelper: Create Project Documentation**](#aurahelper-create-project-documentation)

    Command to create the Project Documentation from Apex Code with the comments data. The comments must be the same structure of the template to analize it better.

- [**AuraHelper: Generate Aura Documentation**](#aurahelper-generate-aura-documentation)

    Command to Create Aura Documentation file from the selected Aura Component based on the user defined template.

- [**AuraHelper: Add Method Block to Aura Documentation**](#aurahelper-add-method-block-to-aura-documentation)

    Command to add new method block documentation to the Aura Documentation file.

- [**AuraHelper: New Aura File**](#aurahelper-new-aura-file)

    Command to create any Aura File from a component

- [**AuraHelper: Add JavaScript Aura function**](#aurahelper-add-javascript-aura-function)

    Simply command to add any aura function to the Controller or Helper file with a defined parameters number.

- [**AuraHelper: Refresh All SObjects Definitions**](#aurahelper-refresh-all-sobjects-definitions)

    Command to refresh all SObject Definitions used by Aura Helper to offer the best recomendations on IntelliSense.

- [**AuraHelper: Refresh SObject Definition**](#aurahelper-refresh-sobject-definition)

    Command to refresh only one SObject Definition used by Aura Helper to offer the best recomendations on IntelliSense.

- [**AuraHelper: Clear Problems Panel**](#aurahelper-clear-problems-panel)

    Command to create the Output Panel view with the Repair Dependencies erros when select only check errors.

---

# [**AuraHelper: Implement Interfaces**](#aurahelper-implement-interfaces)

Aura Helper make easy implements Interfaces on Apex Classes with a simple command. When you create a class with one or more implement interfaces, you can execute the command [**AuraHelper: Implement Interfaces**](#aurahelper-implement-interfaces) to add automatically all methods from interfaces (Only add not existing methods on child).

![Implement Interfaces Example](https://media.giphy.com/media/mOZvNJtl84kJnzDtWr/giphy.gif)

</br>

# [**AuraHelper: Implement Extended Methods**](#aurahelper-implement-extended-methods)

Like with Apex Interfaces, Aura Helper can implement automatically all Abstract and Virtual methods from the parent Class with a simple command. When you create a class with a super class, you can run the command [**AuraHelper: Implement Extended Methods**](#aurahelper-implement-extended-methods) to implement automatically all methods from the super class (Only add not existing methods on child)

![Implement Extended Methods Example](https://media.giphy.com/media/FestQvhC4rhkhHPkeC/giphy.gif)

</br>

# [**AuraHelper: Compress XML File**](#aurahelper-compress-xml-file)

To change the XML format for only one Metadata XML file, you can run the command [**AuraHelper: Compress XML File**](#aurahelper-compress-xml-file) with the XML file opened on editor, or can press `right click` on the file in File Explorer and select the option [**AuraHelper: Compress XML File**](#aurahelper-compress-xml-file)

![Compress XML Example](https://media.giphy.com/media/TtqJNltAKvDzMBxzw9/giphy.gif)

</br>

# [**AuraHelper: Compress ALL XML Files**](#aurahelper-compress-all-xml-files)

To change the XML format to all Project XML Metadata Files you can run the command [**AuraHelper: Compress ALL XML Files**](#aurahelper-compress-all-xml-files). If you want to compress all XML Files from any folder (and subfolders) you can press `right click` on the folder in File Explorer and select the option [**AuraHelper: Compress ALL XML Files**](#aurahelper-compress-all-xml-files)

![Compress ALL XML Example](https://media.giphy.com/media/OOPawclNQynOjfl6li/giphy.gif)

</br>

# [**AuraHelper: Package Generator**](#aurahelper-package-generator)

One of the most powerful and useful tools from Aura Helper is the [**Package Generator Tool**](#aurahelper-package-generator) becuase not only **work** with the **Local or Org Metadata Types**, also can **merge several package files** (and destructive without limit) to create one file by type or merge all into one file, but its most powerful quality is the ability to **generate packages from GIT**. In all cases, run the command [**AuraHelper: Package Generator**](#aurahelper-package-generator) to open the [**Package Generator Tool**](#aurahelper-package-generator).

![Package Generator Example 1](https://media.giphy.com/media/MObAnVeOsxSDhTfgJG/giphy.gif)

## [**Create from Local Metadata Types**](#select-local-data)

When open the [**Package Generator Tool**](#aurahelper-package-generator) you can see several options to choose to create the pacakge. If you do **not select any option** and press `OK`, Aura Helper will be analize your Local Project and show your local Metadata Types to select manually to create the Package (or Destructive) file.

![Package Generator Local Example](https://media.giphy.com/media/Kupmm73xsL5KYvQgEv/giphy.gif)

**Metadata Icons**: 

- <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/dash.svg?sanitize=true' />: there is no element selected for that Metadata Type or Element. 
  
- <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/check.svg?sanitize=true' />: Has almost one element (or Subelement) selected for that Metadata Type or Element.
  
- <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/verified.svg?sanitize=true' />: Has all elements (and subelements) selected for that Metadata Type or Element.

To **select all** Meteadata Types press `Select All` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/checklist.svg?sanitize=true' />. If you want to **clear selection** to unselect all elements, press `Clear Selection` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/clear-all.svg?sanitize=true' />.

After select the Metadata Types to add to the package or destructive file, press `Accept` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/light/pass.svg?sanitize=true'/> to show a summary of the selected objects (If you want to review before create the file)

![Package Generator Summary](https://i.imgur.com/MmEU8j8.png)

From the Summary view, press `Accept` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/light/pass.svg?sanitize=true'/> to see the options to create and save the Package or Destructive file:

![Package Generator Create Options](https://i.imgur.com/7otLKIr.png)

>---
>- **Use Wildcards**: Select to use wildcards when apply, that is, when all elements (and subelements) from any Metadata Type are selected. In otherwise, Package Generator will be put all Metadata Types elements and subelements explicit on the file.
>--- 
>- **Destructive Changes**: Select this option to create a DestructiveChages XML file instead Package XML file.
>---  
>- **After Deploy**: If you select *Destructive Changes* option to create the file, by default the generated DestructiveChanges file will be to delete data **before deploy**. If you want to delete data **after deploy** and create a DestructiveChangesPost file, **select this option**.
>---
>- **Custom Folder**: By default, the Package Generator tool create the files into the project manifest folder. If you want to create the files into another folder, **select this options**.
>---

## [**Create from Org Metadata Types**](#select-org-data)

To create package from the Metadata Types in your Auth Org, you must select **Download from Org** option. Select only this option will be download data from the Org Namespace, if you want to download all Metadata Types (including Manage Types), you need to select **Download All** too.

![Package Generator Org Example](https://media.giphy.com/media/GPrE2QsPJ4WSBoSORL/giphy.gif)

**Metadata Icons**: 

- <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/dash.svg?sanitize=true' />: there is no element selected for that Metadata Type or Element. 
  
- <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/check.svg?sanitize=true' />: Has almost one element (or Subelement) selected for that Metadata Type or Element.
  
- <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/verified.svg?sanitize=true' />: Has all elements (and subelements) selected for that Metadata Type or Element.

To **select all** Meteadata Types press `Select All` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/checklist.svg?sanitize=true' />. If you want to **clear selection** to unselect all elements, press `Clear Selection` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/clear-all.svg?sanitize=true' />.

After select the Metadata Types to add to the package or destructive file, press `Accept` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/light/pass.svg?sanitize=true'/> to show a summary of the selected objects (If you want to review before create the file)

![Package Generator Summary](https://i.imgur.com/MmEU8j8.png)

From the Summary view, press `Accept` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/light/pass.svg?sanitize=true'/> to see the options to create and save the Package or Destructive file:

![Package Generator Create Options](https://i.imgur.com/7otLKIr.png)
>---
>- **Use Wildcards**: Select to use wildcards when apply, that is, when all elements (and subelements) from any Metadata Type are selected. In otherwise, Package Generator will be put all Metadata Types elements and subelements explicit on the file.
>---
>- **Destructive Changes**: Select this option to create a DestructiveChages XML file instead Package XML file.
>---
>- **After Deploy**: If you select *Destructive Changes* option to create the file, by default the generated DestructiveChanges file will be to delete data **before deploy**. If you want to delete data **after deploy** and create a DestructiveChangesPost file, **select this option**.
>---
>- **Custom Folder**: By default, the Package Generator tool create the files into the project manifest folder. If you want to create the files into another folder, **select this options**.
>---

## [**Packages from GIT**](#packages-from-git)

The [**Package Generator Tool**](#aurahelper-package-generator) also can create both files (*Package and Destructive*) from GIT. Aura Helper can analize all GIT changes from two `commits`, `branches` or `tags` to create the most precise package with detected changes. 

Aura Helper can detect changes with **very high precission**, including changes on Metadata types into other files. For example, if you create or delete one custom label from the file. Aura Helper can detect the label and will be add into the package or destructive file.

![Package Generator GIT Example](https://media.giphy.com/media/XkGTpb3Ib6InqiF2G3/giphy.gif)

> **IMPORTANT**
> 
> **Source** always must be the old code and **Target** the new code to detect all changes correctly. If you select wrong source or target, Aura Helper can create a really wrong packages.

The Package Generator tool wil be able to the user to select only exists sources, that is, if the project has no tags, Aura Helper don't show tags to select. If you can't see all created tags, branches or commits, press `Fetch` <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/sync.svg?sanitize=true'/> to update your local GIT Database.

After select source and Target and press `Accept` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/light/pass.svg?sanitize=true'/> to show the Create Options:

![GIT Create Options](https://i.imgur.com/4TqgIBH.png)

>---
>- **After Deploy**: If you select *Destructive Changes* option to create the file, by default the generated DestructiveChanges file will be to delete data **before deploy**. If you want to delete data **after deploy** and create a DestructiveChangesPost file, **select this option**.
>---
>- **Ignore File**: To prevent to include into the package or destructive files some Metadata Types, you can create an *Ignore File* into your project root, and **select this option** to use it **to exclude** the specified Metadata Types on ignore file from the generated files.
>---
>- **Custom Folder**: By default, the Package Generator tool create the files into the project manifest folder. If you want to create the files into another folder, **select this options**.
>---

## [**Merge Several Packages**](#merge-packages)

If you has to many package files from little deployments, and need to merge all into one file to deploy all components from the other packages (or any other purpose), Aura Helper can help to you to do this task.

![Package Generator Merge Example](https://media.giphy.com/media/KUNpnJdeaCl0RJ0xHc/giphy.gif)

When you select the package and/or destructive files to merge, you can see all selected files and can press `Accept` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/light/pass.svg?sanitize=true'/> to show the Merge Options:

![Package Merge Options](https://i.imgur.com/URscZ1f.png)
>---
>- **Merge By Type**: This option will be merge all files selected file into one file by type, that is, if you choose three package files, two destructiveChanges and four destructiveChangesPost, Aura Helper will be create **only one Package** file with the package files data, **one destructive** Changes file with the destructiveChanges files and **the same with destructiveChangesPost**.
>---
>- **Merge Full Packages**: With this options, all files will be merge into one Package file, including the data from destructiveChanges files.
>---
>- **Merge Full Destructive Before**: With this options, all files will be merge into one DestructiveChanges file to delete before deploy, including the data from Package files.
>---
>- **Merge Full Destructive After**: With this options, all files will be merge into one DestructiveChangesPost file to delete after deploy, including the data from Package files.
>---

When you choose any Merge option, you cann chose a **Custom Folder** to save, or save the generated files into de project manifest folder.

</br>

# [**AuraHelper: Permission Editor**](#aurahelper-permission-editor)

To simplify modify permissions without errors from VSCode (not from Salesforce Interface), Aura Helper provide the [**Permission Editor Tool**](#aurahelper-permission-editor) to edit **any permission file** (*Profiles*, *Permission Sets* and *Muting Permission Sets*). This tool can work with all permissions API Verion, for example, if you work with API 45.0, the [**Permission Editor Tool**](#aurahelper-permission-editor) only will show and modify the permissions available on API 45.

To use the [**Permission Editor Tool**](#aurahelper-permission-editor) can execute the command [**AuraHelper: Permission Editor**](#aurahelper-permission-editor) with the permission file opened on the editor, or press `right click` on the permission file from File Explorer and select [**AuraHelper: Permission Editor**](#aurahelper-permission-editor) option.

![Permission Editor Example](https://media.giphy.com/media/WMjhfAwy8h6QXCmw4U/giphy.gif)

The permission editor tool has the **same behaviour than salesforce** with fields validations and controlled fields. For example, if you choose ModifyAll permission to one object, Aura Helper will select Automatically the Read, Create, Edit and ViewAll Permissions like Salesfoce (works equals if you unselect permissions)

</br>

# [**AuraHelper: Modify Permissions**](#aurahelper-modify-permissions)

If the Permission Editor tool allow to the user to edit the permissions files, the **Modify Permissions** tool allow to the user to modify the permissions from any available Metadata Types. For example, in Permission Editor you can edit one permission to edit one or several Apex Classes permissions to the selected file. With the Modify Permissions tool yo can choose one Apex file to modify permissions on one or several permissions files.

To use the [**Modify Permissions Tool**](#aurahelper-modify-permissions) can execute the command [**AuraHelper: Modify Permissions**](#aurahelper-modify-permissions) with the any file to edit permissions opened on the editor, or press `right click` on the file from File Explorer and select [**AuraHelper: Modify Permissions**](#aurahelper-modify-permissions) option.


![Modify Permissions Example](https://media.giphy.com/media/kygRXnOPLS3w1MzVmA/giphy.gif)

Like the Permission Editor, the Modify Permissions tool has the same behaviour of Salesfoce with validations and controlled fields. For example, if you choose ModifyAll permission to one object, Aura Helper will select Automatically the Read, Create, Edit and ViewAll Permissions like Salesfoce (works equals if you unselect permissions)

</br>

# [**AuraHelper: Retrieve Special Types**](#aurahelper-retrieve-special-types)

Some Metadata Types like **Profiles**, **Permission Sets**, **Record Types** or *Translations* among others are created by Salesforce on runtime when retrieve it to your local project, according the Metadata Types included into the Package XML files. With this comand you can retrieve only the **Custom Objects XML File** too. This command is specially desgined to **work with GIT** but can be useful in other use cases.

Work with this Metadata Types can be horrible in some cases, specially if you work with GIT and need to maintance branches integrity only with the modified data for the feature, and not include other information from other features when you retrieve the data to your local project. To make it easy, you can run the command [**AuraHelper: Retrieve Special Types**](#aurahelper-retrieve-special-types) to choose the Metadata Types to retrive, and Aura Helper will retrieve only the selected Metadata Types with the selected information, and do not affect to other Metadata Files. For example, you can retrieve the entire profile data to the selected profiles without retrieve ApexClasses, CustomObject, CustomFields....

![Retrive Special Types Example](https://media.giphy.com/media/ZWtwJEtpOUEUnxPsVy/giphy.gif)


**Metadata Icons**: 

- <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/dash.svg?sanitize=true' />: there is no element selected for that Metadata Type or Element. 
  
- <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/check.svg?sanitize=true' />: Has almost one element (or Subelement) selected for that Metadata Type or Element.
  
- <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/verified.svg?sanitize=true' />: Has all elements (and subelements) selected for that Metadata Type or Element.

To **select all** Meteadata Types press `Select All` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/checklist.svg?sanitize=true' />. If you want to **clear selection** to unselect all elements, press `Clear Selection` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/clear-all.svg?sanitize=true' />.

After select the Metadata Types to retrieve, press `Accept` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/light/pass.svg?sanitize=true'/> to show a summary of the selected objects (If you want to review before retrieve). From the Summary view, press `Accept` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/light/pass.svg?sanitize=true'/> to see the option to choose to **Compress** all affected XML Files.

![Retrive Special Types Summary](https://i.imgur.com/YfH1hzC.png)

> **IMPORTANT**
> 
> This command can take several minutes, depends to your Internet connection, your Salesforce Environment among other variables.

To retrieve the data that you need, this command has three different options to choose the better to you in any case:

![Retrive Special Types Options](https://i.imgur.com/6DBlFou.png)

>---
> - **From Local**: This option only will be retrieve the data stored in your local project, without include other information from the org, that is, Aura Helper will be show only the special types in your local project, and only include information from the local files. 
>  
>   For example, if you only has Profiles and RecordTypes in your local project as special types, Aura Helper only show Profiles and RecordTypes to choose, and only show the Profiles and RecordTypes stored in your local project. If you choose some Profiles to retrieve, and you only has ApexClasses, Visualforces and CustomObject into your local project, Aura Helper only will include the information about the ApexClasses, Visualforces and Objects stored in your local project.
>---
> - **From Org**: Unlike the "From Local" option, if you choose retrieve From Org, Aura Helper will be show all available Special Types into your Auth Org and will be include all related data from the Auth org, ignoring the Metadata Types in your local project.
>
>   For Example, if you choose retrieve From Org, Aura Helper wil be show all available Special Types to Retrieve and if you chosee some profiles, Aura Helper will be include all related Data from the org with the selected profiles. (ApexClasses, Visualforces, RecordTypes, Layouts, CustomFields, CustomObjects...)
>---
>- **Mixed**: The Mixed option is merge between "From Local" and "From Org" options because only will be show the Special Types stored in your local project, but will be include all data from the Auth Org, ignoring the local project data.
>
>    For Example, if you only has Profiles and RecordTypes in your local project as special types, Aura Helper only show Profiles and RecordTypes to choose, and only show the Profiles and RecordTypes stored in your local project. If you choose some profiles to retrieve, Aura Helper will be include all related information from the Org, not from the local project. (ApexClasses, Visualforces, RecordTypes, Layouts, CustomFields, CustomObjects...)
>---

</br>


# [**AuraHelper: Metadata Comparator**](#aurahelper-metadata-comparator)

Aura Helper not only works with any Salesforce project, it is also specially prepared to work with **GIT and Salesforce**, **Devops** and **Continuous Integration** and has many tools designed to maintain the integrity of the project and / or organizations. The [**Metadata Comparator Tool**](#aurahelper-metadata-comparator) is one of those tools.

With The [**Metadata Comparator Tool**](#aurahelper-metadata-comparator) you can compare the Metadata Types between your local project and your auth org, or compare the Metadata Types between two orgs (Must be authorized in the system). To use this tool, execute the command [**AuraHelper: Metadata Comparator**](#aurahelper-metadata-comparator).

![Metadata Comparator Example](https://media.giphy.com/media/F1au9yQl2MMvYytEgK/giphy.gif)

**Metadata Icons**: 

- <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/dash.svg?sanitize=true' />: there is no element selected for that Metadata Type or Element. 
  
- <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/check.svg?sanitize=true' />: Has almost one element (or Subelement) selected for that Metadata Type or Element.
  
- <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/verified.svg?sanitize=true' />: Has all elements (and subelements) selected for that Metadata Type or Element.

To **select all** Meteadata Types press `Select All` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/checklist.svg?sanitize=true' />. If you want to **clear selection** to unselect all elements, press `Clear Selection` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/clear-all.svg?sanitize=true' />. Also you can delete the selected data from the Org with the button `Delete` <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/trash.svg?sanitize=true' />

The [**Metadata Comparator Tool**](#aurahelper-metadata-comparator) has two options two compare Metadata Types:

![Metadata Comparator Options](https://i.imgur.com/HyNszSe.png)

>---
> - **Compare Local and Org**: This option will compare yout local project Metadata Types with the auth org Metadata Types to show the Metadata Types that exists on your Auth org but do not exists on yout local project. This option only will be compare the existing Metadata Types into your local project, that is, if you only has Apex Classes and Triggers into your local project, only compare ApexClasses and Triggers from the Auth org.
>---
> - **Compare Different Orgs**: With this option you can choose between two different org authorized in the system to compare the Metadata Types from the Orgs. When select this option, you can choose one Org as source and another as target to compare. The result are the Metadata types that exists on the source, but no exists on the target org.
>---
</br>

# [**AuraHelper: Custom Labels Editor**](#aurahelper-custom-labels-editor)

To simplify work with Custom Labels from VSCode and working faster with less errors, Aura Helper implements the [**Custom Labels Editor**](#aurahelper-custom-labels-editor) to edit the Custom Labels file from VSCode with a graphic interface and the same Salesforce validations.

> **IMPORTANT**
> 
> To work with this tool you need to download the Custom Labels to your local project

To use this tool you can press `right click` on the custom labels file in File Explorer and select the option [**AuraHelper: Custom Labels Editor**](#aurahelper-custom-labels-editor) or can run the command [**AuraHelper: Custom Labels Editor**](#aurahelper-custom-labels-editor) on any moment.

![Custom Labels Editor Example](https://media.giphy.com/media/tFVDD0z7qjuYOdgUj0/giphy.gif)

you can **create** a new label with `Add` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/add.svg?sanitize=true' />, Select any label to **edit**, or **delete** the selected label from the file and Org with `Delete` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/dark/trash.svg?sanitize=true' />

After create or modify labels, press `Accept` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/light/pass.svg?sanitize=true'/> to show a summary of the modified labels (If you want to review before save). 

![Custom Labels Editor Summary](https://i.imgur.com/qIhmvGu.png)

From the Summary view, press `Accept` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/light/pass.svg?sanitize=true'/> to see the save options:

![Custom Labels Save Options](https://i.imgur.com/aeZPDnG.png)

From the Summary view, press `Accept` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/light/pass.svg?sanitize=true'/> to see the save options:

>---
> - **Compres**: Select this option to compress the Custom Labels file.
>---
> - **Deploy to Org**: If you want to deploy the created or edited labels, select this option.
>---

</br>

# [**AuraHelper: Repair Project Dependencies**](#aurahelper-repair-project-dependencies)

![Repair Dependencies Example](https://media.giphy.com/media/fTLAtFV10nM6AULXNa/giphy.gif)

</br>

# [**AuraHelper: Ignore Metadata from Project**](#aurahelper-ignore-metadata-from-project)

![Ignore Metadata Example](https://media.giphy.com/media/NzPMUlwOvC5g4pmFpm/giphy.gif)

</br>


# [**AuraHelper: Edit Apex Comment Template**](#aurahelper-edit-apex-comment-template)

</br>


# [**AuraHelper: Edit Aura Documentation Template**](#aurahelper-edit-aura-documentation-template)

</br>


# [**AuraHelper: Create Project Documentation**](#aurahelper-create-project-documentation)

</br>

# [**AuraHelper: Generate Aura Documentation**](#aurahelper-generate-aura-documentation)

</br>

# [**AuraHelper: Add Method Block to Aura Documentation**](#aurahelper-add-method-block-to-aura-documentation)

</br>

# [**AuraHelper: New Aura File**](#aurahelper-new-aura-file)

![Create Aura File Example](https://media.giphy.com/media/WvksOzFyIQKdIY3TRb/giphy.gif)

</br>

# [**AuraHelper: Add JavaScript Aura function**](#aurahelper-add-javascript-aura-function)

</br>

# [**AuraHelper: Refresh All SObjects Definitions**](#aurahelper-refresh-all-sobjects-definitions)

</br>

# [**AuraHelper: Refresh SObject Definition**](#aurahelper-refresh-sobject-definition)

</br>

# [**AuraHelper: Clear Problems Panel**](#aurahelper-clear-problems-panel)

</br>