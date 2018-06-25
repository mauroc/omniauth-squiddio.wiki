## Overview
### Sample use cases
* Obtain list of boats within range of a POI, or another vessel
* Obtain full profile of a Vessel, including make and model, contact information, LOA, Draft, last reported position etc.
* Obtain the most recent position reports of a Vessel
* Obtain all sQuidd.io 

## Authentication
 
### Authenticated Requests
The sQuiddio API uses standard Oauth2 Tokens to authenticate certain requests, specifically:
* All POST, PATCH (PUT) and DELETE Requests
* GET Requests for Vessel and User objects

Tokens are associated with individual sQuidd.io Vessels and can be obtained in two ways:
* Manually, by logging into [squiddio](https://squidd.io) and visiting a boat profile page (in the Dashboard).
* Programmatically by third-party applications using the standard Oauth2 flow. You can use one of the API Clients below, or write your own Oauth2 process in your application. 

Tokens currently expire every 3 months. 

  
### Unauthenticated Requests
## Documentation
For a list of available endpoints, HTTP methods, parameters etc see: https://squidd.io/apps/v1/api/swagger_doc

For definitions of key terms see: https://github.com/mauroc/omniauth-squiddio/wiki/API-Definitions
## Testing
To test requests and responses use the interactive console at: https://squidd.io/api_docs
## Usage Limits
## API Clients
### Ruby Client
https://github.com/mauroc/omniauth-squiddio
### Node.js Client
https://github.com/mauroc/passport-squiddio