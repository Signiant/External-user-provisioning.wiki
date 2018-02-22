## Adding users to multiple environments within a service 

Refer to this section to enable the tool to handle adding a user to multiple environments within a web service. For an example on how to handle this refer to the aws dev1 and aws dev 2 sections in the config file included in the samples folder. 

Handling more than one dev environment does not require any code changes if both environments handle authentication and user provisioning in the same manner. However, if that is not the case refer to the section on adding plugins. If both environments do follow the same pattern, follow these steps:
1. Add another section under plugins in the config file to hold unique data for the new environment.  
2. Copy the whole section that contains configuration for the first environment and change the tag to refer to the new environment while leaving the plugin name the same.
3. Change identifications and passwords in the new environments. 

Thats it !