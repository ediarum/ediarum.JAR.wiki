This page documents the Java operations which are offered by the Java archive "ediarum.jar" and which extend the functionalities avaible in [Oxygen XML](http://www.oxygenxml.com) for frameworks. The file ediarum.jar is part of the software solution "ediarum" which is a package of three different combinable software solutions and technologies: eXistdb, Oxygen XML Author and ConTeXt. The package and multiple extensions - not the software himself - are developed by TELOTA - an iniatitve for the "Digital Humanities" at the Berlin-Brandenburg Academy of Sciences and Humanities.  [Read the project description for more information](https://www.ediarum.org/).

## Table of Content 

- [Installation](#installation)
- [Register functions](#register-functions)
  * [Register Surround With Element Operation](#register-surround-with-element-operation)
  * [Register Insert Fragment Operation](#register-insert-fragment-operation)
  * [Register Change Attribute Operation](#register-change-attribute-operation)
  * [Register Surround With Different Fragments Operation](#register-surround-with-different-fragments-operation)
- [Referencing Operations](#referencing-operations)
  * [Insert Reference for Link Target Operation](#insert-reference-for-link-target-operation)
- [Surround With Different Fragments Operation](#surround-with-different-fragments-operation)
- [Other Operations](#other-operations)
  * [Insert Fragment After Operation](#insert-fragment-after-operation)
  * [Enumerate Elements Operation](#enumerate-elements-operation)
  * [Open File Operation](#open-file-operation)
  * [Execute Command Operation](#execute-command-operation)
- [Dates Operations](#dates-operations)
  * [Find Dates Operation](#find-dates-operation)
  * [Open Date Config Operation](#open-date-config-operation)
- [Deprecated Operations](#deprecated-operations)
  * [Multiple Actions Operation](#multiple-actions-operation)
- [Credits](#credits)

## Installation

The file ediarum.jar offers additionals Java operations for the use in an Oxygen XML framework. If you would like to only use these functions you just have to [download the file ediarum.jar](https://github.com/ediarum/ediarum.JAR/blob/master/dist/ediarum.jar) and store it into your framework. Then you have to reference to this JAR file in your Oxygen framework definition in the tab "Classpath". After this you will find the additional Java operations in the list when creating or editing an action.

In the Oxygen XML framework _ediarum.BASE.edit_ the file ediarum.jar is already included and therefore all operations are availabe for re-using. Many actions provided by ediarum.BASE.edit use these functions too. 

## Register functions

Functions for inserting references from an XML file to a (or muliple) central register / index file(s). 

### Register Surround With Element Operation

_org.bbaw.telota.ediarum.RegisterSourroundWithElementOperation_

Opens a dialogue where the user can select an entry from an index. Inserts then an XML element with a corresponding ID (in an attribute) at the position of the caret or around the selection. With the help of this operation, for example, names of persons can be marked at any position in a continuous text and linked to the register. For defined structures in metadata (e.g. teiHeader) see below "Register Instert Fragement Operation". 

| Parameter  | Description                                                                                                                                                                                                |
| :--------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| URL        | URL of the central index xml file or an API, which provides an XML output, e.g.: http://user:passwort@example.edu/persons.xml |
| node       | XPath expression to the selectable elements or list items, e.g.: `//person` or `//tei:item` |
| namespaces | An whitespace separated list of namespace declarations with QNames before a colon, e.g.: `tei:http://www.tei-c.org/ns/1.0` | 
| item rendering | A string how the items are rendered in the list. Use $XPATH{expression} for xpath expressions (starting with @, /, //, ./), E.g.: `$XPATH{/name}, $XPATH{/forename} ($XPATH{/birth})` | 
| item variable | The item variable, usually an ID, which is used for the XML fragment, e.g.: `#$XPATH{@xml:id}` | 
| multiple selection | When is enabled, multiple items in the selection menu can be selected |
| item seperator | The string for separating the item variables. Default value is a space. |
| element | The XML fragment which should be inserted at current caret position, e.g.: `<persName xmlns='http://www.tei-c.org/ns/1.0' key='$ITEMS' />`. `$ITEMS` refers to the item variable (see above).

### Register Insert Fragment Operation

_org.bbaw.telota.ediarum.RegisterInsertFragmentOperation_

Opens a dialogue where the user can select an entry from an index. An xml element with the corresponding ID will be inserted at the location _defined by an XPath_. This operation is intended for register links of persons, places, etc. that are to be created in fixed metadata structures (e.g. in teiHeader//correspAction/persName).

| Parameter      | Description                                                                                                                                                                                                |
| :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| URL        | URL of the central index xml file or an API, which provides an XML output, e.g.: http://user:passwort@example.edu/persons.xml |
| node       | XPath expression to the selectable elements or list items, e.g.: `//person` or `//tei:item` |
| namespaces | An whitespace separated list of namespace declarations with QNames before a colon, e.g.: `tei:http://www.tei-c.org/ns/1.0` | 
| item rendering | A string how the items are rendered in the list. Use $XPATH{expression} for xpath expressions (starting with @, /, //, ./), E.g.: `$XPATH{/name}, $XPATH{/forename} ($XPATH{/birth})` | 
| item variable | The item variable, usually an ID, which is used for the XML fragment, e.g.: `#$XPATH{@xml:id}` | 
| multiple selection | When is enabled, multiple items in the selection menu can be selected |
| item seperator | The string for separating the item variables. Default value is a space. |
| element | The XML fragment which should be inserted at current caret position, e.g.: `<persName xmlns='http://www.tei-c.org/ns/1.0' key='$ITEMS' />`. `$ITEMS` refers to the item variable (see above).
| insertLocation | An XPath expression indicating the insert location for the fragment. Note: If it is not defined then the insert location will be at the caret. |
| insertPosition | The insert position relative to the node determined by the XPath expression. Can be: Before, Inside as first child, Inside as last child or After. Note: If the XPath expression is not defined this argument is ignored |
| schemaAware | Controlling if the insertion is schema aware or not. When is enabled and the fragments insertion is not allowed, a dialog will be shown |

### Register Change Attribute Operation

_org.bbaw.telota.ediarum.RegisterChangeAttributeOperation_

Opens a dialogue where the user can select an entry from an index. This operation _inserts an attribute_ with ID corresponding to the selected index entry in the xml element _defined via XPath_. This operation allows you to add an attribute with an ID previously selected from a list (people, places, etc.) to existing XML elements.

| Parameter                         | Description                                                                                                                                                                                                |
| :-------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| URL        | URL of the central index xml file or an API, which provides an XML output, e.g.: http://user:passwort@example.edu/persons.xml |
| node       | XPath expression to the selectable elements or list items, e.g.: `//person` or `//tei:item` |
| namespaces | An whitespace separated list of namespace declarations with QNames before a colon, e.g.: `tei:http://www.tei-c.org/ns/1.0` | 
| item rendering | A string how the items are rendered in the list. Use $XPATH{expression} for xpath expressions (starting with @, /, //, ./), E.g.: `$XPATH{/name}, $XPATH{/forename} ($XPATH{/birth})` | 
| item variable | The item variable, usually an ID, which is used for the XML fragment, e.g.: `#$XPATH{@xml:id}` | 
| multiple selection | When is enabled, multiple items in the selection menu can be selected |
| item seperator | The string for separating the item variables. Default value is a space. |
| attribute name                    | The name of the attribute to be inserted, e.g.: `key`                                                                                                                                                                                                                                                                                                                    
| xpath to element of the attribute | A relative XPath expression to the element, starting at the current selected text, e.g.: `./child` or  `.`|
| attribute value | Value of this attribute, e.g.: `someText_$ITEMS` or  `$ITEMS` |

### Register Surround With Different Fragments Operation

_org.bbaw.telota.ediarum.RegisterSurroundWithDifferentFragmentsOperation_

Opens a dialogue where the user can select an entry from an index. This operation inserts one or more element(s) with corresponding ID around selected text area. Thats not like the _Register Surround With Element Operation_ above. With this operation, it is possible to surround an text area with two _different_ XML elements, which have an additional ID - beside the ID from the index entry - to reference to each other. Example:

	<index spanTo="#gfq_j3f_ng" indexName="places" corresp="#p12345">
	<term>Name of index entry</term></index> Lorem ipsum dolor sit amet,
	consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore
	magna aliquyam<anchor type="indexedarea" xml:id="gfq_j3f_ng"/>

| Parameter  | Description                                                                                                                                                                                                                                                                                                                     |
| :--------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| URL        | URL of the central index xml file or an API, which provides an XML output, e.g.: http://user:passwort@example.edu/persons.xml |
| node       | XPath expression to the selectable elements or list items, e.g.: `//person` or `//tei:item` |
| namespaces | An whitespace separated list of namespace declarations with QNames before a colon, e.g.: `tei:http://www.tei-c.org/ns/1.0` | 
| expression | A string how the items are rendered in the list. Use $XPATH{expression} for xpath expressions (starting with @, /, //, ./), E.g.: `$XPATH{/name}, $XPATH{/forename} ($XPATH{/birth})` | 
| expression | The phrase displayed in the select list (strings are noted in "", attributes start with @, elements with /, kindelements with // and XPath expressions with .), e.g.: /name+", "+/country+" "+/shortdescription |
| id | ID of the elements in the XML document to reference to each other (note that this is _not_ the ID of the index entry!), e.g. `i${id}` |
| firstElement | _Before_ the selected text this element is inserted. Use $ID for  the reusable id, $XPATH{expression} for xpath expressions (starting with @, /, //, ./, # (for functions)), e.g.: `<index xmlns='http://www.tei-c.org/ns/1.0' spantTo='$ID' indexName='persons' corresp='$XPATH{@xml:id}'><term>$XPATH{/name}, $XPATH{/forename}</term></index>` |
| secondElement | _After_ the selected text this element is inserted. Use $ID for  the reusable id, $XPATH{expression} for xpath expressions (starting with @, /, //, ./, # (for functions)), e.g.: `<index xmlns='http://www.tei-c.org/ns/1.0' spantTo='$ID' indexName='persons' corresp='$XPATH{@xml:id}'><term>$XPATH{/name}, $XPATH{/forename}</term></index>` |


## Referencing Operations

### Insert Reference for Link Target Operation

_org.bbaw.telota.ediarum.InsertReferenceForLinkTargetOperation_

Opens a dialog which shows all opened files. For each file possible link targets are listed. An XML element with references to the link targets or files is inserted. **Please note:** This operation is based of the currently, in Oxygen XML, opened XML files. 

| Parameter       | Description                                                                                                                                                                                            |
| :-------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| root-path       | Starting string of the files which contain link targets. This part isn't displayed as title. Usually the database path, e.g. /exist/webdav/db/. | 
| xpath           | XPath expression to the XML element that will be linked, e.g.: `//anchor`. Not that this XPath ignores namespaces |
| id-attribute    | Name of the attribute of the linked element, that carries the ID, e.g.: `xml:id`. Note that this is just the (local-)name, not an XPath, so no `@` is necessary |
| id start prefix | The ID prefix of the start target element that will be linked, e.g. `start_`|
| id stop prefix  | The ID Prefix of the end element that will be linked, e.g.: `stop_`|
| element         | The new element which should contain the reference to the link target. The variables `$FILEPATH`, `$FILE_ID`, `$STARTPREFIX`, `$STOPPREFIX`, `$ID` could be used, e.g. `<ref xmlns='http://www.tei-c.org/ns/1.0' target='$FILEPATH/#$STARTPREFIX$ID'/>`|
| altern. element | The new element, if the link target is just a file (and not an element elsewhere in the text). The variables `$FILEPATH`, `$FILE_ID` could be used, e.g. `<ref xmlns='http://www.tei-c.org/ns/1.0' target='$FILEPATH'/>`|

## Surround With Different Fragments Operation

_org.bbaw.telota.ediarum.SurroundWithDifferentFragmentsOperation_

Inserts before and after the selection _differents_ elements in the XML document. This operation is similar to operation B (see above), but without the register linking functionality. It is used to insert two milestone elements that refer to each other using an ID, e.g. two `tei:anchor` elements.     

| Parameter | Description                                                                                                |
| :-------- | :--------------------------------------------------------------------------------------------------------- |
| id        | ID that will be used multiple times in the inserted elements                                               |
| first element  | The XML fragment which should be inserted _before_ the selection. The id is inserted with the variable $ID. E.g.: `<anchor xmlns="http://www.tei-c.org/ns/1.0" type="target" xml:id="start_$ID"/>` |
| second element | The XML fragment which should be inserted _after_ the selection. The id is inserted with the variable $ID. E.g.: `<anchor xmlns="http://www.tei-c.org/ns/1.0" type="target" xml:id="stop_$ID"/>`

## Other Operations

### Insert Fragment After Operation

_org.bbaw.telota.ediarum.InsertFragmentAfterOperation_

Insert a document fragment after allowed preceding siblings. This operation is intended to provide the functionality of the _ro.sync.ecss.extensions.commons.operations.InsertFragementOperation_ (Oxygen XML built-in) while simplifying the configuration. With the help of this operation insert actions in defined metadata structures (like in teiHeader) can be realized much easier.

| Parameter | Description     |
| :-------- | :-------------- |
| element | The XML fragment which should be inserted at the insert location. |
| insertLocation | An XPath expression indicating the insert location for the fragment.
Note: If it is not defined then the insert location will be at the caret.|
| insertAfter | A comma separated list of XPath expressions which are allowed as preceding siblings.|
| schemaAware | Controlling if the insertion is schema aware or not. When is enabled and the fragments insertion is not allowed, a dialog will be shown. Can be: true, false. Default value is true.|

### Enumerate Elements Operation 

_org.bbaw.telota.ediarum.EnumerateElementsOperation_

**Documentation pending.**

### Open File Operation

_org.bbaw.telota.ediarum.OpenFileOperation_

Opens a file in an external program (with the system standard program for this type of file)

| Parameter | Description     |
| :-------- | :-------------- |
| URL       | The URL of the file. A local file can be opened with `file://path-to-file` |



### Execute Command Operation

_org.bbaw.telota.ediarum.ExecuteCommandOperation_

Execute an external program.

| Parameter | Description                   |
| :-------- | :---------------------------- |
| Command   | Command that will be executed |


## Dates Operations

### Find Dates Operation

_org.bbaw.telota.ediarum.dates.FindDatesOperation_

**Documentation pending.**

### Open Date Config Operation

_org.bbaw.telota.ediarum.dates.OpenDatenConfigOperation_

**Documentation pending.**

## Deprecated Operations

### Multiple Actions Operation 

This operation was adpoted by Oxygen XML and is now included out-of-the-box in Oxygen XML. Therefore we dropped this operation from ediarum.jar. See ExecuteMultipleActionsOperation in ro.sync.ecss.extensions.commons.operations.


### Credits

Developed by Martin Fechner, Berlin-Brandenburg Academy of Sciences and Humanities 2012-2019.