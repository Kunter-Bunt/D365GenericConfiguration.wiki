### Managed Solution
If you want to use the Generic configuration as is, you can simply download the [GenericConfiguration_managed](https://github.com/Kunter-Bunt/D365GenericConfiguration/blob/master/GenericConfiguration_1_0_0_0_managed.zip) from the Project and import to your Dynamics environment. As this is a managed solution you can simply remove it from the instance if it does not fit your needs.  
Installing the managed solution will already provide you the following components:
- The mwo_genericconfiguration entity (Generic Configuration)
- 3 security roles to cover basic priviledge needs with your users
- Type validation on the configurations you make
- A custom workflow activity to integrate with your workflows
- A webresource that acts as a Data Access Layer with the frontend, integrate the dal with your JavaScript by declaring a webresource dependency and then caling its static functions

### Backend Data Access Layer (DAL)
For the backend (C#) providing something with a solution is not that easy. 
While you could use the custom workflow activity from the backend as well, this will not perform well and I would suggest you either integrate the whole [mwo.GenericConfiguration.DAL](https://github.com/Kunter-Bunt/D365GenericConfiguration/tree/master/Source/GenericConfiguration/mwo.GenericConfiguration.DAL) 
project to yours and use ILMerge (ILMerge is not MS supported!) or you just copy the [ICache](https://github.com/Kunter-Bunt/D365GenericConfiguration/blob/master/Source/GenericConfiguration/mwo.GenericConfiguration.DAL/ICache.cs), 
[CacheManger](https://github.com/Kunter-Bunt/D365GenericConfiguration/blob/master/Source/GenericConfiguration/mwo.GenericConfiguration.DAL/CacheManager.cs) and 
[GenericConfigurationReader](https://github.com/Kunter-Bunt/D365GenericConfiguration/blob/master/Source/GenericConfiguration/mwo.GenericConfiguration.DAL/GenericConfigurationReader.cs) Classes to you project and then adapt the GenericConfigurationReader to your own ServiceContext.  
Sadly, while the later option is the supported way, it puts work on those trying to use the Generic Configuration and also requires some understanding of the GenericConfigurationReader class that ideally should not be necessary. I will happily take advice on how to improve the situation here.  
EDIT: A better solution could be achieved by migrating mwo.GenericConfiguration.DAL to a .NET Shared Project and then packing a NuGet from that. The result could then be integrated by simply including the NuGet to your project, no ILMerge would be required as Shared Projects are compiled as part of the referencing project. This is on my TODO.

### Customizing
If you want to customize the solution itself for example with new roles, a configuration hierarchy, or ... import the also provided [unmanaged solution](https://github.com/Kunter-Bunt/D365GenericConfiguration/blob/master/GenericConfiguration_1_0_0_0.zip) to your development environment and export a managed solution from there. 
I case you wish to change the included plugins you will find the code as well as necessary key, spkl etc in [mwo.GenericConfiguration.Plugins](https://github.com/Kunter-Bunt/D365GenericConfiguration/tree/master/Source/GenericConfiguration/mwo.GenericConfiguration.Plugins).
If your changes are general and not project specific you also might consider contributing to this project with a Pull Request. However the solution shall stay simple, to be easy to use. 
I dont want to create a can all be all monster here, I would prefer to create separate entities and solutions for special use cases like dedicated feature switches etc. 