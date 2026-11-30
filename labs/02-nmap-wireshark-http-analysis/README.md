# Lab 02: HTTP Traffic and Exposed Credentials

## Goal

Capture plain HTTP traffic to a vulnerable web application and see what someone watching the network can read, including a login password.

## Setup

* **Attacker:** Kali Linux, 192.168.56.101
* **Target:** Metasploitable 2, 192.168.56.102, which hosts DVWA (Damn Vulnerable Web Application) and TWiki
* **Network:** VirtualBox host only
* **Tools:** Wireshark, Firefox, DVWA

## 1. Generate traffic

I opened `http://192.168.56.102` in Firefox and then:

* visited the home page
* opened `/twiki/`
* opened `/twiki/readme.txt`
* logged in to DVWA

## 2. Capture

Wireshark captured on `eth1` with no capture filter. I used the display filter `http` to show only HTTP packets.

![HTTP traffic capture](Screenshots/http-traffic-capture-new.png)

## 3. Request and response

The browser asks for the home page:

```
GET / HTTP/1.1
```

![HTTP GET request](Screenshots/http-get-request.png)

Useful headers in the request:

* `Host: 192.168.56.102`
* `User-Agent`, which identifies Firefox
* `Accept: text/html`

The server answers:

```
HTTP/1.1 200 OK
```

![HTTP 200 response](Screenshots/http-success-response.png)

The response has `Content-Type: text/html` and the page's HTML. Everything, headers and body, is readable in Wireshark because nothing is encrypted.

## 4. Requests from one visit

The display filter `http.request` shows only the requests:

![HTTP request filter](Screenshots/http-request-filter.png)

* `/`
* `/favicon.ico`
* `/twiki/`
* `/twiki/readme.txt`

Opening a site causes several requests, not just one. Besides the page itself, the browser also asks for things like the favicon. Most of this traffic is ordinary HTML, text and images (`.gif`, `.ico`).

## 5. The login

When I logged in to DVWA, Wireshark captured this request:

```
POST /dvwa/login.php HTTP/1.1
```

![DVWA login page](Screenshots/http-password-loginpage.png)
![DVWA after login](Screenshots/http-password-frontpage.png)
![Credentials in the POST request](Screenshots/http-password-capture-1.png)
![Credentials in the POST request, detail](Screenshots/http-password-capture-2.png)

The username and password are in the body of the POST request in plain text:

* **Username:** admin
* **Password:** password

These are DVWA's default test credentials. Reading them did not need any attack on the application. It only needed a copy of the traffic.

### What someone on the network could do with this

Anyone who can see this traffic can:

* read the username and password and log in as that user
* copy the session cookie (`PHPSESSID`) and take over the session without knowing the password

In this lab the capture point could see the traffic directly. On a real switched network an attacker first needs to be on the path, for example on the same open WiFi or by using ARP spoofing to become a man in the middle. Once they are there, plain HTTP gives them everything.

## 6. Following the TCP stream

In Wireshark: right click a packet, then **Follow**, then **TCP Stream**.

![Follow TCP stream](Screenshots/http-follow-tcp-stream.png)

The stream view puts the whole conversation back together:

* the request headers
* the server's response
* the HTML of the page
* the session cookie (`PHPSESSID`)

This is the easiest way to read a full session, and it shows how much is exposed when the traffic is not encrypted.

## Normal and sensitive traffic

| Type | Example in this lab |
|---|---|
| Normal | Requests for HTML pages, text files and images |
| Sensitive | The POST request with the username and password, and the session cookie |
| The problem | Both are sent in plain text over HTTP |

## Link to Lab 01

Lab 01 looked at the TCP handshake itself. This lab looks at what travels inside that TCP connection once it is open, here HTTP.

## How to fix it

* Serve the site only over **HTTPS** so the traffic is encrypted with TLS.
* Turn on **HSTS** (HTTP Strict Transport Security) so browsers refuse to fall back to plain HTTP.
* Set the **`Secure`** flag on cookies so they are never sent over HTTP. **`HttpOnly`** also helps, because it stops JavaScript from reading the cookie.
* Never send passwords or other sensitive data over plain HTTP, also not on internal networks.

## What I learned

* Seeing my own test password in Wireshark made the risk of plain HTTP very concrete.
* No exploit was needed. Access to the traffic was enough.
* Follow TCP Stream is the quickest way to read a whole HTTP session.

## Note

This lab was done in an isolated lab network with DVWA, for learning only.
