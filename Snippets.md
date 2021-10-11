# [**Aura Helper Snippets**](#snippets)

Aura Helper has more than 200 snippets for [**Aura**](#aura-snippets), [**JavaScript**](#js-snippets) and [**SLDS**](#slds-snippets) to create to many code units in seconds:

## [**Aura**](#aura-snippets)

### [**Aura Attribute**](#aura-0)

Create Aura Attribute Code Unit (aura:attribute) 

[Documentation](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/components_attributes.htm)

- **Activation**: **`aura.attribute`**

#### **Snippet**

	<aura:attribute name="${1:name}" type="${2:type}" default="${3:defValue}" access="${4:access}" description="${5:description}"/>

### [**Aura Handler**](#aura-1)

Create Aura Handler Code Unit (aura:handler) 

[Documentation](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/events_component.htm)

- **Activation**: **`aura.handler`**

#### **Snippet**

	<aura:handler name="${1:name}" value="${2:value}" action="{!c.${3:jsAction}}" />

### [**Aura Init Handler**](#aura-2)

Create Initialization Component Aura Handler Code Unit (aura:handler) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/aura:valueInit/documentation

- **Activation**: **`aura.initHandler`**

#### **Snippet**

	<aura:handler name="init" value="{!this}" action="{!c.doInit}" />

### [**Aura Event Handler**](#aura-3)

Create Aura Component Event Handler Code Unit (aura:handler) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/aura:componentEvent/specification)

- **Activation**: **`aura.eventHandler`**

#### **Snippet**

	<aura:handler name="${1:name}" event="c:${2:event}" action="{!c.${3:jsAction}}" />

### [**Aura App Event Handler**](#aura-4)

Create Aura Application Event Handler Code Unit (aura:handler) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/aura:applicationEvent/specification)

- **Activation**: **`aura.appEventHandler`**

#### **Snippet**

	<aura:handler event="c:${1:event}" action="{!c.${2:jsAction}}"/>

### [**Aura Location Change Handler**](#aura-5)

Create Aura Location Change Handler Code Unit (aura:handler) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/aura:locationChange/documentation)

- **Activation**: **`aura.onLocationChange`**

#### **Snippet**

	<aura:handler event="aura:locationChange" action="{!c.${1:jsAction}}"/>

### [**Aura System Error Handler**](#aura-6)

Create Aura System Error Handler Code Unit (aura:handler) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/aura:systemError/documentation)

- **Activation**: **`aura.onSystemError`**

#### **Snippet**

	<aura:handler event="aura:systemError" action="{!c.${1:jsAction}}"/>

### [**Aura Value Changed Handler**](#aura-7)

Create Aura Value Changed Handler Code Unit (aura:handler) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/aura:valueChange/documentation)

- **Activation**: **`aura.onValueChanged`**

#### **Snippet**

	<aura:handler name="change" value="{!${2:value}}" action="{!c.${3:jsAction}}"/>

### [**Aura Destroy Handler**](#aura-8)

Create Aura Component Destroy Handler Code Unit (aura:handler) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/aura:valueDestroy/documentation)

- **Activation**: **`aura.onDestroy`**

#### **Snippet**

	<aura:handler name="destroy" value="{!this}" action="{!c.${1:jsAction}}"/>

### [**Aura Render Handler**](#aura-9)

Create Aura Component Render Handler Code Unit (aura:handler) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/aura:valueRender/documentation)

- **Activation**: **`aura.onRender`**

#### **Snippet**

	<aura:handler name="render" value="{!this}" action="{!c.${1:jsAction}}"/>

### [**Aura Register Event**](#aura-10)

Create Aura Event Registration Code Unit (aura:registerEvent) 

[Documentation](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/events_component_fire.htm)

- **Activation**: **`aura.registerEvent`**

#### **Snippet**

	<aura:registerEvent name="${1:name}" type="c:${2:type}" />

### [**Aura Render If**](#aura-11)

Create Aura Render If Code Unit (aura:renderIf) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/aura:renderIf/documentation)

- **Activation**: **`aura.renderIf`**

#### **Snippet**

	<aura:renderIf isTrue="{!${1:isTrue}}">
		${0:<!-- Code when is true -->}
		<aura:set attribute="else">
			<!-- Code when is false -->
		</aura:set>
	</aura:renderIf>

### [**Aura If**](#aura-12)

Create Aura If Code Unit (aura:if) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/aura:if/documentation)

- **Activation**: **`aura.if`**

#### **Snippet**

	<aura:if isTrue="{!${1:isTrue}}">
		${0:<!-- Code when is true -->}
		<aura:set attribute="else">
			<!-- Code when is false -->
		</aura:set>
	</aura:if>

### [**Aura Iteration**](#aura-13)

Create Aura Iteration Code Unit (aura:iteration) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/aura:iteration/documentation)

- **Activation**: **`aura.iteration`**

#### **Snippet**

	<aura:iteration items="{!${1:items}}" var="${2:item}">
		${0:<!-- Code for repeat -->}
	</aura:iteration>



## [**Ltng**](#ltng-snippets)

### [**Lightning Style**](#ltng-0)

Create ltng Required Code Unit for CSS Styles (ltng:require) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ltng:require/documentation)

- **Activation**: **`ltng.style`**

#### **Snippet**

	<ltng:require styles="${1:cssStyle}">

### [**Lightning Script**](#ltng-1)

Create ltng Required Code Unit for load scripts (ltng:require) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ltng:require/documentation)

- **Activation**: **`ltng.script`**

#### **Snippet**

	<ltng:require script="${1:cssStyle}">

### [**Lightning Style After Load**](#ltng-2)

Create ltng Required Code Unit for CSS Styles with afterScriptsLoaded attribute (ltng:require) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ltng:require/documentation)

- **Activation**: **`ltng.styleAfterLoad`**

#### **Snippet**

	<ltng:require styles="${1:cssStyle}">

### [**Lightning Script After Load**](#ltng-3)

Create ltng Required Code Unit for load scripts with afterScriptsLoaded attribute (ltng:require) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ltng:require/documentation)

- **Activation**: **`ltng.scriptAfterLoad`**

#### **Snippet**

	<ltng:require script="${1:cssStyle}" afterScriptsLoaded="{!c.${2:jsAction}}">



## [**Force**](#force-snippets)

### [**Force Record View**](#force-0)

Create Force Record View Code Unit (force:recordView) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/force:recordView/documentation)

- **Activation**: **`force.recordView`**

#### **Snippet**

	<force:recordView recordId="{!${1:recordId}}" />

### [**Force Record Edit**](#force-1)

Create Force Record Edit Code Unit (force:recordEdit) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/force:recordEdit/documentation)

- **Activation**: **`force.recordEdit`**

#### **Snippet**

	<force:recordEdit aura:id="${1:auraId}" recordId="{!${2:recordId}}"/>

### [**Force Record Data**](#force-2)

Create Force Record Data Code Unit (force:recordData) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/force:recordData/documentation)

- **Activation**: **`force.recordData`**

#### **Snippet**

	<force:recordData aura:id="${1:auraId}" recordId="{!${2:recordId}}" fields="${3:fields}" targetFields="${4:targetFields}" targetError="${5:targetError}"/>

### [**Force Output Field**](#force-3)

Create Force Output Field Code Unit (force:outputField) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/force:outputField/documentation)

- **Activation**: **`force.outputField`**

#### **Snippet**

	<force:outputField value="{!${1:field}}"/>

### [**Force Input Field**](#force-4)

Create Force Input Field Code Unit (force:inputField) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/force:inputField/documentation)

- **Activation**: **`force.inputField`**

#### **Snippet**

	<force:inputField value="{!${1:field}}"/>

### [**Force Canvas App**](#force-5)

Create Force Canvas App Code Unit (force:canvasApp) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/force:canvasApp/documentation)

- **Activation**: **`force.canvasApp`**

#### **Snippet**

	<force:canvasApp developerName="${1:devName}" namespacePrefix="${2:nsPrefix}"/>



## [**Force Chatter**](#forceChatter-snippets)

### [**Force Chatter Feed**](#forceChatter-0)

Create Force Chatter Feed Code Unit (forceChatter:feed) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/forceChatter:feed/documentation)

- **Activation**: **`forceChatter.feed`**

#### **Snippet**

	<forceChatter:feed type="${1:type}"/>

### [**Force Chatter Publisher**](#forceChatter-1)

Create Force Chatter Publisher Code Unit (forceChatter:publisher) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/forceChatter:publisher/documentation)

- **Activation**: **`forceChatter.publisher`**

#### **Snippet**

	<forceChatter:publisher context="${1:context}"/>



## [**Force Community**](#forceCommunity-snippets)

### [**Force Community App Launcher**](#forceCommunity-0)

Create Force Community App Launcher Code Unit (forceCommunity:appLauncher) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/forceCommunity:appLauncher/documentation)

- **Activation**: **`forceCommunity.appLauncher`**

#### **Snippet**

	<forceCommunity:appLauncher/>

### [**Force Community Notifications**](#forceCommunity-1)

Create Force Community Notifications Code Unit (forceCommunity:notifications) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/forceCommunity:notifications/documentation)

- **Activation**: **`forceCommunity.notifications`**

#### **Snippet**

	<forceCommunity:notifications/>

### [**Force Community Route Link**](#forceCommunity-2)

Create Force Community Route Link Code Unit (forceCommunity:routeLink) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/forceCommunity:routeLink/documentation)

- **Activation**: **`forceCommunity.routeLink`**

#### **Snippet**

	<forceCommunity:routeLink id="{!${1:id}}" class="{!${2:cssClass}}" title="${3:title}" label="${4:label}" routeInput="{!${5:routeInput}}" onClick="{!c.${6:jsAction}}"/>

### [**Force Community Wave Dashboard**](#forceCommunity-3)

Create Force Community Wave Dashboard Code Unit (forceCommunity:waveDashboard) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/forceCommunity:waveDashboard/documentation)

- **Activation**: **`forceCommunity.waveDashboard`**

#### **Snippet**

	<forceCommunity:waveDashboard dashboardId="{!${1:dashboardId}}"/>



## [**Lightning**](#ltn-snippets)

### [**Lightning Accordion**](#ltn-0)

Create Lightning Accordion Code Unit (lightning:accordion) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:accordion/documentation)

- **Activation**: **`ltn.accordion`**

#### **Snippet**

	<lightning:accordion aura:id="${1:auraId}" activeSectionName="${2:activeSection}">
		$0
	</lightning:accordion>

### [**Lightning Accordion Section**](#ltn-1)

Create Lightning Accordion Section Code Unit (lightning:accordionSection) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:accordionSection/documentation)

- **Activation**: **`ltn.accordionSection`**

- **Alternative Activation**: **`ltn.accSection`**

#### **Snippet**

	<lightning:accordionSection name="${1:sectionName}" label="${2:sectionLabel}">
		<aura:set attribute="actions">
			$0
		</aura:set>
		<aura:set attribute="body">
			
		</aura:set>
	</lightning:accordionSection>

### [**Lightning Avatar**](#ltn-2)

Create Lightning Avatar Code Unit (lightning:avatar) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:avatar/documentation)

- **Activation**: **`ltn.avatar`**

#### **Snippet**

	<lightning:avatar src="${1:imgSource}" initials="${2:initials}" fallbackIconName="${3:iconName}" alternativeText="${4:altText}"/>

### [**Lightning Breadcrums Section**](#ltn-3)

Create Lightning Breadcrums Section Code Unit (lightning:breadcrumbs) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:breadcrumbs/documentation)

