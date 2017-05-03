Welcome to OAuth2 for Servoy
This module provides OAuth APIs based on the Google Client OAuth project.

# Dependencies 
This module relies on the Google Client OAuth libraries for Java
Before starting, [download the libs](https://developers.google.com/api-client-library/java/google-oauth-java-client/download) and place them in your beans folder


# API Documentation

**svyOAuth** is an object-oriented API for authenticating per the [OAuth2](https://oauth.net/2/) specification.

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
## Class Summary
The API consists of a few key classes.

| Class| Summary
| ---- | -------
**[AuthorizationRequest](#authorizationrequest)** | Represents an authorization request to an OAuth server
**[AuthroizedClient](#authroizedclient)** | Represents an authorized HTTP client session
**[HttpRequest](#httprequest)** | An HTTP method ready to be executed
**[HttpResponse](#httpresponse)** | Represents the response returned by an [HttpRequest](#httprequest)

# AuthorizationRequest
A class that builds and executes an authorization request to the service.

## Method Summary
Return Type | Method | Description
----------- | ------ | -----------
[AuthorizationRequest](#authorizationrequest) | [**setClientID**](#setclientid) | Adds the OAuth client ID to the request
[AuthorizationRequest](#authorizationrequest) | [**setClientSecret**](#setclientsecret) | Adds the OAuth client secret to the request
[AuthorizationRequest](#authorizationrequest) | [**setAuthServerURL**](#setauthserverurl) | Sets the URL of the Authorization server for the authorization flow
[AuthorizationRequest](#authorizationrequest) | [**setTokenServerURL**](#settokenserverurl) | Sets the URL of the Token server for the authorization flow
[AuthorizationRequest](#authorizationrequest) | [**addScope**](#addscope) | Identifies a protected resource that will be accessed
[AuthorizedClient](#authorizedclient) | [**execute**](#execute) | Executes the authorization request and returns a client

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

[AuthroizedClient](#authroizedclient)

**example**

```
var client = scopes.svyOAuth.createAuthorizationRequest();
client.execute('user-abc');
```

# AuthroizedClient
A class that represents a client session which is already authorized and ready to execute HTTP methods

## Method Summary
Return Type | Method | Description
----------- | ------ | -----------
[HttpRequest](#httprequest) | [**get**](#get) | Creates an HTTP GET request
[HttpRequest](#httprequest) | [**post**](#post) | Creates an HTTP POSTrequest
[HttpRequest](#httprequest) | [**put**](#put) | Creates an HTTP PUT request
[HttpRequest](#httprequest) | [**remove**](#remove) | Creates an HTTP DELETE request

## Method Detail

### get
---

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **url** | The URL target for the GET request| Required

**returns** 

[HttpRequest](#httprequest)

**example**

```
var request = client.get('http://my-service');
```

### post
---

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **url** | The URL target for the POST request| Required

**returns** 

[HttpRequest](#httprequest)

**example**

```
var request = client.post('http://my-service/param/value');
```

### put
---

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **url** | The URL target for the PUT request| Required

**returns** 

[HttpRequest](#httprequest)

**example**

```
var request = client.put('http://my-service/param/value');
```

### remove
---

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **url** | The URL target for the DELETE request| Required

**returns** 

[HttpRequest](#httprequest)

**example**

```
var request = client.remove('http://my-service/param/value');
```

# HttpRequest
A class that represents an HTTP request, ready to be executed

## Method Summary
Return Type | Method | Description
----------- | ------ | -----------
[HttpRequest](#httprequest) | [**setURL**](#seturl) | Sets the URL of the request
[HttpRequest](#httprequest) | [**setContent**](#stcontent) | Sets the body content of the request
[HttpRequest](#httprequest) | [**addHeader**](#addheader) | Adds an HTTP request header
[HttpResponse](#httpresponse) | [**execute**](#execute) | Executes the HTTP method and returns a response

## Method Detail

### setURL
---

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **url** | The URL target for the HTTP request| Required

**returns** 

[HttpRequest](#httprequest)

**example**

```
request.setURL('http://my-service/param/value');
```

### setContent
---

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **json** | The body content as a serialized javascript object| Required

**returns** 

[HttpRequest](#httprequest)

**example**

```
request.setContent('{"name":"value"}');
```

### addHeader
---

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **name** | The name of the HTTP header| Required
String | **value** | The value of the HTTP header| Required

**returns** 

[HttpRequest](#httprequest)

**example**

```
request.addHeader('Cache-Control', 'no-cache');
```

### execute
---

**Params**  
None

**returns** 

[HttpResponse](#httpresponse)

**example**

```
var response = request.execute();
```

# HttpResponse
A class that represents an HTTP response after a request

## Method Summary
Return Type | Method | Description
----------- | ------ | -----------
[Number| [**getStatusCode**](#getstatuscode) | gets the HTTP status code (200==OK)
[String| [**getStatusMessage**](#getstatusmessage) | gets the HTTP status message
[String| [**getContent**](#getcontent) | gets the response body content as string

## Method Detail

### getStatusCode
---

**Params**  
None

**returns** 

*Number* The HTTP Status code

**example**

```
var response = request.execute();
var code = response.getStatusCode();
```

### getStatusMessage
---

**Params**  
None

**returns** 

*String* The HTTP Status message

**example**

```
var response = request.execute();
var msg= response.getStatusMessage();
```

### getContent
---

**Params**  
None

**returns** 

*String* The HTTP response body as string. In most cases, this is serialized javascript.

**example**

```
var response = request.execute();
var content = response.getContent();
```