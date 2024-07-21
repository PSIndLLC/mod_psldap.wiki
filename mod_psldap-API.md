mod_psldap consumes and generates XML following a limited form of the [DSML schema specification](https://en.wikipedia.org/wiki/Directory_Services_Markup_Language) processing HTTP requests for the request types and returning DSML structured responses as the response data.

* This limited implementation supports the searchRequest, modifyRequest, addRequest, delRequest, compareRequest, and modDNRequest request types
* Several additional custom request types are also supported to include: 
  * passwordChangeRequest - changes the password of the requesting user
  * registerRequest - creates a user record under a restricted base DN in the connected directory
  * presentRequest - returns the data in a specific attribute of a requested DN ( useful to present images )
