(The correct title of this page is *timelog-core on Link-Local IPv6* but GitHub strips the dashes.)

In curl, mDNS and Link-Local IPv6 do not work together, at least not for me, so here's what I do to connect over IPv6 with curl. (Had Link-Local IPv6 worked with mDNS in curl, I could've instead just said `curl -v6 http://triforce.local:8000/timelog/`.)

`curl -vg http://[fe80::20f:b0ff:fe78:69f4%252]:8000/timelog/`
```
* Hostname was NOT found in DNS cache
*   Trying fe80::20f:b0ff:fe78:69f4...
* Connected to fe80::20f:b0ff:fe78:69f4 (fe80::20f:b0ff:fe78:69f4) port 8000 (#0)
> GET /timelog/ HTTP/1.1
> User-Agent: curl/7.35.0
> Host: [fe80::20f:b0ff:fe78:69f4]:8000
> Accept: */*
> 
< HTTP/1.1 302 FOUND
* Server nginx/1.6.2 is not blacklisted
< Server: nginx/1.6.2
< Date: Thu, 09 Jul 2015 18:36:06 GMT
< Content-Type: text/html; charset=utf-8
< Transfer-Encoding: chunked
< Connection: keep-alive
< X-Frame-Options: SAMEORIGIN
< Vary: Cookie
< Location: http://[fe80::20f:b0ff:fe78:69f4]:8000/timelog/login/?next=/timelog/
< 
* Connection #0 to host fe80::20f:b0ff:fe78:69f4 left intact
```

Replace `fe80::20f:b0ff:fe78:69f4` with the correct IPv6 address and `252` in `%252` with the index of the interface. I actually don't know how to find the correct index -- I just started with `%251` and then tried `%250` and then `%252`. Ref.: http://curl.haxx.se/mail/archive-2012-01/0046.html