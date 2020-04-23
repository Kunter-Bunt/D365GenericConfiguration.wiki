The solution comes with 3 predefined security roles that shall cover common scenarios of entity usage.

### Generic Configuration Reader
A role every user that interacts with configured features needs. This role only provides read priviledges, but on a global scale to prevent issues with not beeing able to see configurations.  
For more sophisticated usage with configurations beeing visible to only some users you will need to create a new role instead of using this one. An example for this could be a feature switch that is off by default and is assigned to a beta tester team first before it is assigned to global team, making it generally available.

### Generic Configuration Writer
Allows **basic** create, update and delete of generic configurations. This role can be assigned if you use the entity to for example let user make configurations for themselves or for a specific record. Keep in mind that mwo_key is a key, so in the example of every user having their own keys you will need to assign a unique key to the user.  
The priviledges are basic, the user wont be able to mess with other peoples or admins configurations. What can happen though is that they block a key by creating it before the admin does.

### Generic Configuration Admin
Has the full set of permisisons. Assign this to people that need to actively change configurations that are used organization wide. The operations team would be a candidate if they do not already have System Administrator.  
If you are working with a more fine grained priviledge system, you may consider creating an additional Admin role that only provides the permissions locally/deep to allow departments to configure keys within tighter boundaries. 