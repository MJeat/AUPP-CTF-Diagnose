```
ctfuser@ctfserver:/opt/stacks/CTFd-dev$ dig 6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com 

; <<>> DiG 9.18.39-0ubuntu0.24.04.5-Ubuntu <<>> 6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 7137
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 5e0a506a8dc375c5 (echoed)
;; QUESTION SECTION:
;6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com. IN        A

;; ANSWER SECTION:
6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com. 300 IN A 104.21.35.113
6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com. 300 IN A 172.67.218.231

;; Query time: 155 msec
;; SERVER: ::1#53(::1) (UDP)
;; WHEN: Mon Jul 20 09:01:02 +07 2026
;; MSG SIZE  rcvd: 274

ctfuser@ctfserver:/opt/stacks/CTFd-dev$ nslookup 6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com
Server:         ::1
Address:        ::1#53

Name:   6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com
Address: 104.21.35.113
Name:   6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com
Address: 172.67.218.231
Name:   6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com
Address: 2606:4700:3037::ac43:dae7
Name:   6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com
Address: 2606:4700:3033::6815:2371

ctfuser@ctfserver:/opt/stacks/CTFd-dev$ openssl s_client \
-connect 6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com:443 \
-servername 6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com 
CONNECTED(00000003)
40076448A2790000:error:0A000410:SSL routines:ssl3_read_bytes:sslv3 alert handshake failure:../ssl/record/rec_layer_s3.c:1599:SSL alert number 40
---
no peer certificate available
---
No client certificate CA names sent
---
SSL handshake has read 7 bytes and written 369 bytes
Verification: OK
---
New, (NONE), Cipher is (NONE)
Secure Renegotiation IS NOT supported
Compression: NONE
Expansion: NONE
No ALPN negotiated
Early data was not sent
Verify return code: 0 (ok)
---
```

## New container, but same issue

```
ctfuser@ctfserver:/opt/stacks/CTFd-dev/ctfd_source/CTFd/conf/frp$ curl -Iv https://6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com
* Host 6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com:443 was resolved.
* IPv6: 2606:4700:3037::ac43:dae7, 2606:4700:3033::6815:2371
* IPv4: 172.67.218.231, 104.21.35.113
*   Trying 172.67.218.231:443...
* Connected to 6e27f0fc-0f6f-42dd-b4a2-19fa718760e9.ctf-challenges.auppstaging.com (172.67.218.231) port 443
* ALPN: curl offers h2,http/1.1
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
*  CAfile: /etc/ssl/certs/ca-certificates.crt
*  CApath: /etc/ssl/certs
* TLSv1.3 (IN), TLS alert, handshake failure (552):
* OpenSSL/3.0.13: error:0A000410:SSL routines::sslv3 alert handshake failure
* Closing connection
curl: (35) OpenSSL/3.0.13: error:0A000410:SSL routines::sslv3 alert handshake failure
```


