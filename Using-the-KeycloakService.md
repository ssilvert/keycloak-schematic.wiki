# Using the KeycloakService
keycloak-schematic installs an injectable KeycloakService.  This is added to your application in exactly the same manner as any other service created with the Angular CLI.

### Using in your app
Just import and add to the constructor of your class.
```typescript
import { KeycloakService } from './keycloak-service/keycloak.service';
.
.
constructor(private kcSvc: KeycloakService) {}
```
### Usage
KeycloakService is a wrapper for the Keycloak javascript adapter.  The methods available are as follows:
```typescript
authenticated(): boolean
login(options?: KeycloakLoginOptions) : void
logout(redirectUri?: string) : void
account(): void
authServerUrl(): string
realm(): string
client(): KeycloakClient
```
### Using the Keycloak javascript adapter directly
The KeycloakService does not expose everything you might need for more advanced usage.  If you want to use the javascript adapter directly, you can call the ```client()``` method:
```typescript
import { KeycloakService, KeycloakClient } from './keycloak-service/keycloak.service';
...
constructor(private kcSvc: KeycloakService) {
   const kcClient:KeycloakClient = kcSvc.client();
   this.isPowerUser = kcClient.hasRealmRole('PowerUser');
}
```
For details on using the Keycloak javascript adapter, see the ['Securing Apps' document](http://www.keycloak.org/docs/latest/securing_apps/index.html#_javascript_adapter) from Keycloak.