- **Activation**: **`ltn.breadcrumbs`**

#### **Snippet**

	<lightning:breadcrumbs>
		$0
	</lightning:breadcrumbs>

### [**Lightning Breadcrum**](#ltn-4)

Create Lightning Breadcrum Code Unit (lightning:breadcrumb) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:breadcrumb/documentation)

- **Activation**: **`ltn.breadcrumb`**

#### **Snippet**

	<lightning:breadcrumb label="${1:label}" href="${2:path}"/>

### [**Lightning Button**](#ltn-5)

Create Lightning Button Code Unit (lightning:button) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:button/documentation)

- **Activation**: **`ltn.button`**

#### **Snippet**

	<lightning:button variant="${1:variant}" label="${2:label}" title="${3:title}" onclick="{!c.${4:jsAction}}" />

### [**Lightning Button Brand**](#ltn-6)

Create Lightning Button Brand Code Unit (lightning:button) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:button/documentation)

- **Activation**: **`ltn.buttonBrand`**

#### **Snippet**

	<lightning:button variant="brand" label="${1:label}" title="${2:title}" onclick="{!c.${3:jsAction}}" />

### [**Lightning Button Neutral**](#ltn-7)

Create Lightning Button Neutral Code Unit (lightning:button) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:button/documentation)

- **Activation**: **`ltn.buttonNeutral`**

#### **Snippet**

	<lightning:button label="${1:label}" title="${2:title}" onclick="{!c.${3:jsAction}}" />

### [**Lightning Button Destructive**](#ltn-8)

Create Lightning Button Destructive Code Unit (lightning:button) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:button/documentation)

- **Activation**: **`ltn.buttonDestructive`**

#### **Snippet**

	<lightning:button variant="destructive" label="${1:label}" title="${2:title}" onclick="{!c.${3:jsAction}}" />

### [**Lightning Button Success**](#ltn-9)

Create Lightning Button Success Code Unit (lightning:button) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:button/documentation)

- **Activation**: **`ltn.buttonSuccess`**

#### **Snippet**

	<lightning:button variant="success" label="${1:label}" title="${2:title}" onclick="{!c.${3:jsAction}}" />

### [**Lightning Button Group**](#ltn-10)

Create Lightning Button Group Code Unit (lightning:buttonGroup) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:buttonGroup/documentation)

- **Activation**: **`ltn.buttonGroup`**

- **Alternative Activation**: **`ltn.buttonGrp`**

#### **Snippet**

	<lightning:buttonGroup>
		${0:<!-- Put your buttons here -->}
	</lightning:buttonGroup>

### [**Lightning Button Icon**](#ltn-11)

Create Lightning Button Icon Code Unit (lightning:buttonIcon) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:buttonIcon/documentation)

- **Activation**: **`ltn.buttonIcon`**

#### **Snippet**

	<lightning:buttonIcon iconName="${1:iconName}" variant="${2:variant}" onclick="{!c.${3:jsAction}}" alternativeText=${4:altText}/>

### [**Lightning Button Icon Stateful**](#ltn-12)

Create Lightning Button Icon Stateful Code Unit (lightning:buttonIconStateful) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:buttonIconStateful/documentation)

- **Activation**: **`ltn.buttonIconStateful`**

#### **Snippet**

	<lightning:buttonIconStateful iconName="${1:iconName}" selected="{!${2:selected}}" onclick="{!c.${3:jsAction}}" alternativeText=${4:altText} />

### [**Lightning Button Menu**](#ltn-13)

Create Lightning Button Menu Code Unit (lightning:buttonMenu) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:buttonMenu/documentation)

- **Activation**: **`ltn.buttonMenu`**

#### **Snippet**

	<lightning:buttonMenu aura:id="${1:auraId}" onselect="{!c.${2:jsAction}}" alternativeText="${3:altText}">
		${0:<!-- Put your menu items here (lightning:menuItem) -->}
	</lightning:buttonMenu>

### [**Lightning Button Stateful**](#ltn-14)

Create Lightning Button Stateful Code Unit (lightning:buttonStateful) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:buttonStateful/documentation)

- **Activation**: **`ltn.buttonStateful`**

#### **Snippet**

	<lightning:buttonStateful labelWhenOff="${1:labelOff}" labelWhenOn="${2:labelOn}" labelWhenHover="${3:labelHover}" iconNameWhenOff="${4:iconOff}" iconNameWhenOn="${5:iconCheck}" iconNameWhenHover="${6:iconHover}" state="{!c.${7:jsAction}}" onclick="{!c.${8:jsAction}}"/>

### [**Lightning Card**](#ltn-15)

Create Lightning Card Code Unit (lightning:card) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:card/documentation)

- **Activation**: **`ltn.card`**

#### **Snippet**

	<lightning:card footer="${1:cardFooter}" title="${2:cardTitle}">
		<aura:set attribute="actions">
		</aura:set>
		${0:<!-- Put your card body here -->}
	</lightning:card>

### [**Lightning Carousel**](#ltn-16)

Create Lightning Carousel Code Unit (lightning:carousel) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:carousel/documentation)

- **Activation**: **`ltn.carousel`**

#### **Snippet**

	<lightning:carousel disableAutoRefresh="${1:false}" disableAutoScroll="${2:false}">
		${0:<!-- Put your Carousel images here (lightning:carouselImage) -->}
	</lightning:card>

### [**Lightning Carousel Image**](#ltn-17)

Create Lightning Carousel Image Code Unit (lightning:carouselImage) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:carouselImage/documentation)

- **Activation**: **`ltn.carouselImage`**

#### **Snippet**

	<lightning:carouselImage src="${1:imageSource}" header="${2:imageHeader}" description="${3:imageDesc}" alternativeText="${4:altText}" href ="${5:link}">

### [**Lightning Checkbox Group**](#ltn-18)

Create Lightning Check Box Group Code Unit (lightning:checkboxGroup) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:checkboxGroup/documentation)

- **Activation**: **`ltn.checkboxGroup`**

- **Alternative Activation**: **`ltn.checkboxGrp`**

#### **Snippet**

	<lightning:checkboxGroup name="${1:groupName}" label="${2:groupLabel}" options="{!${3:options}}" value="{!${4:value}}" onchange="{!c.${5:jsAction}}"/>

### [**Lightning Click to Deal Service**](#ltn-19)

Create Lightning Click to Dial Service Code Unit (lightning:clickToDialService) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:clickToDialService/documentation)

- **Activation**: **`ltn.clickToDialService`**

#### **Snippet**

	<lightning:clickToDialService aura:id="${1:auraId}"/>

### [**Lightning Click to Deal**](#ltn-20)

Create Lightning Click to Dial Code Unit (lightning:clickToDial) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:clickToDial/documentation)

- **Activation**: **`ltn.clickToDial`**

#### **Snippet**

	<lightning:clickToDial value="${1:value}" recordId="{!${2:recordId}}" params="${3:parameters}"/>

### [**Lightning Combobox**](#ltn-21)

Create Lightning Combobox Code Unit (lightning:combobox) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:combobox/documentation)

- **Activation**: **`ltn.combobox`**

#### **Snippet**

	<lightning:combobox name="${1:name}" label="${2:label}" value="${3:startValue}" placeholder="${4:placeholder}" options="{!${5:value}}" onchange="{!c.${6:jsAction}}"/>

### [**Lightning Container**](#ltn-22)

Create Lightning Container Code Unit (lightning:container) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:container/documentation)

- **Activation**: **`ltn.container`**

#### **Snippet**

	<lightning:container aura:id="${1:auraId}" src="${2:contentSource}" onmessage="{!c.${3:jsAction}}" onerror="{!c.${4:jsAction}}"/>

### [**Lightning Data Table**](#ltn-23)

Create Lightning Data Table Code Unit (lightning:datatable) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:datatable/documentation)

- **Activation**: **`ltn.datatable`**

#### **Snippet**

	<lightning:datatable keyField="${1:keyField}" data="{!${2:dataSet}}" columns="{!${3:columns}}" hideCheckboxColumn="${4:true}"/>

### [**Lightning Dual List Box**](#ltn-24)

Create Lightning Dual List Box Code Unit (lightning:dualListbox) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:dualListbox/documentation)

- **Activation**: **`ltn.dualListBox`**

#### **Snippet**

	<lightning:dualListbox name="${1:listName}" label="${2:label}" sourceLabel="${3:sourceLabel}" selectedLabel="${4:selectedLabel}" fieldLevelHelp="${5:help}" options="{!${6:value}}" onchange="{!c.${7:jsAction}}"/>

### [**Lightning Dynamic Icon Ellie**](#ltn-25)

Create Lightning Dynamic Icon Ellie Type Code Unit (lightning:dynamicIcon) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:dynamicIcon/documentation)

- **Activation**: **`ltn.dynamicIconEllie`**

#### **Snippet**

	<lightning:dynamicIcon type="ellie" alternativeText="${1:altText}"/>

### [**Lightning Dynamic Icon EQ**](#ltn-26)

Create Lightning Dynamic Icon EQ Type Code Unit (lightning:dynamicIcon) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:dynamicIcon/documentation)

- **Activation**: **`ltn.dynamicIconEQ`**

#### **Snippet**

	<lightning:dynamicIcon type="eq" option="${1:playOrStop}" alternativeText="${2:altText}"/>

### [**Lightning Dynamic Icon Score**](#ltn-27)

Create Lightning Dynamic Icon Score Type Code Unit (lightning:dynamicIcon) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:dynamicIcon/documentation)

- **Activation**: **`ltn.dynamicIconScore`**

#### **Snippet**

	<lightning:dynamicIcon type="score" option="${1:positiveOrNegative}" alternativeText="${2:altText}"/>

### [**Lightning Dynamic Icon Strength**](#ltn-28)

Create Lightning Dynamic Icon Strength Type Code Unit (lightning:dynamicIcon) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:dynamicIcon/documentation)

- **Activation**: **`ltn.dynamicIconStrength`**

#### **Snippet**

	<lightning:dynamicIcon type="strength" option="${1:value}" alternativeText="${2:altText}"/>

### [**Lightning Dynamic Icon Trend**](#ltn-29)

Create Lightning Dynamic Icon Trend Type Code Unit (lightning:dynamicIcon) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:dynamicIcon/documentation)

- **Activation**: **`ltn.dynamicIconTrend`**

#### **Snippet**

	<lightning:dynamicIcon type="trend" option="${1:neutralUpOrDown}" alternativeText="${2:altText}"/>

### [**Lightning Dynamic Icon Waffle**](#ltn-30)

Create Lightning Dynamic Icon Waffle Type Code Unit (lightning:dynamicIcon) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:dynamicIcon/documentation)

- **Activation**: **`ltn.dynamicIconWaffle`**

#### **Snippet**

	<lightning:dynamicIcon type="waffle" alternativeText="${1:altText}"/>

### [**Lightning File Card**](#ltn-31)

Create Lightning File Card Code Unit (lightning:fileCard) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:fileCard/documentation)

- **Activation**: **`ltn.fileCard`**

#### **Snippet**

	<lightning:fileCard fileId="{!${1:fileId}}" description="${1:description}"/>

### [**Lightning File Upload**](#ltn-32)

Create Lightning File Upload Code Unit (lightning:fileUpload) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:fileUpload/documentation)

- **Activation**: **`ltn.fileUpload`**

#### **Snippet**

	<lightning:fileUpload name="${1:altText}" label="${2:label}" multiple="${3:false}" accept="{!${4:extensionList}}" disabled="${5:false}" recordId="{!${6:recordId}}" onuploadfinished="{!c.${7:jsAction}}"/>

