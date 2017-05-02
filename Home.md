**svyOAuth** is an object-oriented API for authenticating per the [OAuth2](https://oauth.net/2/) specification.

# API Documentation

The API consists of the primary class [AuthorizationRequest](#simplesearch), which processes a request to authenticate to an OAuth server.

**Example**

```
// get an authorized HTTP client
var client = scopes.svyOAuth.createAuthorizationRequest()
		.setAuthServerURL(myAuthURI)
		.setTokenServerURL(myTokenURI
		.setClientSecret(clientSecret)
		.setClientID(clientID)
		.addScope(myScope)
		.execute('me'); // arbitrary user name

// execute an HTTP GET to your service endpoint
var res = client.get('http://my-web-service/endpoint').execute();

// get the response body as string
var str = res.getContent();
```


# AuthorizationRequest
A single scope that contains the classes

## Method Detail

### setClientID
---

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **clientID** | The client ID needed by the auth server| Required

**returns** 

[AuthorizationRequest](#authorizationrequest)

**example**

```
var client = scopes.svyOAuth.createAuthorizationRequest();
client.setClientID('abc123');
```

### setClientSecret
---

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **clientSecret** | The client secret needed by the auth server| Required

**returns** 

[AuthorizationRequest](#authorizationrequest)

**example**

```
var client = scopes.svyOAuth.createAuthorizationRequest();
client.setClientSecret('my-secret');
```

### setTokenServerURL
---

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **tokenServerURL** | The URL of the service's token server| Required

**returns** 

[AuthorizationRequest](#authorizationrequest)

**example**

```
var client = scopes.svyOAuth.createAuthorizationRequest();
client.setTokenServerURL('http://my-service/token');
```

### setAuthServerURL
---

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **authServerURL** | The URL of the service's auth server| Required

**returns** 

[AuthorizationRequest](#authorizationrequest)

**example**

```
var client = scopes.svyOAuth.createAuthorizationRequest();
client.setAuthServerURL('http://my-service/auth');
```

### addScope
---

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **scope** | The name of a scope that will be authorized| Required

**returns** 

[AuthorizationRequest](#authorizationrequest)

**example**

```
var client = scopes.svyOAuth.createAuthorizationRequest();
client.addScope('access-to-some-protected-resource');
```

### execute
---

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **userName** | The user name of the service. In some cases this may be an arbitrary value as the user is already identified by the clientID| Required

**returns** 

[AuthorizationRequest](#authorizationrequest)

**example**

```
var client = scopes.svyOAuth.createAuthorizationRequest();
client.execute('user-abc');
```