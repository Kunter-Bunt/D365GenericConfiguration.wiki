For the backend this repository includes a DAL-Project that serves as an example for retrieval of configurations in the backend.

### Basic usage 
You start by instanciating the GenericConfigurationReader Class with wither the enclosed Context or an IOrganizationService, these will be used to query CRM. The passed TracingService is used for trace logging.
You can then call the GetString, GetNumber, GetBool, GetList and GetObject functions with the key you want to read. Because the value is always a string, the functions aside from GetString will use some form of conversion to generate their output.
As keys can be unconfigured and conversions can fail, all the functions will take a default value as second parameter that will be returned in such cases. This shall prevent problems when people forget to configure/missconfigure features and shall force developers to think about how their feature will behave by default.

### Samples
```
var configReader = new GenericConfigurationReader(myOrganizationService, myTracingService);
string config = configReader.GetString("myKey", string.Empty);
```
And thats it. These two lines will try to retrieve a configuration with the key "myKey", will return its value as string and if there is no configuration, config will be string.Empty.  
For other examples please refer to the [UnitTests of the Reader](https://github.com/Kunter-Bunt/D365GenericConfiguration/blob/master/Source/GenericConfiguration/mwo.GenericConfiguration.DAL.Tests/GenericConfigurationReaderTests.cs). 
They are all pretty short and show the other functions as well. They also provide some ideas for default values and for example how that eliminates the need to specify the needed generic in GetObject, making the call easier.

### Caching
The Reader uses MemoryCache.Default to reduce calls to Dynamics. This shall improve performance of custom code and also relieves some load from the Dynamics Server. While this will work very well on self hosted applications like APIs, the Dynamics sandboxes will change, thus eliminating the cache.
Yet still this is leveraged to at least catch reads performed in the same correlation and possibly more. As the sandbox nature would also prevent other forms of local caching only using an external cache like Redis would yield a permant cache. 
However by experience a call to an external Service is likely to be slower than asking Dynamics. A call to a reasonably sized Generic Configuration (<1000 entries) takes around 10ms in a production instance (no warranty, just experience). 
The reader comes with a predefined caching duration of 10 minutes to preserve the configurability of the system if the cache is persistent on an application.

## Reference
The classname is mwo.GenericConfiguration.DAL.GenericConfigurationReader.

### Constructors
##### GenericConfigurationReader(IOrganizationService service, ITracingService trace)  
##### GenericConfigurationReader(mwo.GenericConfiguration.DAL.Models.CRM.CrmServiceContext context, ITracingService trace)

### Poperties
##### TimeSpan DefaultCacheDuration { get; } = TimeSpan.FromMinutes(10);
You may change the default caching duration here. Maybe this shall be configurable, too?

### Methods
##### string GetString(string key, string defaultValue)
Simply returns mwo_value or the default value  

##### IEnumerable\<string> GetList(string key, IEnumerable\<string> defaultValue) 
Splits the retrieved value based on mwo_type, either by semicolon or comma

##### bool? GetBool(string key, bool? defaultValue)  
Converts the retrieved value to a boolean

##### double GetNumber(string key, double defaultValue)  
Converts the retrieved value to a double

##### TOut GetObject\<TOut>(string key, TOut defaultValue)
Parses the value to an object based on the type. The .NET standard JavaScriptSerializer and XMLSerializer will be used to not create additional dependencies. If you are integrating this class as source to your project you might want to switch the serialization class to be inline with your project.

