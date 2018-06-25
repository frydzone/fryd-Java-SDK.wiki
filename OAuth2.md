# Workflow
## Registration of a fryd Spot (an external application)
To connect to the fryd AP, first you have to register the application at fryd. You need the following information:
* Application-name
* An icon for the application (OPTIONAL)
* The URL the the application homepage
* A short description of the application
* A link to the privacy policies of the application
* A redirect URL

All these things must be given, if you want to become a [[developer | How to become a developer? ]] and to create an [[API connection | Create API Connection]]. fryd generates a ''client_id'' and a ''client_secret''.

## Social Login to Authorization Code
Fryd can be used to handle the user authorization and an responds an authorization code if the login was successful.
The following parameter are needed for the authorization:
* **client_id**
* **redirect_url**
* **state** Parameter is optional.<br>

_Example_:<br>
https://api.fryd.zone/auth/login?client_id=29352735982374239857&redirect_uri=https://sampleApp.com/callback_login&state=xcoivjuywk

_Example response after successful login_:<br>
https://sampleApp.com/callback_login?code=g0ZGZmNjVmOWI&state=xcoivjuywk

## Authorization Request to Authorization Code
The user makes an authorization request over the external application, which should be implemented as a link.
The following parameter are needed for the authorization:
* **client_id**
* **redirect_url**
* **response_type** must be _code_
* **state** Parameter is optional.<br>

_Example_:<br>
https://api.fryd.zone/auth?response_type=code&client_id=29352735982374239857&redirect_uri=https://sampleApp.com/callback&state=xcoivjuywk

The user should be getting to a popup window of fryd, where he must login with his fryd account. After that he sees which rights and information the external application want to have/know from fryd about the user. The user can then decide if he accepts or declines. If he accepts than fryd sends an authorization code using the applications redirect URL.

_Example response_:<br>
https://sampleApp.com/callback?code=g0ZGZmNjVmOWI&state=xcoivjuywk

## Authorization Code to Access Token
To get an access and a refresh token with the authorization code, the external application need to do a POST request to the fryd OAuth2 Service Endpoint.
The following parameter are needed:
* **grant_type**: REQUIRED. Should be "authorization_code".
* **code**: REQUIRED. Should be the  ''Authorization Code''.
* **redirect_uri**: REQUIRED.
* **client_id**: REQUIRED.
* **client_secret**: REQUIRED.
* **state**: OPTIONAL.

_Example_:<br>

***

POST /auth/token HTTP/1.1<br>
Host: api.fryd.zone<br>
<br>
grant_type=authorization_code<br>
&code=xxxxxxxxxxx<br>
&redirect_uri=https://sampleApp.com/redirect<br>
&client_id=xxxxxxxxxx<br>
&client_secret=xxxxxxxxxx<br>
&state=12345678<br>

***

Fryd generates an access token and a refresh token if everything is correct. The access token is valid for **7 day**, the refresh token **14**. Also the refresh token can be used only once. <br/>
_Example response_:<br>

***

HTTP/1.1 200 OK<br>
Content-Type: application/json;charset=utf-8<br>
Cache-Control: no-store<br>
Pragma: no-cache<br>
<br>
{<br>
  "access_token":"MTQ0NjJkZmQ5OTM2NDE1ZTZjNGZmZjI3",<br>
  "token_type":"bearer",<br>
  "expires_in":86400,<br>
  "refresh_token":"IwOGYzYTlmM2YxOTQ5MGE3YmNmMDFkNTVk",<br>
  "scope":"info+check",<br>
  "state":"12345678"<br>
}<br>

***

## Refresh Token to Access Token
The exchange work similar to the authorization code exchange. With a POST request to the fryd OAuth2 Service Endpoint with the same parameters. Only instead to _code_ as "grant_type" use _refresh_token_.<br>
_Example_:<br>

***

POST /auth/token HTTP/1.1<br>
Host: api.fryd.zone<br>
<br>
grant_type=refresh_token<br>
&refresh_token=xxxxxxxxxxx<br>
&client_id=xxxxxxxxxx<br>
&client_secret=xxxxxxxxxx<br>
&state=12345678<br>

***

## Client Credentials to Access Token
The exchange work similar to the authorization code exchange with an POST request to the fryd OAuth2 Service Endpoint. But the application identifies itself by its client credentials and the "grant_type" is _client_credentials_. The access token that fryd sends in this workflow back can only be used to get information about the application itself. **Not** for getting any kind of user information or for tracking any trophies.<br/>
_Example_:<br>
 
***

POST /auth/token HTTP/1.1<br>
Host: api.fryd.zone<br>
<br>
grant_type=client_credentials<br>
&client_id=xxxxxxxxxx<br>
&client_secret=xxxxxxxxxx<br>
&state=12345678<br>

***