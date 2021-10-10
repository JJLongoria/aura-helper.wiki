# [**Aura Helper IntelliSense**](#IntelliSense)
Aura Helper implements the **best IntelliSense System** for Salesforce, including the official extensions. This is possible because Aura Helper implements its own **languages analizers** for [*Apex*](#apex-code-intellisense), [*Aura*](#aura-components-intellisense) and [*Javascript*](#aura-javascript-intellisense) and know the XML Definitions of all XML Files from all Salesforce API Versions and can parse and work with any XML File.

The IntelliSense system offer code completion to [**Apex Code**](#apex-code-intellisense) and [**Aura Lightning Components**](#aura-components-intellisense) (including [**JavaScript**](#aura-javascript-intellisense) files). In a near future want to extend to LWC and Visualforce.

The IntelliSense system also include **Hover Information** about all Apex Nodes, that is, if you hold the mouse cursor hover *`methods`*, *`variables`*, *`SObjects`*, *`SObjecs fields`* or other Apex Node (including support to *`Custom Labels`*), you can show all node information, including the data from comments (If the comments has the Apex Template format, you will see all information from comments, including parameters, classes, methods descriptions). The Hover information has the **same style that IntelliSense suggestions**.

## [**Apex Code IntelliSense**](#apex-code-intellisense)

>---
> - List all available **Classes**, **Enums**, **Interfaces**..., including **Apex Namespaces** and **System classes** with descriptions, documentation links and to much more info. Only need to press `Ctrl + Space`
> 
> ![Apex IntelliSense Example](https://media.giphy.com/media/nzTG0wvrq2nxoWUYCF/giphy.gif)
>---
>  - List all available **methods**, **class fields** and all **class members** from the active class. Only need to press `Ctrl + Space`
> 
> ![Apex IntelliSense Example](https://media.giphy.com/media/ljmaqbM0hwtCgluZDf/giphy.gif)
>---
>  - List all **methods**, **class fields,**, **inner classes** and other **class members** from All **System Classes and Namespaces** (more than 1000 classes). Only need to press `Ctrl + Space`
>---
>  - List all **class members**, **methods** or **fields** from any **variable** or **method** of any type including System Classes and Namespaces (Without deep limit). Example: You can do `MyClass.method1().otherMethod().stringMethod()...` or `variable.otherVariable.method().otherMethod()...`And in every step, you can show all available options.
> 
> ![Apex IntelliSense Example](https://media.giphy.com/media/vs9QvOG1HseQSWXFRy/giphy.gif)
>---
>  - Implements Automatically all extended methods or implement interfaces with two simple commands: **AuraHelper: Implement Extended Methods** and **AuraHelper: Implement Interfaces**. When run this commands, Aura Helper will be parse the file to extract implements information and automatically put the missing methods from parents.
> 
> ![Implement Interfaces Example](https://media.giphy.com/media/mOZvNJtl84kJnzDtWr/giphy.gif)
>---
>  - Provide **SOQL IntelliSense** options to complete projection query fields (including Lookup fields) and support to list and show to pick all fields from Lookup relationships (without deep limit). Only need detect the `SELECT` and `FROM` clauses to provide completions. *Also work String queries.* Only need to press `Ctrl + Space` into a query.
> 
> ![Apex IntelliSense Example](https://media.giphy.com/media/69YFIQUn7rPiLQrWNo/giphy.gif)
>---
>  - Provide more and better **on hover information** with the same IntelliSense descriptions style, including documentation links or links to the Salesforce Setup among others.
> 
> ![Apex IntelliSense Example](https://media.giphy.com/media/gNb8ZFFUVvmgdDMIkQ/giphy.gif)
>---
>  - List all available **Custom Labels** into your project (need to download to the local project). Write `label.` to show all available labels.
> 
> ![Apex IntelliSense Example](https://media.giphy.com/media/XqXTMxCBd2dnIP8oB2/giphy.gif)
>---
>  - Create **Customized Apex comments** based on a *user defined template* to addapt comments to any project. You can create your own tags with datasources to replace data automatically. See the [**Apex Comment**](#apex-comments) section on documentation to learn more about it. Only need type `/*` Over every method, class or field to put the comments.
> 
> ![Apex IntelliSense Example 7](https://media.giphy.com/media/DnKvudT2kRIsZRHsPc/giphy.gif)
>---
>  - List all available **SObjects** stored in your org (need to execute *Refresh All SObjects Index* command) or list all available SObjects into your local project. Only need to press `Ctrl + Space` 
>---
>  - List all **fields from an SObject** if you write the API Name (And all field related information). Example: Write `Account.` to show all Account fields.
>---
>  - List all available **Record Types from a SObject** (Name and DeveloperName) and can *replace it to the String value* Example: `Account.yourRecordTypeName` will be transform to `'yourRecordTypeName'`. Aura Helper can detect if the suggetion is on a String to put or not the quottes symbol (')
>---
>  - List all **picklist values from a SObject field** to *replace it with the picklist value* Example: `Account.picklistField__c.picklistValue` will be transform to `'picklistValue'`. Aura Helper can detect if the suggetion is on a String to put or not the quottes symbol (')
>---

## [**Aura Components IntelliSense**](#aura-components-intellisense)
To work with Aura components (Components, Apps and Events), Aura Helper provide to many Intellisense options:

>---
>  - List all your **Aura Components, Events and Apps**. Only need to write `c:` and press `Ctrl + Space` to show and select any Component. Aura Helper can detect automatically if stast with \< or end with \> to complete it automatically. Example: If you write `c:` and select one component, Aura Helper will be write `<c:myComponent >`, but if you write `<c:`, Aura Helper will be write `<c:myComponent >` and the same in any case.
> 
> ![Aura IntelliSense Example](https://media.giphy.com/media/oJiYT1YGKucndfNwUa/giphy.gif)
>---
>  - List **All component Aura Attributes**, incluiding *inherited attributes from parent components*. Only need to write `v.` to show all. If you select one attribute, Aura Helper can detect if is called between `{! }` symbols or any symbol is missing to wirte it. Example: If write `{!v.}` and select one attribute, Aura Helper will be write `{!v.attributeName}`, but if you write `v.` and select one, Aura Helper write `{!v.attributeName}` and the same if only write `{v.` and select any attribute.
> 
> ![Aura IntelliSense Example](https://media.giphy.com/media/KA3tmfr9xCuKTrr1hP/giphy.gif)
>---
>  - List **All Controller Functions**, including *inherited functions from parent components*. Only need to write `c.` to show all. If you select one function, Aura Helper can detect if is called between `{! }` symbols or any symbol is missing to wirte it. Example: If write `{!c.}` and select one function, Aura Helper will be write `{!c.functionName}`, but if you write `c.` and select one, Aura Helper write `{!c.functionName}` and the same if only write `{c.` and select any function.
> 
> ![Aura IntelliSense Example](https://media.giphy.com/media/cJVyfb95dOBahPnuJO/giphy.gif)
>---
>  - List all **Aura Components Attributes** (*when use the components*) to create components quickly. Only need to press `Ctrl + Space` between \<\> open tag symbols to show all available attributes. Example: If you press `Ctrl + Space` on the component call `<c:myComponent >` you can show all attributes from `<c:myComponent >`. Work with custom and System Defined Aura Components.
> 
> ![Aura IntelliSense Example](https://media.giphy.com/media/tx7FRgt8ZRQlPY7XLe/giphy.gif)
>---
>  - List **All Availabble Values** for a component attribute attribute (*when use the components*) to create components quickly. Aura Helper detect the Attribute type and automatically suggest the best (or available) values. Only need to press `Ctrl + Space` between quottes (") symbol on attribute value.. Example:  If you press `Ctrl + Space` on the component call attribute value (between "") `<c:myComponent oneAttribute="">` you can show all suggested values to the attribute according the attribute Datatype. Work with custom and System Defined Aura components.
> 
> ![Aura IntelliSense Example](https://media.giphy.com/media/iVkJlp8S0wsIBeB0wH/giphy.gif)
>---
>  - List all available **classes**, **Enums**, **Interfaces**..., including **Apex Namespaces** and **System classes** with descriptions, documentation links and to much more info. Only need to press `Ctrl + Space`
> 
> ![Aura IntelliSense Example](https://media.giphy.com/media/tNz4dQmjTczWYsaOHd/giphy.gif)
>---
>  - List all **methods**, **class fields,**, **inner classes** and other **class members** from All **System Classes and Namespaces** (more than 1000 classes). Only need to press `Ctrl + Space`
>---
>  - List all available **Custom Labels** into your project (need to download to the local project). Write `label.` to show all available labels. When select one label, Aura Helper automatically will be put the Custom Labels format on Aura files. (Example: if select `Label.thisIsOneLabel` Aura Helper type `{!$Label.c.thisIsOneLabel}` or `{!$Label.yourNamespace.thisIsOneLabel}` if has a Namespace active in your org)
> 
> ![Aura IntelliSense Example](https://media.giphy.com/media/vDOqLuB9H1MvT5Z47u/giphy.gif)
>---
>  - Provide **SOQL IntelliSense** options to complete projection query fields (including Lookup fields) and support to list and show to pick all fields from Lookup relationships (without deep limit). Only need detect the `SELECT` and `FROM` clauses to provide completions. *Also work String queries.* Only need to press `Ctrl + Space` into a query.
>---
>  - List all available **SObjects** stored in your org (need to execute *Refresh All SObjects Index* command) or list all available SObjects into your local project. Only need to press `Ctrl + Space` 
>---
>  - List all **fields from an SObject** if you write the API Name (And all field related information). Example: Write `Account.` to show all Account fields.
>---
> - List all available **Record Types from a SObject** (Name and DeveloperName) and can *replace it to the String value* Example: `Account.yourRecordTypeName` will be transform to `'yourRecordTypeName'`.
>---
>  - List all **picklist values from a SObject field** to *replace it with the picklist value* Example: `Account.picklistField__c.picklistValue` will be transform to `'picklistValue'`.
> 
> ![Aura IntelliSense Example](https://media.giphy.com/media/hRn5ciyM7uOwzromzL/giphy.gif)
>---
>  - **Hundreds of Snippets** (with variants) to create *System components* quickly. Has several prefix to active the snippets, depending of the Component Namespace, use `ltn.` to show all Ligtning Namespace components, `aura.` to show all Aura Namespace components... Also has SLDS components snippets with `slds.` activation. Show [**Snippets**](Snippets) page to learn more about it and show all available snippets.
> 
> ![Aura IntelliSense Example 5](https://media.giphy.com/media/tuTAHGI5IxlDxxOlpC/giphy.gif)
>---

<br/>

## [**Aura JavaScript IntelliSense**](#aura-javascript-intellisense)
Aura Helper also implements IntelliSense to JavaSript Aura Files to provide a complete Aura IntelliSense system.

>---
>  - List **All component Aura Attributes**, incluiding *inherited attributes from parent components*. Only need to write `v.` to show all. If you select one attribute, Aura Helper can detect if is called from String to complete with quottes symbol('). For example. If you write `v.` and select one attribute Aura Helper will be write `v.yourAttribute` or `'v.yourAttribute'`.
> 
> ![JS IntelliSense Example](https://media.giphy.com/media/ep9bKDmhbRItaVtO9k/giphy.gif)
>---
>  - List **All Apex Controller Methods**, including *inherited method from parent components*. Only need to write `c.` to show all. If you select one function, Aura Helper can detect if is called from String to complete with quottes symbol('). For example. If you write `c.` and select one attribute Aura Helper will be write `c.myMethod` or `'c.myMethod'`.
> 
> ![JS IntelliSense Example](https://media.giphy.com/media/MPNNtxarKPX47aI4hA/giphy.gif)
>---
>  - Complete **Apex Classes Method Params Object** automatically. When you write `c.` and list all Apex Controller Functions, you will see some elements like `c.myMethod.params`. If you select one of this, Aura Helper will bne write the Javascript object with all fields and comments with the datatype. Aura Helper can detect where is called to complete the body according the use case.
> 
> ![JS IntelliSense Example](https://media.giphy.com/media/MPNNtxarKPX47aI4hA/giphy.gif)
>---
>  - List all **Helper file Functions**, including *inherited functions from parent components*. Only need to write `helper.` to show all.
> 
> ![JS IntelliSense Example](https://media.giphy.com/media/R7tzUxqZq58sli9kKE/giphy.gif)
>---
>  - List all available **classes**, **Enums**, **Interfaces**..., including **Apex Namespaces** and **System classes** with descriptions, documentation links and to much more info. Only need to press `Ctrl + Space`
> 
> ![JS IntelliSense Example](https://media.giphy.com/media/dZeK4N7Ej5Y3W4xGnS/giphy.gif)
>---
> - List all **methods**, **class fields,**, **inner classes** and other **class members** from All **System Classes and Namespaces** (more than 1000 classes). Only need to press `Ctrl + Space`
>---
>  - List all available **Custom Labels** into your project (need to download to the local project). Write `label.` to show all available labels. When select one label, Aura Helper automatically will be put the Custom Labels format on Aura JavaScript files. (Example: if select `Label.thisIsOneLabel` Aura Helper type `$A.get('$Label.c.thisIsOneLabel')` or `$A.get('$Label.yourNamespace.thisIsOneLabel')` if has a Namespace active in your org)
> 
> ![JS IntelliSense Example](https://media.giphy.com/media/cTOFp7ccQol8Ow43Fd/giphy.gif)
>---  
>  - Provide **SOQL IntelliSense** options to complete projection query fields (including Lookup fields) and support to list and show to pick all fields from Lookup relationships (without deep limit). Only need detect the `SELECT` and `FROM` clauses to provide completions. *Also work String queries.* Only need to press `Ctrl + Space` into a query.
> 
> ![JS IntelliSense Example](https://media.giphy.com/media/yQuUdy4Oh0NfeQPeMN/giphy.gif)
>---
>  - List all available **SObjects** stored in your org (need to execute *Refresh All SObjects Index* command) or list all available SObjects into your local project. Only need to press `Ctrl + Space` 
>---
>  - List all **fields from an SObject** if you write the API Name (And all field related information). Example: Write `Account.` to show all Account fields.
>---
>  - List all available **Record Types from a SObject** (Name and DeveloperName) and can *replace it to the String value* Example: `Account.yourRecordTypeName` will be transform to `'yourRecordTypeName'`. Aura Helper can detect if the suggetion is on a String to put or not the quottes symbol (')
>---
>  - List all **picklist values from a SObject field** to *replace it with the picklist value* Example: `Account.picklistField__c.picklistValue` will be transform to `'picklistValue'`. Aura Helper can detect if the suggetion is on a String to put or not the quottes symbol (')
> 
> ![JS IntelliSense Example](https://media.giphy.com/media/RJqBkW8QiJI7Txih6G/giphy.gif)
>---
>  - **Some utils Snippets** (with variants) to create JavaScript unit codes easy. Only need to write `js.` to show all snippets.
> 
> ![JS IntelliSense Example](https://media.giphy.com/media/iM1aznbVUBTwFOa5WI/giphy.gif)
>---



