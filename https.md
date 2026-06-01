## HTTPS — From a Pentester's Perspective

### What is HTTPS?

HTTPS = **HTTP + TLS (SSL)**

HTTP sends data in plain text.

HTTPS encrypts the communication between:

* Client (browser)
* Server (website)

Without HTTPS:

```http
GET /login HTTP/1.1
Host: example.com

username=admin&password=123456
```

Anyone on the network can read it.

With HTTPS:

* Data is encrypted.
* Attackers cannot directly see usernames, passwords, cookies, API keys, etc.

---

## What Happens When You Visit an HTTPS Website?

### 1. DNS Resolution

Browser finds the IP address.

```text
google.com → 142.250.x.x
```

---

### 2. TLS Handshake

Browser and server establish a secure connection.

During this process:

* TLS version is selected
* Encryption algorithm is selected
* Certificate is verified
* Session keys are generated

---

### 3. Encrypted HTTP Communication

After the handshake:

```http
GET /profile
Cookie: session=abc123
```

is encrypted before leaving the browser.

---

# What Can a Pentester Still See?

Even when HTTPS is used:

### Visible

* Target IP address
* Domain name (often via SNI)
* Port (usually 443)
* Packet sizes
* Timing information

### Hidden

* URLs after the domain
* Cookies
* Request body
* Passwords
* API tokens
* Response content

---

# Important HTTPS Components

## TLS

Transport Layer Security.

Current secure versions:

* TLS 1.2
* TLS 1.3

Old versions:

* SSL 2.0
* SSL 3.0
* TLS 1.0
* TLS 1.1

These are considered insecure.

---

## Certificate

Digital identity of a website.

Example:

```text
Issued To: google.com
Issued By: Google Trust Services
```

Certificate proves:

```text
You are really talking to google.com
```

and not an attacker.

---

# Pentester Checklist for HTTPS

## 1. Check TLS Versions

Weak:

```text
SSLv2
SSLv3
TLS 1.0
TLS 1.1
```

Tools:

```bash
nmap --script ssl-enum-ciphers <ip>
```

---

## 2. Check Certificate Problems

Look for:

* Expired certificate
* Self-signed certificate
* Wrong hostname
* Weak signature algorithms

---

## 3. Check Weak Ciphers

Weak examples:

```text
RC4
DES
3DES
NULL
EXPORT
```

Strong examples:

```text
AES-GCM
CHACHA20-POLY1305
```

---

## 4. Check HSTS

HSTS forces HTTPS.

Header:

```http
Strict-Transport-Security:
max-age=31536000
```

Without HSTS:

* SSL stripping attacks become easier.

---

## 5. Mixed Content

HTTPS page loading HTTP resources.

Example:

```html
https://site.com

<script src="http://evil.com/a.js">
```

This weakens security.

---

# Common HTTPS Attacks Pentesters Study

## SSL Stripping

Victim:

```text
https://site.com
```

Attacker downgrades:

```text
http://site.com
```

Victim unknowingly sends data unencrypted.

---

## Man-In-The-Middle (MITM)

Attacker positions between:

```text
Victim ↔ Attacker ↔ Server
```

Modern HTTPS makes this difficult unless:

* User accepts a fake certificate
* Device is already compromised

---

## Certificate Spoofing

Fake certificate used to impersonate a website.

Modern browsers usually block it.

---

# Burp Suite and HTTPS

A pentester often intercepts HTTPS traffic using:

Burp Suite

Burp works by:

1. Installing Burp's CA certificate.
2. Browser trusts Burp.
3. Burp decrypts and re-encrypts traffic.

Flow:

```text
Browser
   ↓
Burp Suite
   ↓
Target Website
```

This allows inspection of:

* Requests
* Responses
* Cookies
* Tokens
* API calls

---

# Interview-Level Summary

HTTPS security depends on:

1. TLS version
2. Certificate validity
3. Cipher strength
4. HSTS configuration
5. Proper implementation

As a web pentester, you generally do **not attack the encryption itself**. You look for:

* Misconfigurations
* Weak TLS settings
* Missing HSTS
* Mixed content
* Exposed cookies
* Application-layer vulnerabilities that exist even over HTTPS


