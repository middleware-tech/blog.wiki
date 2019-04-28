## servers
### Name-based virtual servers

Nginx tests only the request’s header field “Host” to determine which server the request should be routed to. If its value does not match any server name, or the request does not contain this header field at all, then nginx will route the request to the default server for this port. In the configuration above, the default server is the first one — which is nginx’s standard default behaviour. It can also be set explicitly which server should be default, with the default_server parameter in the listen directive:
> server {  
>     &ensp;listen      80 **_default_server_**;  
>     &ensp;server_name example.net www.example.net;  
>     &ensp;...  
> }  

_Note that the default server is a property of the listen port and not of the server name. More about this later._

### How to prevent processing requests with undefined server names

If requests without the “Host” header field should not be allowed, a server that just drops the requests can be defined:
> server {  
>     &ensp;listen      80;  
>     &ensp;server_name "";  
>     &ensp;return      444;  
> }  

Here, the server name is set to an empty string that will match requests without the “Host” header field, and a special nginx’s non-standard code 444 is returned that closes the connection.

### Mixed name-based and IP-based virtual servers

Let’s look at a more complex configuration where some virtual servers listen on different addresses:
> server {  
>     &ensp;listen      192.168.1.1:80;  
>     &ensp;server_name example.org www.example.org;  
>     &ensp;...  
> }  

> server {  
>     &ensp;listen      192.168.1.1:80;  
>     &ensp;server_name example.net www.example.net;  
>     &ensp;...  
> }  

> server {  
>     &ensp;listen      192.168.1.2:80;  
>     &ensp;server_name example.com www.example.com;  
>     &ensp;...  
> }   

In this configuration, nginx first tests the IP address and port of the request against the listen directives of the server blocks. It then tests the “Host” header field of the request against the server_name entries of the server blocks that matched the IP address and port. If the server name is not found, the request will be processed by the default server. For example, a request for www.example.com received on the 192.168.1.1:80 port will be handled by the default server of the 192.168.1.1:80 port, i.e., by the first server, since there is no www.example.com defined for this port.

As already stated, a default server is a property of the listen port, and different default servers may be defined for different ports:
> server {  
>     &ensp;listen      192.168.1.1:80;  
>     &ensp;server_name example.org www.example.org;  
>     &ensp;...  
> }  

> server {  
>     &ensp;listen      192.168.1.1:80 default_server;  
>     &ensp;server_name example.net www.example.net;  
>     &ensp;...  
> }  

> server {  
>     &ensp;listen      192.168.1.2:80 default_server;  
>     &ensp;server_name example.com www.example.com;  
>     &ensp;...  
> }  

## location
Now let’s look at how nginx chooses a location to process a request for a typical, simple PHP site:

> server {  
> &ensp;listen      80;  
> &ensp;server_name example.org www.example.org;  
> &ensp;root        /data/www;  
> &ensp;location / {  
> &ensp;&ensp;    index   index.html index.php;  
> &ensp;}  
> &ensp;location ~* \.(gif|jpg|png)$ {  
> &ensp;&ensp;expires 30d;  
> &ensp;}  
> &ensp;location ~ \.php$ {  
> &ensp;&ensp;fastcgi_pass  localhost:9000;  
> &ensp;&ensp;fastcgi_param SCRIPT_FILENAME  
> &ensp;&ensp;$document_root$fastcgi_script_name;  
> &ensp;&ensp;include       fastcgi_params;  
> &ensp;}  
> }   

Nginx first searches for the most specific prefix location given by literal strings regardless of the listed order. In the configuration above the only prefix location is “/” and since it matches any request it will be used as a last resort. Then nginx checks locations given by regular expression in the order listed in the configuration file. The first matching expression stops the search and nginx will use this location. If no regular expression matches a request, then nginx uses the most specific prefix location found earlier.

_Note that locations of all types test only a URI part of request line without arguments. This is done because arguments in the query string may be given in several ways._

Now let’s look at how requests would be processed in the configuration above:

* A request `/logo.gif` is matched by the prefix location “/” first and then by the regular expression `\.(gif|jpg|png)$`, therefore, it is handled by the latter location. Using the directive `root /data/www` the request is mapped to the file `/data/www/logo.gif`, and the file is sent to the client.
* A request `/index.php` is also matched by the prefix location “/” first and then by the regular expression `\.(php)$`. Therefore, it is handled by the latter location and the request is passed to a FastCGI server listening on localhost:9000. The fastcgi_param directive sets the FastCGI parameter SCRIPT_FILENAME to `/data/www/index.php`, and the FastCGI server executes the file. The variable $document_root is equal to the value of the root directive and the variable $fastcgi_script_name is equal to the request URI, i.e. `/index.php`.
* A request `/about.html` is matched by the prefix location “/” only, therefore, it is handled in this location. Using the directive `root /data/www` the request is mapped to the file `/data/www/about.html`, and the file is sent to the client.
* Handling a request “/” is more complex. It is matched by the prefix location “/” only, therefore, it is handled by this location. Then the index directive tests for the existence of index files according to its parameters and the `root /data/www` directive. If the file `/data/www/index.html` does not exist, and the file `/data/www/index.php` exists, then the directive does an internal redirect to `/index.php`, and nginx searches the locations again as if the request had been sent by a client. As we saw before, the redirected request will eventually be handled by the FastCGI server.