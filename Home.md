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


# authorizationrequest
A single scope that contains the classes

## Method Summary

### setClientID
---

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **clientID** | The client ID need by the auth server| Required

**returns** 

[AuthorizationRequest](#authorizationrequest)

**example**

```
var client = scopes.svyOAuth.createAuthorizationRequest();
client.setClientID('abc123');
```
