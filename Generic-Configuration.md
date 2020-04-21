The Generic Configuration entity is a way to generate configurations for custom extensions in Dynamics 365 Customer Engagement. This article describes how to create a configuration.

Every configuration needs a key (1) (which is actually a key, so no duplicates!).  
Also you usually provide a value (2), which holds your configuration. You can then query for the key and work with the retrieved value.

For administration purposes you should also include a help text (3). What does this key control? Are there special constraints on the value?

At last you can also set the type (4) to enable validation on the value and help resolving the values to something different than string. More on that in the section "Validation".

[[images/entity.png]]

## Validation
If you set the type to something different than Unspecified a validation plugin will chack the value and throw if it does not fit the specified type.  
You will receive a business process error when trying to save the entity if the validation fails.

A validation error will look something like this: *Validation Error occured: Boolean type configuraton values must either be True or False. Consider fixing the Value or, if the Value is correct, change the Type to "Unspecified" to skip validation.*

[[images/error.png]]

#### Bool
Will only accept values that are will parsable by .NETs bool.TryParse. For example true, True, false, False are good values. Entering asdfdf will yield an error.

#### Number
Will only accept values that are will parsable by .NETs float.TryParse. For example 1, 1.0, 12323, -1232.3 are good values. Entering asdfdf will yield an error.

#### Comma/Semicolon Separated List
As lists can contain zero or one element after all, the only thing that is checked is that the list does not end with the delimeter to not generate an empty entry at the end when retrieving as list.

#### JSON
Will accept any valid JSON. Has to be deserializable by .NETs JavaScriptSerializer. 

#### XML
Will accept any valid XML. Has to be readable to an XmlDocument by .NETs XmlReader. 

## Reference
|Key|Value|  
|:-------|:-------|  
|EntityLogicalName|mwo_genericconfiguration|  
|Id|mwo_genericconfigurationid|  
|PrimaryAttribute|mwo_key|  
|Keys|mwo_key|  
|Important Attributes|mwo_key,<br/>mwo_value,<br/>mwo_type,<br/>mwo_help|  
|mwo_type|Boolean = 122870003,<br/>CommaseparatedList = 122870005,<br/>JSON = 122870001,<br/>Number = 122870004,<br/>SemicolonseparatedList = 122870006,<br/>Unspecified = 122870000,<br/>XML = 122870002|
|statuscode|Active = 1,<br/>Inactive = 2|