### [**Lightning Flexi Page Region Info**](#ltn-33)

Create Lightning Flexi Page Region Info Code Unit (lightning:flexipageRegionInfo) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:flexipageRegionInfo/documentation)

- **Activation**: **`ltn.flexipageRegionInfo`**

#### **Snippet**

	<lightning:flexipageRegionInfo width="{!${1:extensionList}}"/>

### [**Lightning Flow**](#ltn-34)

Create Lightning Flow Code Unit (lightning:flow) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:flow/documentation)

- **Activation**: **`ltn.flow`**

#### **Snippet**

	<lightning:flow aura:id="${1:auraId}" onstatuschange="{!c.${2:jsAction}}"/>

### [**Lightning Formatted Address**](#ltn-35)

Create Lightning Formatted Address Code Unit (lightning:formattedAddress) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedAddress/documentation)

- **Activation**: **`ltn.formattedAddress`**

#### **Snippet**

	<lightning:formattedAddress street="{!${1:street}}" city="{!${2:city}}" country="{!${3:country}}" province="{!${4:province}}" postalCode="{!${5:postalCode}}"/>

### [**Lightning Formatted Address Map**](#ltn-36)

Create Lightning Formatted Address With Map Code Unit (lightning:formattedAddress) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedAddress/documentation)

- **Activation**: **`ltn.formattedAddressMap`**

#### **Snippet**

	<lightning:formattedAddress street="{!${1:street}}" city="{!${2:city}}" country="{!${3:country}}" province="{!${4:province}}" postalCode="{!${5:postalCode}}" showStaticMap="true"/>

### [**Lightning Formatted Date**](#ltn-37)

Create Lightning Formatted Date Code Unit (lightning:formattedDateTime) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedDateTime/documentation)

- **Activation**: **`ltn.formattedDate`**

#### **Snippet**

	<lightning:formattedDateTime value="{!${1:timeInMillis}}" year="${2:numeric}" month="${3:short}" day="${4:2-digit}" weekday="${5:long}"/>

### [**Lightning Formatted Time**](#ltn-38)

Create Lightning Formatted Time Code Unit (lightning:formattedDateTime) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedDateTime/documentation)

- **Activation**: **`ltn.formattedTime`**

#### **Snippet**

	<lightning:formattedDateTime value="{!${1:timeInMillis}}" hour="${2:2-digit}" minute="${3:2-digit}" second="${4:2-digit}" hour12="${5:false}"/>

### [**Lightning Formatted Date Time**](#ltn-39)

Create Lightning Formatted Date Time Code Unit (lightning:formattedDateTime) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedDateTime/documentation)

- **Activation**: **`ltn.formattedDateTime`**

#### **Snippet**

	<lightning:formattedDateTime value="{!${1:timeInMillis}}" year="${2:numeric}" month="${3:numeric}" day="${4:numeric}" hour="${5:2-digit}" minute="${6:2-digit}" second="${7:2-digit}" hour12="${8:false}"/>

### [**Lightning Formatted Email**](#ltn-40)

Create Lightning Formatted Email Code Unit (lightning:formattedEmail) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedEmail/documentation)

- **Activation**: **`ltn.formattedEmail`**

#### **Snippet**

	<lightning:formattedEmail value="{!${1:email}}" />

### [**Lightning Formatted Location**](#ltn-41)

Create Lightning Formatted Location Code Unit (lightning:formattedLocation) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedLocation/documentation)

- **Activation**: **`ltn.formattedLocation`**

#### **Snippet**

	<lightning:formattedLocation latitude="{!${1:latitude}}" longitude="{!${2:longitude}}"/>

### [**Lightning Formatted Name**](#ltn-42)

Create Lightning Formatted Name Code Unit (lightning:formattedName) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedName/documentation)

- **Activation**: **`ltn.formattedName`**

#### **Snippet**

	<lightning:formattedName aura:id="${1:auraId}" firstName="{!${2:firstName}}" middleName="{!${3:middleName}}" lastName="{!${4:lastName}}" informalName="{!${5:informalName}}" suffix="{!${6:suffix}}" salutation="{!${6:salutation}}"/>

### [**Lightning Formatted Name Short**](#ltn-43)

Create Lightning Formatted Name Short Code Unit (lightning:formattedName) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedName/documentation)

- **Activation**: **`ltn.formattedNameShort`**

#### **Snippet**

	<lightning:formattedName aura:id="${1:auraId}" firstName="{!${2:firstName}}" middleName="{!${3:middleName}}" lastName="{!${4:lastName}}" informalName="{!${5:informalName}}" suffix="{!${6:suffix}}" salutation="{!${6:salutation}}" format="short"/>

### [**Lightning Formatted Number Decimal**](#ltn-44)

Create Lightning Formatted Decimal Number Code Unit (lightning:formattedNumber) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedNumber/documentation)

- **Activation**: **`ltn.formattedNumberDecimal`**

#### **Snippet**

	<lightning:formattedNumber value="{!${1:value}}" minimumSignificantDigits="{!${2:minimumSignificantDigits}}" style="decimal"/>

### [**Lightning Formatted Number Currency**](#ltn-45)

Create Lightning Formatted Currency Code Unit (lightning:formattedNumber) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedNumber/documentation)

- **Activation**: **`ltn.formattedNumberCurrency`**

#### **Snippet**

	<lightning:formattedNumber value="{!${1:value}}" currencyCode="{!${3:currencyCode}}" currencyDisplayAs="${4:code}" style="currency"/>

### [**Lightning Formatted Number Percent**](#ltn-46)

Create Lightning Formatted Percent Code Unit (lightning:formattedNumber) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedNumber/documentation)

- **Activation**: **`ltn.formattedNumberPercent`**

#### **Snippet**

	<lightning:formattedNumber value="{!${1:value}}" minimumSignificantDigits="{!${2:minimumSignificantDigits}}" style="percent"/>

### [**Lightning Formatted Phone**](#ltn-47)

Create Lightning Formatted Phone Code Unit (lightning:formattedPhone) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedPhone/documentation)

- **Activation**: **`ltn.formattedPhone`**

#### **Snippet**

	<lightning:formattedPhone value="{!${1:value}}"/>

### [**Lightning Formatted Rich Text**](#ltn-48)

Create Lightning Formatted Rich Text Code Unit (lightning:formattedRichText) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedRichText/documentation)

- **Activation**: **`ltn.formattedRichText`**

#### **Snippet**

	<lightning:formattedRichText value="{!${1:value}}"/>

### [**Lightning Formatted Text**](#ltn-49)

Create Lightning Formatted Text Code Unit (lightning:formattedText) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedText/documentation)

- **Activation**: **`ltn.formattedText`**

#### **Snippet**

	<lightning:formattedText value="{!${1:value}}" linkify="${2:true}"/>

### [**Lightning Formatted URL**](#ltn-50)

Create Lightning Formatted Text Code Unit (lightning:formattedUrl) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:formattedUrl/documentation)

- **Activation**: **`ltn.formattedUrl`**

#### **Snippet**

	<lightning:formattedUrl value="{!${1:value}}"/>

### [**Lightning Help Text**](#ltn-51)

Create Lightning Help Text Code Unit (lightning:helptext) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:helptext/documentation)

- **Activation**: **`ltn.helptext`**

#### **Snippet**

	<lightning:helptext content="${1:helpText}"/>

### [**Lightning Icon**](#ltn-52)

Create Lightning Icon Code Unit (lightning:icon) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:icon/documentation)

- **Activation**: **`ltn.icon`**

#### **Snippet**

	<lightning:icon iconName="${1:iconName}" alternativeText="${2:altText}" size="${3:size}"/>

### [**Lightning Input Date**](#ltn-53)

Create Lightning Input Date Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputDate`**

#### **Snippet**

	<lightning:input type="date" aura:id="${1:auraId}" name="${2:name}" label="${3:label}" value="{!${4:value}}" placeholder="{!${5:placeholder}}"/>

### [**Lightning Input DateTime**](#ltn-54)

Create Lightning Input DateTime Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputDateTime`**

#### **Snippet**

	<lightning:input type="datetime" aura:id="${1:auraId}" name="${2:name}" label="${3:label}" value="{!${4:value}}" placeholder="{!${5:placeholder}}"/>

### [**Lightning Input Time**](#ltn-55)

Create Lightning Input Time Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputTime`**

#### **Snippet**

	<lightning:input type="time" aura:id="${1:auraId}" name="${2:name}" label="${3:label}" value="{!${4:value}}" placeholder="{!${5:placeholder}}"/>

### [**Lightning Input Color**](#ltn-56)

Create Lightning Input Color Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputColor`**

#### **Snippet**

	<lightning:input type="color" aura:id="${1:auraId}" name="${2:name}" label="${3:label}" value="{!${4:value}}" placeholder="{!${5:placeholder}}"/>

### [**Lightning Input File**](#ltn-57)

Create Lightning Input File Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputFile`**

#### **Snippet**

	<lightning:input type="file" aura:id="${1:auraId}" name="${2:name}" label="${3:label}" multiple="${4:false}" accept="${5:extensionList}" onchange="{!c.${6:jsAction}}"/>

### [**Lightning Input Text**](#ltn-58)

Create Lightning Input Text Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputText`**

#### **Snippet**

	<lightning:input aura:id="${1:auraId}" name="${2:name}" label="${3:label}" value="{!${4:value}}" placeholder="{!${5:placeholder}}"/>

### [**Lightning Input Email**](#ltn-59)

Create Lightning Input Email Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputEmail`**

#### **Snippet**

	<lightning:input type="email" aura:id="${1:auraId}" name="${2:name}" label="${3:label}" value="{!${4:value}}" placeholder="{!${5:placeholder}}"/>

### [**Lightning Input Password**](#ltn-60)

Create Lightning Input Password Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputPassword`**

- **Alternative Activation**: **`ltn.inputPwd`**

#### **Snippet**

	<lightning:input type="password" aura:id="${1:auraId}" name="${2:name}" label="${3:label}" value="{!${4:value}}" placeholder="{!${5:placeholder}}"/>

### [**Lightning Input Telephone**](#ltn-61)

Create Lightning Input Telephone Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputTelephone`**

#### **Snippet**

	<lightning:input type="tel" aura:id="${1:auraId}" name="${2:name}" label="${3:label}" value="{!${4:value}}" placeholder="{!${5:placeholder}}"/>

### [**Lightning Input URL**](#ltn-62)

Create Lightning Input URL Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputUrl`**

#### **Snippet**

	<lightning:input type="url" aura:id="${1:auraId}" name="${2:name}" label="${3:label}" value="{!${4:value}}" placeholder="{!${5:placeholder}}"/>

### [**Lightning Input Number**](#ltn-63)

Create Lightning Input Number Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputNumber`**

#### **Snippet**

	<lightning:input type="number" aura:id="${1:auraId}" name="${2:name}" label="${3:label}" value="{!${4:value}}" placeholder="{!${5:placeholder}}"/>

### [**Lightning Input Checkbox**](#ltn-64)

Create Lightning Input Checkbox Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputCheckbox`**

- **Alternative Activation**: **`ltn.inputChk`**

#### **Snippet**

	<lightning:input type="checkbox" aura:id="${1:auraId}" name="${2:name}" label="${3:label}"/>

### [**Lightning Input Checkbox Button**](#ltn-65)

