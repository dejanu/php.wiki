## Supergobals  
-Are built in variables that are always available in all scopes, so there is no need to use 'global $variable' [superglobal](http://php.net/manual/en/language.variables.superglobals.php);    

* $GLOBALS  
* $_SERVER  
* $_GET  
* $_POST  
* $_FILES  
* $_COOKIE  
* $_SESSION  
* $_REQUEST   
* $_ENV  

**$_SERVER** = is an array containing information such as headers, paths, and script locations. The entries in this array are created by the web server.  
`var_dump ($_SERVER);`   

 **$_POST and $_GET** = allow to pass information and use it later on.   

GET = retrieves resources from the server, it can be used to send parameters to the requested resource in the URL query string. Get request it is cacheble by the server (same request for the same resource by the same client). (ReadMethod)

POST = used to perform actions (resource creation request) , the request parameters can be sent in both in URL and in the body of the message. (Resend or Leave Page - browsers do not reissue POST request)(WriteMethod) . Cannot be repeated safely so it is not idempotent