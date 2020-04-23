For the frontend, the solution provides a Javascript webresource that can be used from other webresources by declaring a webresource dependency and the calling the enclosed functions. The functions take the key to retrieve as first argument and return a promise.

### Default Values
As second argument all functions take a default value that will be returned if the key is not present or not parseable. This shall be used to prevent problems with unconfigured features on the target instance.

### Storage
As third argument all functions take an object implementing the Storage Interface. Usually that will either be window.sessionStorage or window.localStorage.  
This storage will be used to cache configurations in, if you dont want caching of configuration, pass null or undefined as third parameter. Also be careful with window.localStorage, you will need to implement a way to clear the configurations from localStorage to keep your users browser responding to configuration changes.

### Sample
This simple example calls for a configuration key "x", has null as default and uses sessionStorage as cache. It then prints the result to the the console.  
`GenericConfigurationReader.GetString("x", null, window.sessionStorage).then((value) => console.log(value));`

Contrary to the fist example here a number is printed to the console and localStorage captures the retrieved value beyond the user closing his browser.  
`GenericConfigurationReader.GetNumber("num", null, window.localStorage).then((res) => console.log(res));`

In this example a JSON key is deserialized as object, if this fails, the default object in the second parameter will be used for further code. Caching is disabled in this example.  
`GenericConfigurationReader.GetObject("json", {"x": true}, null).then((res) => console.log(res));`

[[images/jsdal.png]]

## Reference
The webresource has the unique name mwo_/GenericConfigurationReader.js. 
All functions take 3 arguments
1. The key you want to retrieve as string.
2. A default value, that will be returned if something fails or is not present.
3. A storage that will be used as cache. Can be null or undefined if caching is not wanted.

All functions retun a promise, either resolving to the value of the configuration or the given default value. 

#### GenericConfigurationReader.GetString(string, string, Storage)
GetString returns the string value stored in mwo_value in the promise.

#### GenericConfigurationReader.GetNumber(string, Number, Storage)
GetString returns the value stored in mwo_value casted as number in the promise.

#### GenericConfigurationReader.GetBool(string, Boolean, Storage)
GetString returns the value stored in mwo_value casted as boolean in the promise.

#### GenericConfigurationReader.GetList(string, List\<string>, Storage)
GetString returns the value stored in mwo_value as list split by the delimiter, specified by mwo_type in the promise.

#### GenericConfigurationReader.GetObject(string, object, Storage)
GetString returns the value stored in mwo_value as object, parsed by JSON.parse or the DOMParser based on mwo_type in the promise.