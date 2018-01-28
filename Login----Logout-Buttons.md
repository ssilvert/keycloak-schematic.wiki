### Adding Login and Logout to your application
keycloak-schematic adds the [KeycloakService](https://github.com/ssilvert/keycloak-schematic/wiki/Using-the-KeycloakService), which makes it easy to create login and logout buttons.

## First, inject the [KeycloakService](https://github.com/ssilvert/keycloak-schematic/wiki/Using-the-KeycloakService) into your component.

```typescript
import { KeycloakService } from './keycloak-service/keycloak.service';
.
.
constructor(private kcSvc: KeycloakService) {}
```
## Then, use the service in your html
```html
<button [hidden]="!kcSvc.authenticated()" (click)="kcSvc.logout('http://localhost:4200/')">Log Out</button>
<button [hidden]="kcSvc.authenticated()" (click)="kcSvc.login()">Log In</button>
```
* Note that logout() has an optional parameter telling where to redirect when logout is completed.