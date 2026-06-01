When a pentester looks at HTTP request headers, the question is not:

> "What does this header do?"

The question is:

> "Can I manipulate this header to reveal information, bypass security controls, or trigger unintended behavior?"

---

# 1. Host Header

Example:

```http
Host: example.com
```

### Normal Purpose

Tells the server which website you want.

### Pentester Thinking

Can changing it cause:

* Password reset poisoning?
* Cache poisoning?
* SSRF?
* Virtual host discovery?

Try:

```http
Host: attacker.com
```

or

```http
Host: internal.example.local
```

Look for:

* Different responses
* Redirect changes
* Email links containing your host

---

# 2. Cookie Header

Example:

```http
Cookie: session=abc123
```

### Pentester Thinking

Can I:

* Modify values?
* Guess values?
* Reuse another user's cookie?
* Escalate privileges?

Examples:

```http
Cookie: role=user
```

Change to:

```http
Cookie: role=admin
```

Not common today, but still worth checking.

---

# 3. Authorization Header

Example:

```http
Authorization: Bearer eyJ...
```

### Pentester Thinking

Questions:

* Is token predictable?
* Is JWT vulnerable?
* Can I use another user's token?
* Is authorization checked correctly?

Very important for API testing.

---

# 4. Origin Header

Example:

```http
Origin: https://example.com
```

### Pentester Thinking

Used heavily in CORS testing.

Try:

```http
Origin: https://evil.com
```

Then inspect response:

```http
Access-Control-Allow-Origin: *
```

or

```http
Access-Control-Allow-Origin: https://evil.com
```

May indicate a CORS issue.

---

# 5. Referer Header

Example:

```http
Referer: https://example.com/profile
```

### Pentester Thinking

Some applications trust Referer.

Try removing it:

```http
Referer:
```

Or modifying it:

```http
Referer: https://evil.com
```

Sometimes access controls fail.

---

# 6. User-Agent

Example:

```http
User-Agent: Firefox
```

### Pentester Thinking

Can different User-Agents reveal:

* Admin interfaces?
* Mobile endpoints?
* Debug pages?

Try:

```http
User-Agent: Googlebot
```

or

```http
User-Agent: curl
```

or

```http
User-Agent: Burp
```

Compare responses.

---

# 7. X-Forwarded-For

One of the most important headers.

Example:

```http
X-Forwarded-For: 127.0.0.1
```

### Normal Purpose

Proxy tells server original client IP.

### Pentester Thinking

Can I spoof my IP?

Try:

```http
X-Forwarded-For: 127.0.0.1
```

```http
X-Forwarded-For: localhost
```

```http
X-Forwarded-For: 10.0.0.1
```

Sometimes internal-only functionality becomes accessible.

---

# 8. X-Real-IP

Example:

```http
X-Real-IP: 127.0.0.1
```

Same idea as X-Forwarded-For.

Check for:

* IP restrictions bypass
* Admin panel access

---

# 9. Content-Type

Example:

```http
Content-Type: application/json
```

### Pentester Thinking

Can changing content type confuse backend?

Try:

```http
application/json
```

↓

```http
application/x-www-form-urlencoded
```

↓

```http
text/plain
```

Sometimes validation breaks.

---

# 10. Content-Length

Example:

```http
Content-Length: 50
```

### Pentester Thinking

Advanced topic:

Different parsing by:

* Front-end proxy
* Backend server

Can lead to:

### Request Smuggling

One of the highest-impact web vulnerabilities.

Learn later after mastering basics.

---

# 11. Accept Header

Example:

```http
Accept: application/json
```

Try:

```http
Accept: text/html
```

Sometimes hidden endpoints appear.

---

# 12. Sec-Fetch-* Headers

Example:

```http
Sec-Fetch-Site: cross-site
```

### Pentester Thinking

Mostly browser security metadata.

Questions:

* Does application rely on these?
* Can requests work without them?

Usually low priority.

---

# Real Pentester Workflow

Suppose you intercept:

```http
GET /api/user/profile HTTP/2

Host: app.com
Cookie: session=123
Origin: https://app.com
```

You ask:

### Authentication

* Remove cookie
* Change cookie
* Use another user's cookie

### Authorization

* Change user ID
* Access another profile

### Header Manipulation

* Modify Host
* Modify Origin
* Modify Referer
* Add X-Forwarded-For

### Content-Type

* Change request format

### Response Analysis

* New data?
* Different errors?
* Different status codes?

---

# Headers Every Beginner Pentester Must Master

Priority order:

1. Host
2. Cookie
3. Authorization
4. Origin
5. Referer
6. X-Forwarded-For
7. X-Real-IP
8. Content-Type
9. Content-Length
10. User-Agent



