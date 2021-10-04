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

To change the XML format for only one Metadata XML file, you can run the command [**AuraHelper: Compress XML File**](#aurahelper-compress-xml-file) with the XML file opened on editor, or can make `right click` on the file in File Explorer and select the option [**AuraHelper: Compress XML File**](#aurahelper-compress-xml-file)

![Compress XML Example](https://media.giphy.com/media/TtqJNltAKvDzMBxzw9/giphy.gif)

</br>

# [**AuraHelper: Compress ALL XML Files**](#aurahelper-compress-all-xml-files)

To change the XML format to all Project XML Metadata Files you can run the command [**AuraHelper: Compress ALL XML Files**](#aurahelper-compress-all-xml-files). If you want to compress all XML Files from any folder (and subfolders) you can make `right click` on the folder in File Explorer and select the option [**AuraHelper: Compress ALL XML Files**](#aurahelper-compress-all-xml-files)

![Compress ALL XML Example](https://media.giphy.com/media/OOPawclNQynOjfl6li/giphy.gif)

</br>

# [**AuraHelper: Package Generator**](#aurahelper-package-generator)

One of the most powerful and useful tools from Aura Helper is the [**Package Generator Tool**](#aurahelper-package-generator) becuase not only **work** with the **Local or Org Metadata Types**, also can **merge several package files** (and destructive without limit) to create one file by type or merge all into one file, but its most powerful quality is the ability to **generate packages from GIT**. In all cases, run the command [**AuraHelper: Package Generator**](#aurahelper-package-generator) to open the [**Package Generator Tool**](#aurahelper-package-generator).

![Package Generator Example 1](https://media.giphy.com/media/MObAnVeOsxSDhTfgJG/giphy.gif)

## [**Create from Local Metadata Types**](#select-local-data)

When open the [**Package Generator Tool**](#aurahelper-package-generator) you can see several options to choose to create the pacakge. If you do **not select any option** and press `OK`, Aura Helper will be analize your Local Project and show your local Metadata Types to select manually to create the Package (or Destructive) file.

![Package Generator Local Example](https://media.giphy.com/media/Kupmm73xsL5KYvQgEv/giphy.gif)

After select the Metadata Types to add to the package or destructive file, press `Accept` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/light/pass.svg?sanitize=true'/> to show a summary of the selected objects (If you want to review before create the file)

![Package Generator Summary](https://i.imgur.com/MmEU8j8.png)

From the Summary view, press `Accept` button <img width='16px' src='https://raw.githubusercontent.com/microsoft/vscode-icons/master/icons/light/pass.svg?sanitize=true'/> to see the options to create and save the Package or Destructive file:

- **Use Wildcards**: Select to use wildcards when apply, that is, when all elements (and subelements) from any Metadata Type are selected. In otherwise, Package Generator will be put all Metadata Types elements and subelements explicit on the file.
  
- **Destructive Changes**: Select this option to create a DestructiveChages XML file instead Package XML file.
  
- **After Deploy**: If you select *Destructive Changes* option to create the file, by default the generated DestructiveChanges file will be to delete data **before deploy**. If you want to delete data **after deploy** and create a DestructiveChangesPost file, **select this option**.

- **Custom Folder**: By default, the Package Generator tool create the files into the project manifest folder. If you want to create the files into another folder, **select this options**.

![Pckage Generator Create Options](https://i.imgur.com/7otLKIr.png)

## [**Create from Org Metadata Types**](#select-org-data)



## [**Merge Several Packages**](#merge-packages)


## [**Packages from GIT**](#packages-from-git)

</br>

# [**AuraHelper: Permission Editor**](#aurahelper-permission-editor)

</br>

# [**AuraHelper: Modify Permissions**](#aurahelper-modify-permissions)

</br>

# [**AuraHelper: Retrieve Special Types**](#aurahelper-retrieve-special-types)

</br>


# [**AuraHelper: Metadata Comparator**](#aurahelper-metadata-comparator)

</br>

# [**AuraHelper: Custom Labels Editor**](#aurahelper-custom-labels-editor)

</br>

# [**AuraHelper: Repair Project Dependencies**](#aurahelper-repair-project-dependencies)

</br>


# [**AuraHelper: Ignore Metadata from Project**](#aurahelper-ignore-metadata-from-project)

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

</br>

# [**AuraHelper: Add JavaScript Aura function**](#aurahelper-add-javascript-aura-function)

</br>

# [**AuraHelper: Refresh All SObjects Definitions**](#aurahelper-refresh-all-sobjects-definitions)

</br>

# [**AuraHelper: Refresh SObject Definition**](#aurahelper-refresh-sobject-definition)

</br>

# [**AuraHelper: Clear Problems Panel**](#aurahelper-clear-problems-panel)

</br>