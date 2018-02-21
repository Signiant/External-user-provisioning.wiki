
Extending the tool to accept another service requires adding only one more python and adding a new section to the config file.

1. Create a folder in the plugins with the name of your service.
2. Create a __init__.py file then add a inviteUser() and removeUser() function.
3. Add getJsonResponse() to return an object containing the service title and instruction contained in the email and a log message to output for both functions.
```
def inviteUser(email, config_Map, permissions, plugin_tag, name):
    #logic goes here`
    return getJsonResponse(name, email_msg, log_msg, instruction_msg)
```
4. The tool determines what services can be run by looking at the config file. In the config file under the plugins field add another tag and plugin, these are the qualifiers that determine the plugin to be run. “plugin” refers to the service being run and ‘’tag’ is the environment within the service to be run. These fields are mandatory. 
5. Make sure private keys are added to the config file and nowhere else.

