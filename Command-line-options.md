### keycloak-schematic command line options

The basic command for keycloak-schematic looks like this:

```ng generate keycloak --collection @ssilvert/keycloak-schematic --clientId=<clientName>```

There are many other options besides the required clientId.

| Option | Description | Default Value | Required? |
|--------|-------------|---------------|-----------|
|**clientId**|The client id of your app in Keycloak.<br/>Typically, the your package name.| <none> | Yes |
|**appRoot**|The path to create keycloak-service directory.|app|No|
|**sourceDir**|The path of the source directory.|src|No|
|**url**|The url to the Keycloak auth server.|http://localhost:8080/auth|No|
|**realm**|The Keycloak realm for this app.|master|No|

