Each plugin has two functions: InviteUser() and removeUser(). These functions handle all the steps required for their respective API services. Modifying the plugins is as simple as updating the function in the Python file in External-user-provisioning/project/plugins/<plugin_name>.

For information on how to setup authentication token head to [Setup](https://github.com/Signiant/External-user-provisioning/wiki/Setup)

Below contains the APIs used for this tool.

## API Documentation Links

#### Papertrail
* The Settings API Endpoint for User Management: https://help.papertrailapp.com/kb/how-it-works/settings-api/#invite-user

#### BitBucket
* REST API Version 1: https://confluence.atlassian.com/bitbucket/version-1-423626337.html

#### Slack
* Web API: https://api.slack.com/web
* API token generator : https://api.slack.com/custom-integrations/legacy-tokens

#### AWS
* Connect to AWS with the Boto3 module: https://boto3.readthedocs.io/en/latest/guide/quickstart.html
* Boto3 IAM service: http://boto3.readthedocs.io/en/latest/reference/services/iam.html

#### Azure Active Directory
* Azure SDK Installation: https://docs.microsoft.com/en-us/visualstudio/python/azure-sdk-for-python
* Azure SDK Active Directory Graph Rbac API: http://azure-sdk-for-python.readthedocs.io/en/latest/graphrbac.html?highlight=graphrbac_client

#### Jira
* JIRA Cloud REST API: https://developer.atlassian.com/cloud/jira/platform/rest/#api-api-2-user-post
* JIRA API disabling users Request Ticket: https://jira.atlassian.com/browse/JRASERVER-44801