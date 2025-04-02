Command to install Az Module and use it from powershell.
Install-Module -Name Az -AllowClobber -Scope CurrentUser

DefaultAzureCredential : 
A class in the Azure Identity client library that simplifies authentication across Azure services. It automatically tries multiple authentication methods in a predefined order, making it ideal for local development, testing, and production environments.


Bicep : Domain specific langauge that is tightly bound to Azure unlike terraform that is multicloud resource provider
Its a sugar coat over ARM JSON. what ever is written in .bicep when "bicep build xyz.bicep" transpiles into a ARM json.
https://learn.microsoft.com/en-us/training/paths/fundamentals-bicep/
