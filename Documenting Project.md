# [**Documenting Project**](#documenting-project)

## [**Apex Comments**](#apex-comments)
Aura Helper provide the **best Apex Comments** system because you can [**define your own comment template**](#apex-comment-template) to create comments automatically based on the template. You can addapt the template to the preferred format to create the comments only with write `/**` and Aura Helper will be create the entire comment with the selected information based on the created template.

The [**Apex Comment Template System**](Commands#aurahelper-edit-apex-comment-template) is a really powerful tool because allow to the users to create their own custom tags with to many datasources to create the comments and replace the tags with the selected data. For example, you can define your oun `@author` tag with named `@creator`, and select Salesforce username as datasource to replace the `@creator` tag template automatically with the specified data. Work like JavaDoc, but allow to the users to customize the comments.

|  |  |
| :--- | :---: |
| ![Apex Comment Example 1](https://media.giphy.com/media/W6Xjw28kzGb8psOXj5/giphy.gif) | ![Apex Comment Example 2](https://media.giphy.com/media/DnKvudT2kRIsZRHsPc/giphy.gif) |



## [**Apex Documentation**](#apex-documentation)

If you write all your [**Apex Comments**](#apex-comments) following the [**defined template**]((#aura-comment-template)), Aura Helper can extract all  information from the comments and tags to create a Navigable HTML documentation with the Apex Classes data and the comment information. 

The documentation will be generated with all classes, and will be grouped into Apex Classes, Test Classes, Interfaces, Enums, Scheduled Classes, Rest Classes, Batch Classes and Queueable Classes to a better organization.

To create the Apex Documentation, only need to run the comment **AuraHelper: Create Project Documentation**.

|  |  |
| :--- | :---: |
| ![Project Documentation Example 1](https://media.giphy.com/media/ZPkuuGwjxV6lvgxwFV/giphy.gif) | ![Project Documentation Example 2](https://media.giphy.com/media/rkdlNh46enuSfbR7VV/giphy.gif) |

## [**Aura Documentation**](#aura-documentation)

Like with Apex Documentation, Aura Helper can create the [**Aura Documentation file**](Commands#aurahelper-edit-aura-documentation-template) for any component with a few clicks based on a user defined template. If you comment the Controller and Helper files with the Standard Javascript comment schema, Aura Helper can extract the data to include it into the Aura Documentation.

To create the Aura Documentation only need to run the command [**AuraHelper: Generate Aura Documentation**](Commands#aurahelper-generate-aura-documentation) with the Aura doc file active, or can select the file and `rigth click` to open contextual menu and select [**AuraHelper: Generate Aura Documentation**](Commands#aurahelper-generate-aura-documentation). When you execute the command [**Aura Helper: Create Aura File**](Commands#aurahelper-new-aura-file) and choose Aura Documentation file, Aura Helper will create the file with the documentation generated.

|  |  |
| :--- | :---: |
| ![Aura Documentation Example 1](https://i.imgur.com/IPwVJHy.gif) | ![Aura Documentation Example 2](https://i.imgur.com/SHmaVYH.gif) |

# [**Apex Comment Template**](#apex-comment-template)

### JSON Body

Main JSON body schema:

>---
>| Key | Datatype | Description |
>| :--- | :---: | :---: | 
>| **tagSymbol** | `String` | Represent the general tag symbol to use in all tags |
>| [**tags**](#tags-object) | `Object` | Tag section. In this section you can definne your custom comment tags |
>| [**comments**](#comments-object) | `Object` | Comment templates section. In this section you can define the comments template for classes, methods, constructors... and the available tags to every comment |
>---

### [**Tags Object**](#tags-object)

Represent the custom tags collection. Every key must be the name of the tag.

>---
>| Key | Datatype | Description | 
>| :--- | :---: | :---: | 
>| [**tagName**](#tag-object) | `Object` | Represent every custom tag created by the user. The value must be the name of the tag. For example: `author` to create a tag name *author* |
>---

### [**Tag Object**](#tag-object)

Represent every custom tag created for comments.

>---
>| Key | Datatype | Description | 
>| :--- | :---: | :---: | 
>| **equalsTo** | `String` | If you create two or more tags that are equals to other tag (synonyns). Put the name of the main tag here. `Not Required` |
>| **symbol** | `String` | You can define your custom symbols for each tag. `Not Required`, if not defined, get the general tagSymbol |
>| [**keywords**](#keyword-object) | `Array<Object>` | The tags can have keywords to put or replace it to the selected datasource data. `Required` except if *equalsTo* has value  |
>| **template** | `String` | Every tag has a template to replace it into the comments. Define the template in this field. `Required` except if *equalsTo* has value |
>| **multiple** | `Boolean` | True if the tag can has multiple occurences in the same comment, like method params, author tags..., false in otherwise. `Required` except if *equalsTo* has value |
>| **anywhere** | `Boolean` | False if the tag must be start into new line (like params, author...). True if the tag can be writed everywhere in the comment. `Required` except if *equalsTo* has value |
>| [**source**](#comment-datasources) | `String` | The Datasource group to the tag. You has several datasources to replace each tag and keywords with the selected data. `Required` except if *equalsTo* has value |
>---

### [**Keyword Object**](#keyword-object)

Represent every keyword to define to each tag.

>---
>| Key | Datatype | Description | 
>| :--- | :---: | :---: | 
>| **name** | `String` | The name of the keyword to put into the tag template and put or replace with data source into the apex comment. `Required` |
>| [**source**](#comment-datasources) | `String` | Keyword Datasource. The selected datasource must be contained into the selected datasource tag group. For example, **params** datasource group contains *name*, *type* and *input* as datasource. If you select **params** source group as datasource to the tag, only can select *name*, *type* and *input* as datasource for every tag keyword. `Not Required` |
>| **message** | `Array<Object>` | The message to put into the tag when replace it on the comments if you select input datasource or the selected datasource has no data. If message is not defined, the keyword name will be used with the same purpose. `Not Required`  |
>---

### [**Comments Object**](#comments-object)

Represet each Apex Node comment template and the available tags to use on each node.

>---
>| Key | Datatype | Description | 
>| :--- | :---: | :---: | 
>| [**nodeName**](#comment-object) | `Object` | Represent each Apex Node to define its custom comment template. Each element key must be the Apex Node name. The available nodes are: *class*, *interface*, *`enum`*, *`method`*, *`constructor`*, *`variable`*, *`property`*, *`static_constructor`* and *`initializer`*. At least, you must define *class*, *method* and *variable* templates. The rest of nodes will be use the Required templates if not has its own template. For example, if you not defined *constructor* template, the *method* template will be used insted. *interface* and *enum* will use *class* template if not has own. The same with *static_constructor*, *initializer* and *constructor* that use *method* template if not has own. *property* will be use *variable* node if not has its own. |
>---

### [**Comment Object**](#comment-object)

Represent every Apex Node comment template lines and available tags for each node

>---
>| Key | Datatype | Description | 
>| :--- | :---: | :---: | 
>| **tags** | `Array<String>` | String array with the available tags names to the Apex Node |
>| **template** | `Array<String>` | String array with every template line to create the comments. In addition to the keywords defined in each tag, you can out into the templates a master keyword `{!description}` to use to put the method, class, enum... description |
>---

### [**Comment Datasources**](#comment-datasources)
Aura Helper has several datasources to the comments to create the best apex comment system and adapt comments better to every project styles and requirement. 

#### **GIT Datasource Group**

>---
>| Datasource | Description | Group | 
>| :--- | :---: | :---: | 
>| **user.name** | Git User name defined into GIT config file | `git`
>| **user.email** | Git User email defined into GIT config file |  `git` |
>| **author.name** | Git Author name defined into GIT config file |  `git` |
>| **author.email** | Git Author email defined into GIT config file |  `git` |
>| **committer.name** | Git Commiter name defined into GIT config file |  `git` |
>| **committer.email** | Git Commiter email defined into GIT config file |  `git` |
>| **branch** | Git Commiter name defined into GIT config file |  `git` |
>| **input** | Special source name to allow the user to write data on the keyword position |  `git` |
>---

#### **Salesforce Datasource Group**
>---
>| Datasource | Description | Group | 
>| :--- | :---: | :---: | 
>| **username** | Salesforce Auth Org Username |  `salesforce` |
>| **alias** | Salesforce Auth Org Alias |  `salesforce` |
>| **instance** | Auth Org Instance URL |  `salesforce` |
>| **input** | Special source name to allow the user to write data on the keyword position |  `salesforce` |
>---

#### **User Datasource Group**
>---
>| Datasource | Description | Group | 
>| :--- | :---: | :---: | 
>| **input** | Allow to the user to write data |  `user` |
>---

#### **Path Datasource Group**

>---
>| Datasource | Description | Group | 
>| :--- | :---: | :---: | 
>| **file** | File absolute path |  `path` |
>| **folder** | File directory absolute path |  `path` |
>| **root** | Project Root absolute path |  `path` |
>| **input** | Special source name to allow the user to write data on the keyword position |  `path` |
>---

#### **Parent Datasource Group**

>---
>| Datasource | Description | Group | 
>| :--- | :---: | :---: | 
>| **file** | Parent Class or Interface file absolute path |  `parent` |
>| **folder** | Parent Class or Interface file directory absolute path |  `parent` |
>| **input** | Special source name to allow the user to write data on the keyword position |  `parent` |
>---

#### **Variable Datasource Group**

This datasource is only available to use on variable or property comment templates, in otherwise does not take effect and not will be replaced.

>---
>| Datasource | Description | Group | 
>| :--- | :---: | :---: | 
>| **name** | Variable or Property name |  `variable` |
>| **type** | Variable or Property datatype |  `variable` |
>| **input** | Special source name to allow the user to write data on the keyword position |  `variable` |
>---

#### **Return Datasource Group**

This datasource is only available to use on method comment template, in otherwise does not take effect and not will be replaced.

>---
>| Datasource | Description | Group | 
>| :--- | :---: | :---: | 
>| **type** | Method return datatype |  `return` |
>| **input** | Special source name to allow the user to write data on the keyword position |  `return` |
>---

#### **Return Datasource Group**

This datasource is only available to use on method and constructor comment templates, in otherwise does not take effect and not will be replaced.

>---
>| Datasource | Description | Group | 
>| :--- | :---: | :---: | 
>| **name** | Method or Constructor parameter name |  `params` |
>| **type** | Method or Constructor parameter datatype |  `params` |
>| **input** | Special source name to allow the user to write data on the keyword position |  `params` |
>---

### **Base JSON Template**

    {
        "tagSymbol": "",    
        "tags": {                           // Tags Object
            "tagName": {                    // Tag Object
                "equalsTo": "", 
                "symbol": "",
                "keywords": [               // Keywords Array
                    {                       // Keyword Object
                        "name": "",
                        "source" "",
                        "description": ""
                    }
                ],
                "template": "",
                "multiple": boolValue,
                "anywhere": boolValue,
                "source": ""
            },
        },
        "comments": {                       // Comments Object
            "class": {                      // Comment Object
                "tags": [],                 // Available tag names
                "template": []              // Template lines
            },
            "interface": {
                "tags": [],
                "template": []
            },
            "enum": {
                "tags": [],
                "template": []
            },
            "method": {
                "tags": [],
                "template": []
            },
            "constructor": {
                "tags": [],
                "template": []
            },
            "variable": {
                "tags": [],
                "template": []
            },
            "property": {
                "tags": [],
                "template": []
            }
        }
    }

### **Defined Template Example**

    {
        "tagSymbol": "@",    
        "tags": {       // Tags Object
            "author": {     // Define an author tag
                "equalsTo": "", 
                "symbol": "",
                "keywords": [
                    {
                        "name": "name",     // Keyword name
                        "source": "username",   // username datasource from Salesforece group
                        "message": "Put the Author name"    // Message if has no data into datasource
                    }
                ],
                "template": "{!name}",  // Template to replace. (name will be replace with salesforce username or keyword name message)
                "multiple": true,
                "anywhere": false, 
                "source": "salesforce"      // User Salesforce datasource group
            },
            "param": {  // Define a param tag
                "equalsTo": "",
                "symbol": "",
                "keywords": [
                    {
                        "name": "name",     // Keyword name
                        "source": "name",   // method param name datasource
                        "message": "Parameter name"     // Message if has no data into datasource
                    },
                    {
                        "name": "type",     // Keyword name
                        "source": "type",   // method param datatype datasource
                        "message": "Parameter datatype"     // Message if has no data into datasource
                    },
                    {
                        "name": "description",      // Keyword name
                        "source": "input",          // method param description datasource
                        "message": "Write the parameter description"    // Message if has no data into datasource
                    }
                ],
                "template": "{!name} ({!type}): {!description}",    // Template to replace. (name will be replace with param name, type with datatype and and description with the keyword message and allow the user to write data)
                "multiple": true,
                "anywhere": false,
                "source": "params"      // Params datasource group
            },
            "params": {     // Define a params tag
                "equalsTo": "param"    // equals to param tag (synonym)
            },
            "version": {    // Define a version tag
                "equalsTo": "",
                "symbol": "",
                "keywords": [
                    {
                        "name": "value",
                        "source": "input",
                        "message": "Version number"
                    }
                ],
                "template": "{!version}",
                "multiple": true,
                "anywhere": false,
                "source": "user"
            },
            "return": {     // Define a return tag
                "equalsTo": "",
                "symbol": "",
                "keywords": [
                    {
                        "name": "type",
                        "source": "type",
                        "message": "Return datatype"
                    },
                    {
                        "name": "description",
                        "source": "input",
                        "message": "Write the return description"
                    }
                ],
                "template": "{!type}: {!description}",
                "multiple": false,
                "anywhere": false,
                "source": "return"
            },
            ...
            ...
            ...
            ...
            // Define all tags that you need
        },
        "comments": {           // Comments Object
            "class": {          // Class comment Object
                "tags": [       // Available tag names
                   "author",
                   "version",
                   // add all available tags for class node
                ],                 
                "template": [   // Template lines
                    "/**",
                    " * {!description}",    // all comments has master {!description} keyword to replace it to the class, method or other node description
                    " *",
                    " * {!tag.author}",
                    " * {!tag.version}",
                    " */"
                ]              
            },
            "method": {      // Method comment Object
                "tags": [    // Available tag names
                    "author",
                    "version",
                    "param",
                    "params",
                    "return"
                ],
                "template": [   // Template lines
                    "/**",
                    " * {!description}",
                    " *",
                    " * {!tag.param}",
                    " *",
                    " * {!tag.return}",
                    " */"
                ]
            },
            "variable": {   // Variable comment Object
                "tags": [   // Available tag names
                    "author",
                    "param",
                    "params",
                ],
                "template": [   // Template lines
                    "/**",
                    " * {!description}",
                    " *",
                    " */"
                ]
            }
        }
    }

# [**Aura Documentation Template**](#aura-comment-template)

The **Aura Template Documentation** to create documentation automatically has the next format and the template content lines bust be `HTML` or `Aura` languages and can be use reserved keywords to replace data:

    {
        "documentBody": [       // Represent main template lines
            "Line 1 Content",
            "Line 2 Content",
            "Line 3 Content",
            "...",
            "Line N Content"
        ],
        "methodBody": [         // Method body template lines
            "Line 1 Content",
            "Line 2 Content",
            "Line 3 Content",
            "...",
            "Line N Content"
        ],
        "paramBody": [          // Method param body template lines
            "Line 1 Content",
            "Line 2 Content",
            "Line 3 Content",
            "...",
            "Line N Content"
        ],
        "returnBody": [         // Method return body template lines
            "Line 1 Content",
            "Line 2 Content",
            "Line 3 Content",
            "...",
            "Line N Content"
        ]
    }

To customize the template, Aura Helper has to many keywods to replace it to the respective data:

>---
>   - **Description Body Tags**: To use into the Description Body template, Aura Helper implements the next tags (Other tags does not take effect in this section):
>       - `{!controllerMethods}` - Use this tag to replace it to the controller method generated body based on `methodBody` template.
>       - `{!helperMethods}` - Use this tag to replace it to the helper methods generated body based on `methodBody` template.
>---
>   - **Method Body Tags**: To use into the Method Body template, Aura Helper implements the next tags (Other tags does not take effect in this section):
>       - `{!method.description}`: Tag to replace it to the method description. Aura Helper can get the method description from JavaScript comments.
>       - `{!method.auraSignature}`: Tag to replace it to the method Aura signature.
>       - `{!method.signature}`: Tag to replace it to the standard method signature.
>       - `{!method.name}`: Tag to replace it to the method name.
>       - `{!method.params}`: Tag to replace it to the method params generated body based on `paramBody` template.
>       - `{!method.return}`: Tag to replace it to the method params generated body based on `returnBody` template.
>---
>   - **Param Body Tags**: To use into the Params Body template, Aura Helper implements the next tags (Other tags does not take effect in this section):
>       - `{!param.description}`: Tag to replace it to the param description. Aura Helper can get the params description from JavaScript comments.
>       - `{!param.name}`: Tag to replace it to the method param name.
>       - `{!param.type}`: Tag to replace it to the method param datatype
>---
>   - **Return Body Tags**: To use into the Return Body template, Aura Helper implements the next tags (Other tags does not take effect in this section):
>       - `{!return.description}`: Tag to replace it to the return description. Aura Helper can get the return description from JavaScript comments.
>       - `{!return.type}`: Tag to replace it to the method return datatype
>---

</br>

### **Aura Documentation Example**

    {
        "documentBody": [
            "<aura:documentation>",
            "\t<aura:description>",
            "\t\t<h6><b>Short description</b> of the component</h6>",
            "\t\t<p>",
            "\t\t\tHelper methods:",
            "\t\t\t<ul>",
            "\t\t\t\t{!helperMethods}",
            "\t\t\t</ul>",
            "\t\t</p>\n",
            "\t</aura:description>",
            "\t<aura:example name=\"ExampleName\" ref=\"ExampleComponent\" label=\"ExampleLabel\">",
            "\t\t",
            "\t</aura:example>",
            "</aura:documentation>"
        ],
        "methodBody": [
            "<li>",
            "\t<b>{!method.signature}: </b> {!method.description}",
            "\t<ul>",
            "\t\t{!method.params}",
            "\t<ul>",
            "\t\t{!method.return}",
            "\t</ul>",
            "</li>"
        ],
        "paramBody": [
            "<li><i>{!param.name}<i> ({!param.type}): {!param.description}</li>"
        ],
        "returnBody": [
            "<li><i>{!return.type}<i> {!return.description}</li>"
        ]
    }