Create Lightning Input Checkbox Button Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputCheckboxButton`**

- **Alternative Activation**: **`ltn.inputChkBtn`**

#### **Snippet**

	<lightning:input type="checkbox-button" aura:id="${1:auraId}" name="${2:name}" label="${3:label}"/>

### [**Lightning Input Toggle**](#ltn-66)

Create Lightning Input Toggle Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputToggle`**

#### **Snippet**

	<lightning:input type="toggle" aura:id="${1:auraId}" name="${2:name}" label="${3:label}"/>

### [**Lightning Input Radio Button**](#ltn-67)

Create Lightning Input Radio Button Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputRadio`**

#### **Snippet**

	<lightning:input type="radio" aura:id="${1:auraId}" name="${2:name}" label="${3:label}" value="${4:value}"/>

### [**Lightning Input Search**](#ltn-68)

Create Lightning Input Search Code Unit (lightning:input) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:input/documentation)

- **Activation**: **`ltn.inputSearch`**

#### **Snippet**

	<lightning:input type="search" aura:id="${1:auraId}" name="${2:name}" label="${3:label}" value="{!${4:value}}"/>

### [**Lightning Input Address**](#ltn-69)

Create Lightning Input Address Code Unit (lightning:inputAddress) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:inputAddress/documentation)

- **Activation**: **`ltn.inputAddress`**

#### **Snippet**

	<lightning:inputAddress addressLabel="${1:addressLabel}" streetLabel="${2:streetLabel}" cityLabel="${3:cityLabel}" countryLabel="${4:countryLabel}" provinceLabel="${5:provinceLabel}" postalCodeLabel="${6:postalCodeLabel}" street="{!${7:street}}" city="{!${8:city}}" country="{!${9:country}}" province="{!${10:province}}" postalCode="{!${11:postalCode}}" fieldLevelHelp="${12:helpText}"/>

### [**Lightning Input Field**](#ltn-70)

Create Lightning Input Field Code Unit (lightning:inputField) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:inputField/documentation)

- **Activation**: **`ltn.inputField`**

#### **Snippet**

	<lightning:inputField fieldName="${1:fieldApiName}"/>

### [**Lightning Input Location**](#ltn-71)

Create Lightning Input Location Code Unit (lightning:inputLocation) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:inputLocation/documentation)

- **Activation**: **`ltn.inputLocation`**

#### **Snippet**

	<lightning:inputLocation label="${1:label}" latitude="${2:latitude}" longitude="${3:longitude}"/>

### [**Lightning Input Name**](#ltn-72)

Create Lightning Input Name Code Unit (lightning:inputName) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:inputName/documentation)

- **Activation**: **`ltn.inputName`**

#### **Snippet**

	<lightning:inputName aura:id="${1:auraId}" label="${2:label}" firstName="{!${3:firstName}}" middleName="{!${4:middleName}}" lastName="{!${5:lastName}}" informalName="{!${6:informalName}}" suffix="{!${7:suffix}}" salutation="{!${8:salutation}}" options="{!${9:salutationOptions}}"/>

### [**Lightning Input Rich Text**](#ltn-73)

Create Lightning Input Rich Text Code Unit (lightning:inputRichText) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:inputRichText/documentation)

- **Activation**: **`ltn.inputRichText`**

#### **Snippet**

	<lightning:inputRichText value="{!${1:value}}" placeholder="{!${2:placeholder}}"/>

### [**Lightning Input Rich Text Bottom Toolbar**](#ltn-74)

Create Lightning Input Rich Text With Bottom Toolbar Code Unit (lightning:inputRichText) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:inputRichText/documentation)

- **Activation**: **`ltn.inputRichTextBottom`**

#### **Snippet**

	<lightning:inputRichText value="{!${1:value}}" placeholder="{!${2:placeholder}}" variant="bottom-toolbar"/>

### [**Lightning Layout**](#ltn-75)

Create Lightning Simple Layout Code Unit (lightning:layout) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:layout/documentation)

- **Activation**: **`ltn.layout`**

#### **Snippet**

	<lightning:layout>
		${0:<!-- Put the content Here -->}
	</lightning:layout>

### [**Lightning Layout Space Center**](#ltn-76)

Create Lightning Layout with Horizontal Align Space and Vertical Align Center Code Unit (lightning:layout) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:layout/documentation)

- **Activation**: **`ltn.layoutSpaceCenter`**

#### **Snippet**

	<lightning:layout horizontalAlign="space" verticalAlign="center">
		${0:<!-- Put the content Here -->}
	</lightning:layout>

### [**Lightning Layout Space Stretch**](#ltn-77)

Create Lightning Layout with Horizontal Align Space and Vertical Align Stretch Code Unit (lightning:layout) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:layout/documentation)

- **Activation**: **`ltn.layoutSpaceStretch`**

#### **Snippet**

	<lightning:layout horizontalAlign="space" verticalAlign="stretch">
		${0:<!-- Put the content Here -->}
	</lightning:layout>

### [**Lightning Layout Spread Center**](#ltn-78)

Create Lightning Layout with Horizontal Align Spread and Vertical Align Center Code Unit (lightning:layout) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:layout/documentation)

- **Activation**: **`ltn.layoutSpreadCenter`**

#### **Snippet**

	<lightning:layout horizontalAlign="spread" verticalAlign="center">
		${0:<!-- Put the content Here -->}
	</lightning:layout>

### [**Lightning Layout Spread Stretch**](#ltn-79)

Create Lightning Layout with Horizontal Align Spread and Vertical Align Stretch Code Unit (lightning:layout) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:layout/documentation)

- **Activation**: **`ltn.layoutSpreadStretch`**

#### **Snippet**

	<lightning:layout horizontalAlign="spread" verticalAlign="stretch">
		${0:<!-- Put the content Here -->}
	</lightning:layout>

### [**Lightning Layout Item**](#ltn-80)

Create Lightning Basic Layout Item Code Unit (lightning:layoutItem) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:layoutItem/documentation)

- **Activation**: **`ltn.layoutItem`**

#### **Snippet**

	<lightning:layoutItem size="${1:size}" padding="around-small">
		${0:<!-- Put the content Here -->}
	</lightning:layoutItem>

### [**Lightning List View**](#ltn-81)

Create Lightning List View Code Unit (lightning:listView) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:listView/documentation)

- **Activation**: **`ltn.listView`**

#### **Snippet**

	<lightning:listView aura:id="${1:auraId}" objectApiName="${2:objApiName}" listName="${3:listName}" rows="${4:rowsNumber}" showSearchBar="${5:true}" showActionBar="${6:false}" enableInlineEdit="${7:true}" showRowLevelActions="${8:false}"/>

### [**Lightning Map**](#ltn-82)

Create Lightning City Map Code Unit (lightning:map) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:map/documentation)

- **Activation**: **`ltn.map`**

#### **Snippet**

	<lightning:map mapMarkers="{!${1:placeholder}}" center="{!${2:center}}" zoomLevel="{!${3:zoomLevel}}" markersTitle="{!${4:markersTitle}}" showFooter="${5:true}"/>

### [**Lightning Menu Item**](#ltn-83)

Create Lightning Menu Item Code Unit (lightning:menuItem) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:menuItem/documentation)

- **Activation**: **`ltn.menuItem`**

#### **Snippet**

	<lightning:menuItem label="${1:label}" value="${2:value}" iconName="${3:iconName}"/>

### [**Lightning Menu Item URL**](#ltn-84)

Create Lightning Menu Item for URL Code Unit (lightning:menuItem) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:menuItem/documentation)

- **Activation**: **`ltn.menuItemUrl`**

#### **Snippet**

	<lightning:menuItem label="${1:label}" href="${2:url}" iconName="${3:iconName}"/>

### [**Lightning Navigation Service**](#ltn-85)

Create Lightning Navigation Service Code Unit (lightning:navigation) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:navigation/documentation)

- **Activation**: **`ltn.navigation`**

#### **Snippet**

	<lightning:navigation aura:id="${1:auraId}"/>

### [**Lightning Navigation Item API**](#ltn-86)

Create Lightning Navigation Item API Code Unit (lightning:navigationItemAPI) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:navigationItemAPI/documentation)

- **Activation**: **`ltn.navigationItemApi`**

#### **Snippet**

	<lightning:navigationItemAPI aura:id="${1:auraId}"/>

### [**Lightning Omni Toolkit API**](#ltn-87)

Create Lightning Omni Toolkit API Code Unit (lightning:omniToolkitAPI) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:omniToolkitAPI/documentation)

- **Activation**: **`ltn.omniToolkitApi`**

#### **Snippet**

	<lightning:omniToolkitAPI aura:id="${1:auraId}"/>

### [**Lightning Output Field**](#ltn-88)

Create Lightning Output Field Code Unit (lightning:outputField) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:outputField/documentation)

- **Activation**: **`ltn.outputField`**

#### **Snippet**

	<lightning:outputField fieldName="${1:fieldAPIName}"/>

### [**Lightning Overlay Library**](#ltn-89)

Create Lightning Overlay Library Code Unit (lightning:overlayLibrary) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:overlayLibrary/documentation)

- **Activation**: **`ltn.overlayLibrary`**

#### **Snippet**

	<lightning:overlayLibrary aura:id="${1:auraId}"/>

### [**Lightning Path**](#ltn-90)

Create Lightning Path Code Unit (lightning:path) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:path/documentation)

- **Activation**: **`ltn.path`**

#### **Snippet**

	<lightning:path aura:id="${1:auraId}" recordId="{!${2:recordId}}" variant="${3:linear}" hideUpdateButton="${4:false}" onselect="{!c.${5:jsAction}}"/>

### [**Lightning Picklist Path**](#ltn-91)

Create Lightning Picklist Path Code Unit (lightning:picklistPath) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:picklistPath/documentation)

- **Activation**: **`ltn.picklistPath`**

#### **Snippet**

	<lightning:picklistPath aura:id="${1:auraId}" recordId="{!${2:recordId}}" variant="${3:linear}" picklistFieldApiName="${4:fieldAPIName}" onselect="{!c.${5:jsAction}}"/>

### [**Lightning Pill**](#ltn-92)

Create Lightning Pill Code Unit (lightning:pill) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:pill/documentation)

- **Activation**: **`ltn.pill`**

#### **Snippet**

	<lightning:pill label="${1:label}" onremove="{!c.${2:jsAction}}" onclick="{!c.${3:jsAction}}"/>

### [**Lightning Pill URL**](#ltn-93)

Create Lightning Pill URL Code Unit (lightning:pill) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:pill/documentation)

- **Activation**: **`ltn.pillUrl`**

#### **Snippet**

	<lightning:pill label="${1:label}" href="${2:url}"/>

### [**Lightning Pill Avatar**](#ltn-94)

Create Lightning Pill with Avatar Code Unit (lightning:pill) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:pill/documentation)

- **Activation**: **`ltn.pillAvatar`**

#### **Snippet**

	<lightning:pill label="${1:label}" onremove="{!c.${2:jsAction}}" onclick="{!c.${3:jsAction}}">
		<aura:set attribute="media">
			<lightning:avatar src="${4:avatarSource}" fallbackIconName="${5:icon}" variant="${6:circle}"  alternativeText="${7:altText}"/>
		</aura:set>
	</lightning:pill>

### [**Lightning Pill Avatar URL**](#ltn-95)

Create Lightning Pill URL with Avatar Code Unit (lightning:pill) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:pill/documentation)

- **Activation**: **`ltn.pillAvatarUrl`**

#### **Snippet**

	<lightning:pill label="${1:label}" href="${2:url}">
		<aura:set attribute="media">
			<lightning:avatar src="${3:avatarSource}" fallbackIconName="${4:icon}" variant="${5:circle}"  alternativeText="${6:altText}"/>
		</aura:set>
	</lightning:pill>

### [**Lightning Pill Icon**](#ltn-96)

Create Lightning Pill with Icon Code Unit (lightning:pill) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:pill/documentation)

- **Activation**: **`ltn.pillIcon`**

#### **Snippet**

	<lightning:pill label="${1:label}" onremove="{!c.${2:jsAction}}" onclick="{!c.${3:jsAction}}">
		<aura:set attribute="media">
			<lightning:icon iconName="${4:icon}" alternativeText="${5:altText}"/>
		</aura:set>
	</lightning:pill>

### [**Lightning Pill Icon URL**](#ltn-97)

Create Lightning Pill URL with Icon Code Unit (lightning:pill) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:pill/documentation)

- **Activation**: **`ltn.pillIconUrl`**

#### **Snippet**

	<lightning:pill label="${1:label}" href="${2:url}">
		<aura:set attribute="media">
			<lightning:icon iconName="${3:icon}" alternativeText="${4:altText}"/>
		</aura:set>
	</lightning:pill>

### [**Lightning Pill Container**](#ltn-98)

Create Lightning Pill Container Code Unit (lightning:pillContainer) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:pillContainer/documentation)

- **Activation**: **`ltn.pillContainer`**

#### **Snippet**

	<lightning:pillContainer items="{!${1:items}}"/>

### [**Lightning Progress Bar**](#ltn-99)

Create Lightning Progress Bar Code Unit (lightning:progressBar) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:progressBar/documentation)

- **Activation**: **`ltn.progressBar`**

#### **Snippet**

	<lightning:progressBar value="{!${1:value}}" size="{!${2:medium}}"/>

### [**Lightning Progress Bar Ciruclar**](#ltn-100)

Create Lightning Progress Bar Circular Code Unit (lightning:progressBar) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:progressBar/documentation)

- **Activation**: **`ltn.progressBarCircular`**

#### **Snippet**

	<lightning:progressBar value="{!${1:value}}" size="{!${2:medium}}" variant="circular"/>

### [**Lightning Progress Indicator**](#ltn-101)

Create Lightning Progress Indicator Code Unit (lightning:progressIndicator) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:progressIndicator/documentation)

- **Activation**: **`ltn.progressIndicator`**

#### **Snippet**

	<lightning:progressIndicator currentStep="{!${1:currentStep}}" type="base" variant="base">
		${0:<!-- Put yout Progress Steps here (lightning:progressStep) -->}
	</lightning:progressIndicator>

### [**Lightning Progress Indicator Path**](#ltn-102)

Create Lightning Progress Indicator like Path Code Unit (lightning:progressIndicator) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:progressIndicator/documentation)

- **Activation**: **`ltn.progressIndicatorPath`**

#### **Snippet**

	<lightning:progressIndicator currentStep="{!${1:currentStep}}" type="path" variant="base">
		${0:<!-- Put yout Progress Steps here (lightning:progressStep) -->}
	</lightning:progressIndicator>

### [**Lightning Quick Action API**](#ltn-103)

Create Lightning Quick Action API Code Unit (lightning:quickActionAPI) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:quickActionAPI/documentation)

- **Activation**: **`ltn.quickActionApi`**

#### **Snippet**

	<lightning:quickActionAPI aura:id="${1:auraId}"/>

### [**Lightning Quip Card**](#ltn-104)

Create Lightning Quip Card Code Unit (lightning:quipCard) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:quipCard/documentation)

- **Activation**: **`ltn.quipCard`**

#### **Snippet**

	<lightning:quipCard parentRecordId="{!${1:parentRecordId}}"/>

### [**Lightning Radio Group**](#ltn-105)

Create Lightning Radio Group Code Unit (lightning:radioGroup) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:radioGroup/documentation)

- **Activation**: **`ltn.radioGroup`**

#### **Snippet**

	<lightning:radioGroup name="${1:name}" label="${2:label}" options="{!${3:options}}" value="{!${4:value}}" type="radio"/>

### [**Lightning Radio Group Button**](#ltn-106)

Create Lightning Radio Group like Button Code Unit (lightning:radioGroup) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:radioGroup/documentation)

- **Activation**: **`ltn.radioGroupBtn`**

#### **Snippet**

	<lightning:radioGroup name="${1:name}" label="${2:label}" options="{!${3:options}}" value="{!${4:value}}" type="button"/>

### [**Lightning Record Edit Form for Create**](#ltn-107)

Create Lightning Record Edit Form for Create a new record Code Unit (lightning:recordEditForm) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:recordEditForm/documentation)

- **Activation**: **`ltn.recordEditFormForCreate`**

#### **Snippet**

	<lightning:recordEditForm objectApiName="${1:objectApiName}" onload="{!c.${2:jsAction}}" onsubmit="{!c.${3:jsAction}}" onsuccess="{!c.${4:jsAction}}"/>
		${0:<!-- Put the input fields here (lightning:inputField) -->}
	</lightning:recordEditForm>

### [**Lightning Record Edit Form for Edit**](#ltn-108)

Create Lightning Record Edit Form for Edit a record Code Unit (lightning:recordEditForm) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:recordEditForm/documentation)

- **Activation**: **`ltn.recordEditForm`**

#### **Snippet**

	<lightning:recordEditForm recordId="{!${1:recordId}}" objectApiName="${2:objectApiName}" onload="{!c.${3:jsAction}}" onsubmit="{!c.${4:jsAction}}" onsuccess="{!c.${5:jsAction}}"/>
		${0:<!-- Put the input fields here (lightning:inputField) -->}
	</lightning:recordEditForm>

### [**Lightning Record Form**](#ltn-109)

Create Lightning Record Form Code Unit (lightning:recordForm) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:recordForm/documentation)

- **Activation**: **`ltn.recordForm`**

#### **Snippet**

	<lightning:recordForm recordId="{!${1:recordId}}" objectApiName="{!${2:objectApiName}}" layoutType="${3:layoutType}" columns="${4:columns}" mode="${5:mode}"/>

### [**Lightning Record View Form**](#ltn-110)

Create Lightning Record Form Code Unit (lightning:recordViewForm) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:recordViewForm/documentation)

- **Activation**: **`ltn.recordViewForm`**

#### **Snippet**

	<lightning:recordViewForm recordId="{!${1:recordId}}" objectApiName="{!${2:objectApiName}}">
		${0:<!-- Put the output fields here (lightning:outputField) -->}
	</lightning:recordViewForm>

### [**Lightning Relative Date Time**](#ltn-111)

Create Lightning Relative Date Time Code Unit (lightning:relativeDateTime) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:relativeDateTime/documentation)

- **Activation**: **`ltn.relativeDateTime`**

#### **Snippet**

	<lightning:relativeDateTime value="{!${1:value}}"/>

### [**Lightning Select**](#ltn-112)

Create Lightning Select Code Unit (lightning:select) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:select/documentation)

- **Activation**: **`ltn.select`**

#### **Snippet**

	<lightning:recordViewForm aura:id="${1:auraId}" name="${2:name}" label="${3:label}" value="${4:selectedValue}">
		<aura:iteration items="{!${5:options}}" var="option">
			<option text="{!${6:option.label}}" value="{!${7:option.id}}" selected="{!${8:option.selected}}"/>
		</aura:iteration>
	</lightning:recordViewForm>

### [**Lightning Slider**](#ltn-113)

Create Lightning Slider Code Unit (lightning:slider) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:slider/documentation)

- **Activation**: **`ltn.slider`**

#### **Snippet**

	<lightning:slider label="${1:label}" value="{!${2:value}}" size="${3:medium}"/>

### [**Lightning Spinner**](#ltn-114)

Create Lightning Spinner Code Unit (lightning:spinner) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:spinner/documentation)

- **Activation**: **`ltn.spinner`**

#### **Snippet**

	<lightning:spinner alternativeText="${1:altText}" size="${2:medium}"/>

### [**Lightning Tab**](#ltn-115)

Create Lightning Tab Code Unit (lightning:tab) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:tab/documentation)

- **Activation**: **`ltn.tab`**

#### **Snippet**

	<lightning:tab label="${1:label}" id="${2:tabId}">
		${0:<!-- Put your tab content here -->}
	</lightning:tab>

### [**Lightning Tab Set**](#ltn-116)

Create Lightning Tab Set Code Unit (lightning:tabset) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:tabset/documentation)

- **Activation**: **`ltn.tabset`**

#### **Snippet**

	<lightning:tabset selectedTabId="${1:tabId}">
		${0:<!-- Put your tabs here -->}
	</lightning:tabset>

### [**Lightning Text Area**](#ltn-117)

Create Lightning Text Area Code Unit (lightning:textArea) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:textArea/documentation)

- **Activation**: **`ltn.textArea`**

#### **Snippet**

	<lightning:textArea name="${1:name}" label="${2:label}" value="{!${3:value}}" placeholder="${4:placeholder}"/>

### [**Lightning Tile**](#ltn-118)

Create Lightning Tile Code Unit (lightning:tile) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:tile/documentation)

- **Activation**: **`ltn.tile`**

#### **Snippet**

	<lightning:tile label="${1:label}" href="${2:url}">
		${0:<!-- Put your content here -->}
	</lightning:tile>

### [**Lightning Tile Icon**](#ltn-119)

Create Lightning Tile with Icon Code Unit (lightning:tile) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:tile/documentation)

- **Activation**: **`ltn.tileIcon`**

#### **Snippet**

	<lightning:tile label="${1:label}" href="${2:url}">
		<aura:set attribute="media">
			<lightning:icon iconName="${2:iconName}"/>
		</aura:set>
		${0:<!-- Put your content here -->}
	</lightning:tile>

### [**Lightning Tile Avatar**](#ltn-120)

Create Lightning Tile with Avatar Code Unit (lightning:tile) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:tile/documentation)

- **Activation**: **`ltn.tileAvatar`**

#### **Snippet**

	<lightning:tile label="${1:label}" href="${2:url}">
		<aura:set attribute="media">
			<lightning:avatar src="${3:avatarSource}" fallbackIconName="${4:iconName}" alternativeText="${5:altText}"/>
		</aura:set>
		${0:<!-- Put your content here -->}
	</lightning:tile>

### [**Lightning Tree**](#ltn-121)

Create Lightning Tree Code Unit (lightning:tree) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:tree/documentation)

- **Activation**: **`ltn.tree`**

#### **Snippet**

	<lightning:tree header="${1:header}" items={!${2:items}}/>

### [**Lightning Tree Grid**](#ltn-122)

Create Lightning Tree Grid Code Unit (lightning:treeGrid) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:treeGrid/documentation)

- **Activation**: **`ltn.treeGrid`**

#### **Snippet**

	<lightning:treeGrid columns="{!${1:columns}}" data="{!${2:data}}" expandedRows="{!${3:expandedRows}}" keyField="${4:keyField}"/>

### [**Lightning Unsaved Changes**](#ltn-123)

Create Lightning Unsaved Changes Code Unit (lightning:unsavedChanges) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:unsavedChanges/documentation)

- **Activation**: **`ltn.unsavedChanges`**

#### **Snippet**

	<lightning:unsavedChanges aura:id="${1:auraId}" onsave="{!c.${2:jsAction}}" ondiscard="{!c.${3:jsAction}}"/>

### [**Lightning Utility Bar API**](#ltn-124)

Create Lightning Utility Bar API Code Unit (lightning:utilityBarAPI) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:utilityBarAPI/documentation)

- **Activation**: **`ltn.utilityBarApi`**

#### **Snippet**

	<lightning:utilityBarAPI aura:id="${1:auraId}"/>

### [**Lightning Vertical Navigation**](#ltn-125)

Create Lightning Vertical Navigation Code Unit (lightning:verticalNavigation) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:verticalNavigation/documentation)

- **Activation**: **`ltn.verticalNavigation`**

#### **Snippet**

	<lightning:verticalNavigation selectedItem="{!${1:selectedItem}}"/>
		${0:<!-- Put your Navigation Sections and Items here -->}
	</lightning:verticalNavigation>

### [**Lightning Vertical Navigation Item**](#ltn-126)

Create Lightning Vertical Navigation Item Code Unit (lightning:verticalNavigationItem) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:verticalNavigationItem/documentation)

- **Activation**: **`ltn.verticalNavigationItem`**

#### **Snippet**

	<lightning:verticalNavigationItem label="${1:label}" name="${2:name}"/>

### [**Lightning Vertical Navigation Item Badge**](#ltn-127)

Create Lightning Vertical Navigation Item Badge Code Unit (lightning:verticalNavigationItemBadge) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:verticalNavigationItemBadge/documentation)

- **Activation**: **`ltn.verticalNavigationItemBadge`**

#### **Snippet**

	<lightning:verticalNavigationItemBadge label="${1:label}" name="${2:name}" badgeCount="{!${3:badgeCount}}"/>

### [**Lightning Vertical Navigation Item Icon**](#ltn-128)

Create Lightning Vertical Navigation Item Icon Code Unit (lightning:verticalNavigationItemIcon) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:verticalNavigationItemIcon/documentation)

- **Activation**: **`ltn.verticalNavigationItemIcon`**

#### **Snippet**

	<lightning:verticalNavigationItemIcon label="${1:label}" name="${2:name}" iconName="${3:iconName}"/>

### [**Lightning Vertical Navigation Overflow**](#ltn-129)

Create Lightning Vertical Navigation Overflow Code Unit (lightning:verticalNavigationOverflow) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:verticalNavigationOverflow/documentation)

- **Activation**: **`ltn.verticalNavigationOverflow`**

#### **Snippet**

	<lightning:verticalNavigationOverflow>
		${0:<!-- Put your Navigation Sections and Items here -->}
	</lightning:verticalNavigationOverflow>

### [**Lightning Vertical Navigation Section**](#ltn-130)

Create Lightning Vertical Navigation Section Code Unit (lightning:verticalNavigationSection) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:verticalNavigationSection/documentation)

- **Activation**: **`ltn.verticalNavigationSection`**

#### **Snippet**

	<lightning:verticalNavigationSection label="${1:label}">
		${0:<!-- Put your Navigation Items here -->}
	</lightning:verticalNavigationSection>

### [**Lightning Vertical Workspace API**](#ltn-131)

Create Lightning Workspace API Code Unit (lightning:workspaceAPI) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning:workspaceAPI/documentation)

- **Activation**: **`ltn.workspaceAPI`**

#### **Snippet**

	<lightning:workspaceAPI aura:id="${1:auraId}">



## [**Lightning Community**](#ltnCommunity-snippets)

### [**Lightning Community Back Button**](#ltnCommunity-0)

Create Community Back Button Code Unit (lightningcommunity:backButton) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightningcommunity:backButton/documentation)

- **Activation**: **`ltnCommunity.backButton`**

#### **Snippet**

	<lightningcommunity:backButton iconName="${1:iconName}" class="${1:cssClass}" onnavigationcomplete="{!c.${3:jsAction}}"/>



## [**Lightning Snapin**](#ltnSnapin-snippets)

### [**Lightning Snapin Minimized API**](#ltnSnapin-0)

Create Lightning Snapin Minimized API Code Unit (lightningsnapin:minimizedAPI) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightningsnapin:minimizedAPI/documentation)

- **Activation**: **`ltnSnapin.minimizedAPI`**

#### **Snippet**

	<lightningsnapin:minimizedAPI aura:id="${1:auraId}"/>

### [**Lightning Snapin Prechat API**](#ltnSnapin-1)

Create Lightning Snapin Prechat API Code Unit (lightningsnapin:prechatAPI) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightningsnapin:prechatAPI/documentation)

- **Activation**: **`ltnSnapin.prechatAPI`**

#### **Snippet**

	<lightningsnapin:prechatAPI aura:id="${1:auraId}"/>

### [**Lightning Snapin Settings API**](#ltnSnapin-2)

Create Lightning Snapin Settings API Code Unit (lightningsnapin:settingsAPI) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightningsnapin:settingsAPI/documentation)

- **Activation**: **`ltnSnapin.settingsAPI`**

#### **Snippet**

	<lightningsnapin:settingsAPI aura:id="${1:auraId}"/>



## [**UI**](#ui-snippets)

### [**UI Action Menu Item**](#ui-0)

Create UI Action Menu Item Code Unit (ui:actionMenuItem) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:actionMenuItem/documentation)

- **Activation**: **`ui.actionMenuItem`**

#### **Snippet**

	<ui:actionMenuItem aura:id="${1:auraId}" label="${2:label}" click="{!c.${3:jsAction}}"/>

### [**UI Button**](#ui-1)

Create UI Button Code Unit (ui:button) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:button/documentation)

- **Activation**: **`ui.button`**

#### **Snippet**

	<ui:button aura:id="${1:auraId}" buttonTitle="${2:buttonTitle}" label="${3:label}" class="button" press="{!c.${4:jsAction}}"/>

### [**UI Checkbox Menu Item**](#ui-2)

Create UI Checkbox Menu Item Code Unit (ui:checkboxMenuItem) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:checkboxMenuItem/documentation)

- **Activation**: **`ui.checkboxMenuItem`**

#### **Snippet**

	<ui:checkboxMenuItem aura:id="${1:auraId}" label="${2:label}"/>

### [**UI Input Checkbox**](#ui-3)

Create UI Input Checkbox Code Unit (ui:inputCheckbox) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputCheckbox/documentation)

- **Activation**: **`ui.inputCheckbox`**

#### **Snippet**

	<ui:inputCheckbox aura:id="${1:auraId}" label="${2:label}" change="{!c.${3:jsAction}}"/>

### [**UI Input Currency**](#ui-4)

Create UI Input Currency Code Unit (ui:inputCurrency) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputCurrency/documentation)

- **Activation**: **`ui.inputCurrency`**

#### **Snippet**

	<ui:inputCurrency aura:id="${1:auraId}" label="${2:label}" value="{!${3:value}}" change="{!c.${4:jsAction}}" updateOn="${5:keyup}"/>

### [**UI Input Date**](#ui-5)

Create UI Input Date Code Unit (ui:inputDate) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputDate/documentation)

- **Activation**: **`ui.inputDate`**

#### **Snippet**

	<ui:inputDate aura:id="${1:auraId}" label="${2:label}" value="{!${3:value}}" displayDatePicker="${4:true}"/>

### [**UI Input Date Time**](#ui-6)

Create UI Input Date Time Code Unit (ui:inputDateTime) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputDateTime/documentation)

- **Activation**: **`ui.inputDateTime`**

#### **Snippet**

	<ui:inputDateTime aura:id="${1:auraId}" label="${2:label}" value="{!${3:value}}" displayDatePicker="${4:true}"/>

### [**UI Input Email**](#ui-7)

Create UI Input Email Code Unit (ui:inputEmail) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputEmail/documentation)

- **Activation**: **`ui.inputEmail`**

#### **Snippet**

	<ui:inputEmail aura:id="${1:auraId}" label="${2:label}" value="{!${3:value}}"/>

### [**UI Input Number**](#ui-8)

Create UI Input Number Code Unit (ui:inputNumber) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputNumber/documentation)

- **Activation**: **`ui.inputNumber`**

#### **Snippet**

	<ui:inputNumber aura:id="${1:auraId}" label="${2:label}" value="{!${3:value}}" updateOn="${4:keyup}"/>

### [**UI Input Phone**](#ui-9)

Create UI Input Phone Code Unit (ui:inputPhone) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputPhone/documentation)

- **Activation**: **`ui.inputPhone`**

#### **Snippet**

	<ui:inputPhone aura:id="${1:auraId}" label="${2:label}" value="{!${3:value}}"/>

### [**UI Input Radio**](#ui-10)

Create UI Input Radio Code Unit (ui:inputRadio) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputRadio/documentation)

- **Activation**: **`ui.inputRadio`**

#### **Snippet**

	<ui:inputRadio aura:id="${1:auraId}" name="${2:name}" label="${3:label}" change="{!c.${4:jsAction}}" value="${5:false}"/>

### [**UI Input Secret**](#ui-11)

Create UI Input Secret Code Unit (ui:inputSecret) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputSecret/documentation)

- **Activation**: **`ui.inputSecret`**

#### **Snippet**

	<ui:inputSecret aura:id="${1:auraId}" label="${2:label}" value="{!${3:value}}"/>

### [**UI Input Select**](#ui-12)

Create UI Input Select Single Selection Code Unit (ui:inputSelect) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputSelect/documentation)

- **Activation**: **`ui.inputSelect`**

#### **Snippet**

	<ui:inputSelect class="single" aura:id="${1:auraId}" label="${2:label}" change="{!c.${3:jsAction}}">
		<aura:iteration items="{!${4:items}}" var="${5:item}">
			<ui:inputSelectOption text="${6:text}"/>
		</aura:iteration>
	</ui:inputSelect>

### [**UI Input Select Multiple**](#ui-13)

Create UI Input Select Multiple Selection Code Unit (ui:inputSelect) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputSelect/documentation)

- **Activation**: **`ui.inputSelectMultiple`**

#### **Snippet**

	<ui:inputSelect multiple="true" class="multiple"  aura:id="${1:auraId}" label="${2:label}" change="{!c.${3:jsAction}}">
		<aura:iteration items="{!${4:items}}" var="${5:item}">
			<ui:inputSelectOption text="${6:text}"/>
		</aura:iteration>
	</ui:inputSelect>

### [**UI Input Select Dynamic**](#ui-14)

Create UI Input Select Dynamic Code Unit (ui:inputSelect)

- **Activation**: **`ui.inputSelectDynamic`**

#### **Snippet**

	<ui:inputSelect class="dynamic" aura:id="${1:auraId}" change="{!c.${2:jsAction}}"/>

### [**UI Input Select Option**](#ui-15)

Create UI Input Select Option Code Unit (ui:inputSelectOption) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputSelectOption/documentation)

- **Activation**: **`ui.inputSelectOption`**

#### **Snippet**

	<ui:inputSelectOption text="${1:text}"/>

### [**UI Input Text**](#ui-16)

Create UI Input Text Code Unit (ui:inputText) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputText/documentation)

- **Activation**: **`ui.inputText`**

#### **Snippet**

	<ui:inputText aura:id="${1:auraId}" label="${2:label}" value="{!${3:value}}" updateOn="${4:keyup}"/>

### [**UI Input Text Area**](#ui-17)

Create UI Input Text Area Code Unit (ui:inputTextArea) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputTextArea/documentation)

- **Activation**: **`ui.inputTextArea`**

#### **Snippet**

	<ui:inputTextArea aura:id="${1:auraId}" label="${2:label}" value="{!${3:value}}" rows="${4:nRows}"/>

### [**UI Input URL**](#ui-18)

Create UI Input URL Code Unit (ui:inputURL) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:inputURL/documentation)

- **Activation**: **`ui.inputURL`**

#### **Snippet**

	<ui:inputURL aura:id="${1:auraId}" label="${2:label}" value="{!${3:value}}"/>

### [**UI Menu**](#ui-19)

Create UI Menu Code Unit (ui:menu) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:menu/documentation)

- **Activation**: **`ui.menu`**

#### **Snippet**

	<ui:menu>
		${0: <!-- Put your menu items here -->}
	</ui:menu>

### [**UI Menu Item Separator**](#ui-20)

Create UI Menu Item Separator Code Unit (ui:menuItemSeparator) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:menuItemSeparator/documentation)

- **Activation**: **`ui.menuItemSeparator`**

#### **Snippet**

	<ui:menuItemSeparator/>

### [**UI Menu List**](#ui-21)

Create UI Menu List Code Unit (ui:menuList) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:menuList/documentation)

- **Activation**: **`ui.menuList`**

#### **Snippet**

	<ui:menuList aura:id="${1:auraId}" class="actionMenu" >
		${0: <!-- Put your menu items here -->}
	</ui:menuList>

### [**UI Menu Trigger Link**](#ui-22)

Create UI Menu List Code Unit (ui:menuTriggerLink) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:menuTriggerLink/documentation)

- **Activation**: **`ui.menuTriggerLink`**

#### **Snippet**

	<ui:menuTriggerLink aura:id="${1:auraId}" label="${2:label}"/>

### [**UI Message Confirmation**](#ui-23)

Create UI Confirmation Message Code Unit (ui:message) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:message/documentation)

- **Activation**: **`ui.messageConfirm`**

#### **Snippet**

	<ui:message title="${1:title}" severity="confirm" closable="${2:true}">
		${0:<!-- Put your message here -->}
	</ui:message>

### [**UI Message Information**](#ui-24)

Create UI Information Message Code Unit (ui:message) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:message/documentation)

- **Activation**: **`ui.messageInfo`**

#### **Snippet**

	<ui:message title="${1:title}" severity="info" closable="${2:true}">
		${0:<!-- Put your message here -->}
	</ui:message>

### [**UI Message Warning**](#ui-25)

Create UI Warning Message Code Unit (ui:message) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:message/documentation)

- **Activation**: **`ui.messageWarning`**

#### **Snippet**

	<ui:message title="${1:title}" severity="warning" closable="${2:true}">
		${0:<!-- Put your message here -->}
	</ui:message>

### [**UI Message Error**](#ui-26)

Create UI Error Message Code Unit (ui:message) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:message/documentation)

- **Activation**: **`ui.messageError`**

#### **Snippet**

	<ui:message title="${1:title}" severity="error" closable="${2:true}">
		${0:<!-- Put your message here -->}
	</ui:message>

### [**UI Output Checkbox**](#ui-27)

Create UI Output Checkbox Code Unit (ui:outputCheckbox) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:outputCheckbox/documentation)

- **Activation**: **`ui.outputCheckbox`**

#### **Snippet**

	<ui:outputCheckbox aura:id="${1:auraId}" value="{!${2:value}}"/>

### [**UI Output Currency**](#ui-28)

Create UI Output Currency Code Unit (ui:outputCurrency) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:outputCurrency/documentation)

- **Activation**: **`ui.outputCurrency`**

#### **Snippet**

	<ui:outputCurrency aura:id="${1:auraId}" value="{!${2:value}}"/>

### [**UI Output Date**](#ui-29)

Create UI Output Date Code Unit (ui:outputDate) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:outputDate/documentation)

- **Activation**: **`ui.outputDate`**

#### **Snippet**

	<ui:outputDate aura:id="${1:auraId}" value="{!${2:value}}"/>

### [**UI Output Date Time**](#ui-30)

Create UI Output Date Time Code Unit (ui:outputDateTime) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:outputDateTime/documentation)

- **Activation**: **`ui.outputDateTime`**

#### **Snippet**

	<ui:outputDateTime aura:id="${1:auraId}" value="{!${2:value}}"/>

### [**UI Output Email**](#ui-31)

Create UI Output Email Code Unit (ui:outputEmail) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:outputEmail/documentation)

- **Activation**: **`ui.outputEmail`**

#### **Snippet**

	<ui:outputEmail aura:id="${1:auraId}" value="{!${2:value}}"/>

### [**UI Output Number**](#ui-32)

Create UI Output Number Code Unit (ui:outputNumber) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:outputNumber/documentation)

- **Activation**: **`ui.outputNumber`**

#### **Snippet**

	<ui:outputNumber aura:id="${1:auraId}" value="{!${2:value}}"/>

### [**UI Output Phone**](#ui-33)

Create UI Output Phone Code Unit (ui:outputPhone) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:outputPhone/documentation)

- **Activation**: **`ui.outputPhone`**

#### **Snippet**

	<ui:outputPhone aura:id="${1:auraId}" value="{!${2:value}}"/>

### [**UI Output Rich Text**](#ui-34)

Create UI Output Rich Text Code Unit (ui:outputRichText) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:outputRichText/documentation)

- **Activation**: **`ui.outputRichText`**

#### **Snippet**

	<ui:outputRichText aura:id="${1:auraId}" value="{!${2:value}}"/>

### [**UI Output Text**](#ui-35)

Create UI Output Text Code Unit (ui:outputText) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:outputText/documentation)

- **Activation**: **`ui.outputText`**

#### **Snippet**

	<ui:outputText aura:id="${1:auraId}" value="{!${2:value}}"/>

### [**UI Output Text Area**](#ui-36)

Create UI Output Text Area Code Unit (ui:outputTextArea) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:outputTextArea/documentation)

- **Activation**: **`ui.outputTextArea`**

#### **Snippet**

	<ui:outputTextArea aura:id="${1:auraId}" value="{!${2:value}}"/>

### [**UI Output URL**](#ui-37)

Create UI Output URL Code Unit (ui:outputURL) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:outputURL/documentation)

- **Activation**: **`ui.outputURL`**

#### **Snippet**

	<ui:outputURL aura:id="${1:auraId}" value="{!${2:value}}"/>

### [**UI Radio Menu Item**](#ui-38)

Create UI Radio Menu Item Code Unit (ui:radioMenuItem) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:radioMenuItem/documentation)

- **Activation**: **`ui.radioMenuItem`**

#### **Snippet**

	<ui:radioMenuItem label="${1:label}"/>

### [**UI Scroller Wrapper**](#ui-39)

Create UI Scroller Wrapper Code Unit (ui:scrollerWrapper) 

[Documentation](https://developer.salesforce.com/docs/component-library/bundle/ui:scrollerWrapper/documentation)

- **Activation**: **`ui.scrollerWrapper`**

#### **Snippet**

	<ui:scrollerWrapper>
		${0:<-- Put your content here -->}
	</ui:scrollerWrapper>



## [**JavaScript**](#js-snippets)

### [**Aura Controller Function**](#js-0)

Create a standard controller function Code Unit

- **Activation**: **`js.controllerFunction`**

#### **Snippet**

	${1:funcName} : function(${2:component}, ${3:event}, ${4:helper}){
		$0
	},

### [**Aura Function**](#js-1)

Create a standard Aura function Code Unit

- **Activation**: **`js.function`**

#### **Snippet**

	${1:funcName} : function(${2:params}){
		$0
	},

### [**JSON Pretty**](#js-2)

Add code for print a JSON Object pretty in console

- **Activation**: **`js.JSONPretty`**

#### **Snippet**

	JSON.stringify(${1:json}, null, ${2:indenLevel})

### [**Print JSON Pretty**](#js-3)

Add code for print a JSON Object pretty in console

- **Activation**: **`js.JSONPrettyConsole`**

- **Alternative Activation**: **`js.PrintJSONPretty`**

#### **Snippet**

	console.log(JSON.stringify(${1:json}, null, ${2:indenLevel}));



## [**SLDS**](#slds-snippets)

### [**SLDS Modal Dialog**](#slds-0)

Create a base Modal Dialog Code Unit with Salesforce Lightning Design System (SLDS) 

[Documentation](https://www.lightningdesignsystem.com/components/modals/#Base)

- **Activation**: **`slds.modal`**

#### **Snippet**

	<div style="height:640px">
		<section role="dialog" tabindex="-1" aria-labelledby="modal-heading-01" aria-modal="true" aria-describedby="modal-content-id-1" class="slds-modal slds-fade-in-open">
			<div class="slds-modal__container">
				<header class="slds-modal__header">
					<button class="slds-button slds-button_icon slds-modal__close slds-button_icon-inverse" title="${1:Close}">
						<svg class="slds-button__icon slds-button__icon_large" aria-hidden="true">
							<use xlink:href="/assets/icons/utility-sprite/svg/symbols.svg#close"></use>
						</svg>
						<span class="slds-assistive-text">"${2:Close}"</span>
					</button>
					<h2 id="modal-heading-01" class="slds-text-heading_medium slds-hyphenate">"${3:Header Text}"</h2>
				</header>
				<div class="slds-modal__content slds-p-around_medium" id="modal-content-id-1">
					${0:<!-- Put yout modal content here -->}
				</div>
				<footer class="slds-modal__footer">
					<button class="slds-button slds-button_neutral">${4:Cancel}</button>
					<button class="slds-button slds-button_brand">${5:Save}</button>
				</footer>
			</div>
		</section>
		<div class="slds-backdrop slds-backdrop_open"></div>
	</div>

### [**SLDS Modal Dialog Lightning**](#slds-1)

Create a base Modal Dialog Code Unit with Salesforce Lightning Design System (SLDS) and Lightning elements (Buttons, icon...) 

[Documentation](https://www.lightningdesignsystem.com/components/modals/#Base)

- **Activation**: **`slds.modalLtn`**

#### **Snippet**

	<div style="height:640px">
		<section role="dialog" tabindex="-1" aria-labelledby="modal-heading-01" aria-modal="true" aria-describedby="modal-content-id-1" class="slds-modal slds-fade-in-open">
			<div class="slds-modal__container">
				<header class="slds-modal__header">
					<button class="slds-button slds-button_icon slds-modal__close slds-button_icon-inverse" title="${1:Close}">
						<lightning:icon iconName="utility:close" size="large"/>
						<span class="slds-assistive-text">"${2:Close}"</span>
					</button>
					<h2 id="modal-heading-01" class="slds-text-heading_medium slds-hyphenate">"${3:Header Text}"</h2>
				</header>
				<div class="slds-modal__content slds-p-around_medium" id="modal-content-id-1">
					${0:<!-- Put yout modal content here -->}
				</div>
				<footer class="slds-modal__footer">
					<lightning:button label="${4:Cancel}" title="${4:Cancel}" onclick="{!c.${5:jsAction}}" />
					<lightning:button variant="brand" label="${6:Save}" title="${6:Save}" onclick="{!c.${7:jsAction}}" />
				</footer>
			</div>
		</section>
		<div class="slds-backdrop slds-backdrop_open"></div>
	</div>

### [**SLDS Modal Dialog Tagline**](#slds-2)

Create a base Modal Dialog with Tagline Code Unit with Salesforce Lightning Design System (SLDS) 

[Documentation](https://www.lightningdesignsystem.com/components/modals/#Taglines)

- **Activation**: **`slds.modalTagline`**

#### **Snippet**

	<div style="height:640px">
		<section role="dialog" tabindex="-1" aria-labelledby="modal-heading-01" aria-modal="true" aria-describedby="modal-content-id-1" class="slds-modal slds-fade-in-open">
			<div class="slds-modal__container">
				<header class="slds-modal__header">
					<button class="slds-button slds-button_icon slds-modal__close slds-button_icon-inverse" title="${1:Close}">
						<svg class="slds-button__icon slds-button__icon_large" aria-hidden="true">
							<use xlink:href="/assets/icons/utility-sprite/svg/symbols.svg#close"></use>
						</svg>
						<span class="slds-assistive-text">"${2:Close}"</span>
					</button>
					<h2 id="modal-heading-01" class="slds-text-heading_medium slds-hyphenate">"${3:Header Text}"</h2>
					<p>${4:Tagline Text}</p>
				</header>
				<div class="slds-modal__content slds-p-around_medium" id="modal-content-id-1">
					${0:<!-- Put yout modal content here -->}
				</div>
				<footer class="slds-modal__footer">
					<button class="slds-button slds-button_neutral">${5:Cancel}</button>
					<button class="slds-button slds-button_brand">${6:Save}</button>
				</footer>
			</div>
		</section>
		<div class="slds-backdrop slds-backdrop_open"></div>
	</div>

### [**SLDS Modal Dialog Tagline Lightning**](#slds-3)

Create a base Modal Dialog with Tagline Code Unit with Salesforce Lightning Design System (SLDS) and Lightning elements (Buttons, icon...) 

[Documentation](https://www.lightningdesignsystem.com/components/modals/#Taglines)

- **Activation**: **`slds.modalTaglineLtn`**

#### **Snippet**

	<div style="height:640px">
		<section role="dialog" tabindex="-1" aria-labelledby="modal-heading-01" aria-modal="true" aria-describedby="modal-content-id-1" class="slds-modal slds-fade-in-open">
			<div class="slds-modal__container">
				<header class="slds-modal__header">
					<button class="slds-button slds-button_icon slds-modal__close slds-button_icon-inverse" title="${1:Close}">
						<lightning:icon iconName="utility:close" size="large"/>
						<span class="slds-assistive-text">"${2:Close}"</span>
					</button>
					<h2 id="modal-heading-01" class="slds-text-heading_medium slds-hyphenate">"${3:Header Text}"</h2>
					<p>${4:Tagline Text}</p>
				</header>
				<div class="slds-modal__content slds-p-around_medium" id="modal-content-id-1">
					${0:<!-- Put yout modal content here -->}
				</div>
				<footer class="slds-modal__footer">
					<lightning:button label="${5:Cancel}" title="${5:Cancel}" onclick="{!c.${6:jsAction}}" />
					<lightning:button variant="brand" label="${7:Save}" title="${7:Save}" onclick="{!c.${8:jsAction}}" />
				</footer>
			</div>
		</section>
		<div class="slds-backdrop slds-backdrop_open"></div>
	</div>

### [**SLDS Modal Dialog Headless**](#slds-4)

Create a base Modal Dialog Headless Code Unit with Salesforce Lightning Design System (SLDS) 

[Documentation](https://www.lightningdesignsystem.com/components/modals/#Headless)

- **Activation**: **`slds.modalHeadless`**

#### **Snippet**

	<div style="height:640px">
		<section role="dialog" tabindex="-1" aria-labelledby="modal-heading-01" aria-modal="true" aria-describedby="modal-content-id-1" class="slds-modal slds-fade-in-open">
			<div class="slds-modal__container">
				<header class="slds-modal__header">
					<button class="slds-button slds-button_icon slds-modal__close slds-button_icon-inverse" title="${1:Close}">
						<svg class="slds-button__icon slds-button__icon_large" aria-hidden="true">
							<use xlink:href="/assets/icons/utility-sprite/svg/symbols.svg#close"></use>
						</svg>
						<span class="slds-assistive-text">"${2:Close}"</span>
					</button>
				</header>
				<div class="slds-modal__content slds-p-around_medium" id="modal-content-id-1">
					${0:<!-- Put yout modal content here -->}
				</div>
				<footer class="slds-modal__footer">
					<button class="slds-button slds-button_neutral">${3:Cancel}</button>
					<button class="slds-button slds-button_brand">${4:Save}</button>
				</footer>
			</div>
		</section>
		<div class="slds-backdrop slds-backdrop_open"></div>
	</div>

### [**SLDS Modal Dialog Headless Lightning**](#slds-5)

Create a base Modal Dialog Headless Code Unit with Salesforce Lightning Design System (SLDS) and Lightning elements (Buttons, icon...) 

[Documentation](https://www.lightningdesignsystem.com/components/modals/#Headless)

- **Activation**: **`slds.modalHeadlessLtn`**

#### **Snippet**

	<div style="height:640px">
		<section role="dialog" tabindex="-1" aria-labelledby="modal-heading-01" aria-modal="true" aria-describedby="modal-content-id-1" class="slds-modal slds-fade-in-open">
			<div class="slds-modal__container">
				<header class="slds-modal__header">
					<button class="slds-button slds-button_icon slds-modal__close slds-button_icon-inverse" title="${1:Close}">
						<lightning:icon iconName="utility:close" size="large"/>
						<span class="slds-assistive-text">"${2:Close}"</span>
					</button>
				</header>
				<div class="slds-modal__content slds-p-around_medium" id="modal-content-id-1">
					${0:<!-- Put yout modal content here -->}
				</div>
				<footer class="slds-modal__footer">
					<lightning:button label="${3:Cancel}" title="${3:Cancel}" onclick="{!c.${4:jsAction}}" />
					<lightning:button variant="brand" label="${5:Save}" title="${5:Save}" onclick="{!c.${6:jsAction}}" />
				</footer>
			</div>
		</section>
		<div class="slds-backdrop slds-backdrop_open"></div>
	</div>

### [**SLDS Modal Dialog Footless**](#slds-6)

Create a base Modal Dialog Footless Code Unit with Salesforce Lightning Design System (SLDS) 

[Documentation](https://www.lightningdesignsystem.com/components/modals/#Footless)

- **Activation**: **`slds.modalFootless`**

#### **Snippet**

	<div style="height:640px">
		<section role="dialog" tabindex="-1" aria-labelledby="modal-heading-01" aria-modal="true" aria-describedby="modal-content-id-1" class="slds-modal slds-fade-in-open">
			<div class="slds-modal__container">
				<header class="slds-modal__header">
					<button class="slds-button slds-button_icon slds-modal__close slds-button_icon-inverse" title="${1:Close}">
						<svg class="slds-button__icon slds-button__icon_large" aria-hidden="true">
							<use xlink:href="/assets/icons/utility-sprite/svg/symbols.svg#close"></use>
						</svg>
						<span class="slds-assistive-text">"${2:Close}"</span>
					</button>
					<h2 id="modal-heading-01" class="slds-text-heading_medium slds-hyphenate">"${3:Header Text}"</h2>
				</header>
				<div class="slds-modal__content slds-p-around_medium" id="modal-content-id-1">
					${0:<!-- Put yout modal content here -->}
				</div>
			</div>
		</section>
		<div class="slds-backdrop slds-backdrop_open"></div>
	</div>

### [**SLDS Modal Dialog Footless Lightning**](#slds-7)

Create a base Modal Dialog Code Footless Unit with Salesforce Lightning Design System (SLDS) and Lightning elements (Buttons, icon...) 

[Documentation](https://www.lightningdesignsystem.com/components/modals/#Footless)

- **Activation**: **`slds.modalFootlessLtn`**

#### **Snippet**

	<div style="height:640px">
		<section role="dialog" tabindex="-1" aria-labelledby="modal-heading-01" aria-modal="true" aria-describedby="modal-content-id-1" class="slds-modal slds-fade-in-open">
			<div class="slds-modal__container">
				<header class="slds-modal__header">
					<button class="slds-button slds-button_icon slds-modal__close slds-button_icon-inverse" title="${1:Close}">
						<lightning:icon iconName="utility:close" size="large"/>
						<span class="slds-assistive-text">"${2:Close}"</span>
					</button>
					<h2 id="modal-heading-01" class="slds-text-heading_medium slds-hyphenate">"${3:Header Text}"</h2>
				</header>
				<div class="slds-modal__content slds-p-around_medium" id="modal-content-id-1">
					${0:<!-- Put yout modal content here -->}
				</div>
			</div>
		</section>
		<div class="slds-backdrop slds-backdrop_open"></div>
	</div>

### [**SLDS Modal Dialog Directional**](#slds-8)

Create a base Modal Dialog Directional Code Unit with Salesforce Lightning Design System (SLDS) 

[Documentation](https://www.lightningdesignsystem.com/components/modals/#Directional)

- **Activation**: **`slds.modalDirectional`**

#### **Snippet**

	<div style="height:640px">
		<section role="dialog" tabindex="-1" aria-labelledby="modal-heading-01" aria-modal="true" aria-describedby="modal-content-id-1" class="slds-modal slds-fade-in-open">
			<div class="slds-modal__container">
				<header class="slds-modal__header">
					<button class="slds-button slds-button_icon slds-modal__close slds-button_icon-inverse" title="${1:Close}">
						<svg class="slds-button__icon slds-button__icon_large" aria-hidden="true">
							<use xlink:href="/assets/icons/utility-sprite/svg/symbols.svg#close"></use>
						</svg>
						<span class="slds-assistive-text">"${2:Close}"</span>
					</button>
					<h2 id="modal-heading-01" class="slds-text-heading_medium slds-hyphenate">"${3:Header Text}"</h2>
				</header>
				<div class="slds-modal__content slds-p-around_medium" id="modal-content-id-1">
					${0:<!-- Put yout modal content here -->}
				</div>
				<footer class="slds-modal__footer slds-modal__footer_directional">
					<button class="slds-button slds-button_neutral">${4:Skeep this Step}</button>
					<button class="slds-button slds-button_brand">${4:Save &amp; Next}</button>
				</footer>
			</div>
		</section>
		<div class="slds-backdrop slds-backdrop_open"></div>
	</div>

### [**SLDS Modal Dialog Directional Lightning**](#slds-9)

Create a base Modal Dialog Code Directional Unit with Salesforce Lightning Design System (SLDS) and Lightning elements (Buttons, icon...) 

[Documentation](https://www.lightningdesignsystem.com/components/modals/#Directional)

- **Activation**: **`slds.modalDirectionalLtn`**

#### **Snippet**

	<div style="height:640px">
		<section role="dialog" tabindex="-1" aria-labelledby="modal-heading-01" aria-modal="true" aria-describedby="modal-content-id-1" class="slds-modal slds-fade-in-open">
			<div class="slds-modal__container">
				<header class="slds-modal__header">
					<button class="slds-button slds-button_icon slds-modal__close slds-button_icon-inverse" title="${1:Close}">
						<lightning:icon iconName="utility:close" size="large"/>
						<span class="slds-assistive-text">"${2:Close}"</span>
					</button>
					<h2 id="modal-heading-01" class="slds-text-heading_medium slds-hyphenate">"${3:Header Text}"</h2>
				</header>
				<div class="slds-modal__content slds-p-around_medium" id="modal-content-id-1">
					${0:<!-- Put yout modal content here -->}
				</div>
				<footer class="slds-modal__footer slds-modal__footer_directional">
					<lightning:button label="${4:Skeep this Step}" title="${4:Skeep this Step}" onclick="{!c.${5:jsAction}}" />
					<lightning:button variant="brand" label="${6:Save &amp; Next}" title="${6:Save &amp; Next}" onclick="{!c.${7:jsAction}}" />
				</footer>
			</div>
		</section>
		<div class="slds-backdrop slds-backdrop_open"></div>
	</div>





