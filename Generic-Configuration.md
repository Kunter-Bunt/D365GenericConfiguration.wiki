The Generic Configuration entity is a way to generate configurations for custom extensions in Dynamics 365 Customer Engagement. This article describes how to create a configuration.

Every configuration needs a key (which is actually a key, so no duplicates!).  
Also you usually provide a value, which holds your configuration. You can then query for the key and work with the retrieved value.

For administration purposes you should also include a help text. What does this key control? Are there special constraints on the value?

At last you can also set the type to enable validation on the value and help resolving the values to something different than string. More on that in the section "Validation".

[[images/entity.png]]