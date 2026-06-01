# HTTP for a Pentester

HTTP is the language that a browser and a web server use to communicate. As a pentester, almost every web vulnerability starts with understanding and manipulating HTTP requests and responses.

## 1. Basic HTTP Request

```http
GET /profile?id=10 HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Cookie: session=abc123

```

### Breakdown

| Part           | Purpose             |
| -------------- | ------------------- |
| GET            | HTTP Method         |
| /profile?id=10 | Path + Parameters   |
| HTTP/1.1       | Protocol Version    |
| Host           | Target Domain       |
| User-Agent     | Browser Information |
| Cookie         | Session Information |

A pentester asks:

* Can I change `id=10` to `id=11`?
* Can I remove cookies?
* Can I add headers?
* Can I send unexpected data?

---

# 2. HTTP Methods

## GET

Retrieve data.

```http
GET /user?id=1 HTTP/1.1
```

### Pentester checks

* IDOR
* Information disclosure
* Parameter manipulation

---

## POST

Send data.

```http
POST /login HTTP/1.1

username=admin&password=test
```

### Pentester checks

* Authentication bypass
* SQL Injection
* Command Injection
* Weak validation

---

## PUT

Update resources.

```http
PUT /api/user/1
```

### Pentester checks

* Unauthorized modification
* File upload issues

---

## DELETE

Delete resources.

```http
DELETE /api/user/1
```

### Pentester checks

* Missing authorization

---

# 3. URL Structure

Example:

```text
https://example.com/admin/users?id=5
```

| Component | Value        |
| --------- | ------------ |
| Scheme    | https        |
| Host      | example.com  |
| Path      | /admin/users |
| Parameter | id=5         |

### Pentester mindset

```text
?id=5
?id=6
?id=7
?id='
?id=5 OR 1=1
```

Testing for:

* IDOR
* SQLi
* Access Control

---

# 4. Important Headers

## Host

```http
Host: example.com
```

Testing:

```http
Host: attacker.com
```

Possible:

* Host Header Injection
* Password Reset Poisoning

---

## Cookie

```http
Cookie: session=abc123
```

Testing:

* Session fixation
* Session hijacking
* Privilege escalation

---

## Authorization

```http
Authorization: Bearer token
```

Testing:

* JWT flaws
* Broken access control

---

## Referer

```http
Referer: https://google.com
```

Testing:

* Referer-based access controls

---

## Origin

```http
Origin: https://evil.com
```

Testing:

* CORS misconfiguration

---

# 5. HTTP Response

Example:

```http
HTTP/1.1 200 OK

Content-Type: text/html
Set-Cookie: session=abc123
```

---

## Status Codes

### 200

Success

```http
HTTP/1.1 200 OK
```

---

### 301/302

Redirect

```http
HTTP/1.1 302 Found
Location: /login
```

Pentester checks:

* Open Redirect

---

### 401

Not authenticated

```http
HTTP/1.1 401 Unauthorized
```

---

### 403

Authenticated but forbidden

```http
HTTP/1.1 403 Forbidden
```

Pentester tries bypasses:

```http
X-Forwarded-For: 127.0.0.1
```

or

```text
/admin
/admin/
/admin..
```

---

### 404

Not found

Useful for:

* Content discovery
* Enumeration

---

### 500

Internal Server Error

Very valuable.

May reveal:

* SQL queries
* Stack traces
* Source code paths

---

# 6. Cookies

Example:

```http
Set-Cookie: session=abc123
```

Security flags:

```http
Set-Cookie: session=abc123;
HttpOnly;
Secure;
SameSite=Strict
```

### Pentester checks

Missing:

* HttpOnly
* Secure
* SameSite

Can lead to:

* XSS session theft
* CSRF

---

# 7. Authentication Flow

Normal Login:

```http
POST /login

username=admin
password=test
```

Server returns:

```http
Set-Cookie: session=xyz
```

Then:

```http
GET /dashboard
Cookie: session=xyz
```

### Pentester questions

* Can I reuse another user's cookie?
* Can I predict session IDs?
* Can I access resources without a cookie?

---

# 8. Typical Burp Suite Workflow

1. Intercept request.
2. Send to Repeater.
3. Modify parameters.
4. Observe response.
5. Look for:

   * Different status codes
   * Different content lengths
   * Error messages
   * Sensitive data

---

# 9. Real Pentester Example

Original request:

```http
GET /api/user/1001 HTTP/1.1
Cookie: session=userA
```

Response:

```json
{
  "name":"John"
}
```

Change:

```http
GET /api/user/1002 HTTP/1.1
Cookie: session=userA
```

If another user's data appears:

```json
{
  "name":"Admin"
}
```

This is an **IDOR (Insecure Direct Object Reference)** vulnerability.

---

# What You Must Master First

Before learning SQLi, XSS, SSRF, or authentication attacks, become comfortable reading raw HTTP requests and responses:

1. Methods (GET, POST, PUT, DELETE)
2. Headers
3. Cookies
4. Parameters
5. Status codes
6. Sessions
7. Authentication flows
8. Burp Suite Repeater

A strong web pentester can often identify vulnerabilities just by carefully reading HTTP traffic and asking: **"What happens if I change this value?"**
