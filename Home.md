**Welcome to the Grabbit-installation-problems....Please-help-me-out wiki!**

**Can you please give a brief description how to run this Grabbit tool in AEM 5.6? I am briefing the steps which i have done and faced the problem.**
**a) First I have installed Fragment Bundle through package manager**
**b)Then tried to install the protocol buffer but failed because don't know how to install in Linux 2.6**
**c)Then run the grabbit.sh using the json file but found the below error.**

[cqtier5admin@fccvml216 grabbit-3.0.5]$ ./grabbit.sh
Enter Client [http(s)://server:port] to initiate Grabbit request
http://localhost:4502

Client Username :
admin

Client Password :
admin

Enter path to your Grabbit Configuration file
/CQt5/author/crx-quickstart/Grabbit/config.json
* About to connect() to localhost port 4502 (#0)
*   Trying 10.3.7.219... connected
* Connected to localhost (10.3.7.219) port 4502 (#0)
* Server auth using Basic with user 'admin'
> PUT /grabbit/job HTTP/1.1
> Authorization: Basic YWRtaW46aW9zVDFAMjAxNA==
> User-Agent: curl/7.19.7 (x86_64-redhat-linux-gnu) libcurl/7.19.7 NSS/3.16.2.3 Basic ECC zlib/1.2.3 libidn/1.18 libssh2/1.4.2
> Host: localhost:4502
> Accept: */*
> Content-Type: application/json
> Content-Length: 409
>
} [data not shown]
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0   409      0    407 --:--:--  0:00:01 --:--:--     0< HTTP/1.1 405 Method Not Allowed
< Connection: Close
< Server: Day-Servlet-Engine/4.1.42
< Content-Type: text/html;charset=utf-8
< Date: Wed, 23 Dec 2015 20:18:32 GMT
< Transfer-Encoding: chunked
<
{ [data not shown]
  0    16    0    16    0   409      8    208 --:--:--  0:00:01 --:--:--     0* _Closing connection_ #0

: command not found29:
~~~~~~~~~~~Jobs kicked off ~~~~~~~~~~~~~

~~~~~Client configuration : http://t1-author.fcc.ca:4502 admin iosT1@2014 Config: /CQt5/author/crx-quickstart/Grabbit/config.json~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Enter Job Id or "all" to get job status or enter 'q' to quit: all




Can anyone help me out from this???