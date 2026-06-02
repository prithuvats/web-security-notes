# Cookies for a Pentester

As a pentester, don't think of cookies as a browser feature. Think of them as **authentication tokens, tracking data, and attack surfaces**.

## What is a Cookie?

A cookie is a small piece of data sent by the server and stored in the browser.

Example:

```http
Set-Cookie: sessionid=abc123xyz
```

Browser stores it and automatically sends it with future requests:

```http
GET /profile HTTP/1.1
Host: example.com
Cookie: sessionid=abc123xyz
```

The server uses the cookie to identify the user.

---

# Why Cookies Matter to Pentesters

Most web applications use cookies for:

* Authentication
* Session management
* User preferences
* Tracking users
* CSRF protection

If you can steal, manipulate, or abuse cookies, you may gain access to user accounts.

---

# Common Cookie Types

## 1. Session Cookie

```http
sessionid=abc123xyz
```

Links requests to a logged-in user.

### Pentester Goal

Can you:

* Steal it?
* Predict it?
* Reuse it?

If yes → Account takeover.

---

## 2. Remember Me Cookie

Example:

```http
rememberme=user123
```

Used to keep users logged in.

### Pentester Checks

* Is it encrypted?
* Can it be modified?
* Can another user's ID be inserted?

---

## 3. Tracking Cookies

```http
visitorid=789456
```

Usually low risk but may reveal information.

---

# Important Cookie Attributes

## HttpOnly

```http
Set-Cookie: sessionid=abc123; HttpOnly
```

Prevents JavaScript from reading the cookie.

Without HttpOnly:

```javascript
document.cookie
```

can expose the session.

### Pentester View

If XSS exists and HttpOnly is missing:

```javascript
document.cookie
```

can steal session cookies.

---

## Secure

```http
Set-Cookie: sessionid=abc123; Secure
```

Cookie only travels over HTTPS.

### Pentester View

Without Secure:

* Cookie may be sent over HTTP.
* Can be sniffed on insecure networks.

---

## SameSite

```http
Set-Cookie: sessionid=abc123; SameSite=Strict
```

Helps prevent CSRF.

### Pentester View

Check if:

```http
SameSite=None
```

or missing entirely.

May make CSRF easier.

---

# Cookie Attacks

## 1. Session Hijacking

Victim logs in:

```http
sessionid=abc123
```

Attacker steals cookie.

Attacker sends:

```http
Cookie: sessionid=abc123
```

Server thinks attacker is victim.

### Result

Account takeover.

---

## 2. Session Fixation

Attacker forces victim to use a known session ID.

Example:

```
sessionid=hack123
```

Victim logs in.

Server does not generate a new session.

Attacker already knows:

```
sessionid=hack123
```

and can use it.

### Pentester Check

Does the session change after login?

---

## 3. Cookie Tampering

Suppose cookie contains:

```http
role=user
```

Try:

```http
role=admin
```

or

```http
userid=1
```

### Pentester Goal

See if privileges increase.

---

## 4. Weak JWT Cookies

Sometimes cookies contain JWTs.

Example:

```http
eyJhbGciOi...
```

### Pentester Checks

* Weak signature?
* No signature?
* Sensitive information exposed?
* Algorithm confusion?

---

# What to Look for in Burp Suite

When intercepting requests:

### Look at:

```http
Cookie:
```

Example:

```http
Cookie:
sessionid=abc123;
role=user;
theme=dark
```

Ask:

1. Which cookie identifies the user?
2. Which cookie controls privileges?
3. Can I modify it?
4. Is it encrypted?
5. Is it signed?
6. Does the server validate it?

---

# Pentester Workflow

### Step 1

Login.

### Step 2

Intercept request in Burp.

### Step 3

Identify cookies.

```http
Cookie:
sessionid=abc123
```

### Step 4

Send request to Repeater.

### Step 5

Modify cookies.

```http
role=admin
userid=1
```

### Step 6

Observe response.

---

# Red Flags

A pentester immediately notices:

* Session cookie without HttpOnly
* Session cookie without Secure
* Missing SameSite
* User IDs in cookies
* Roles in cookies
* Predictable session IDs
* Base64 encoded sensitive data
* JWT with weak configuration

---

# Interview Question

**What is the difference between a session and a cookie?**

**Cookie:** Stored in the browser.

Example:

```http
sessionid=abc123
```

**Session:** Stored on the server.

Example:

```text
sessionid=abc123
→ User: Mann
→ Role: User
→ Logged in: Yes
```

The cookie usually contains only the session identifier, while the actual session data is stored on the server.

For web pentesting, cookies are one of the first things you inspect in Burp Suite because they often control authentication and authorization.
Good question. Understanding **how developers set cookies** will make many web attacks much easier to understand.

# How a Cookie Is Created

Imagine a login page.

You enter:

```http
POST /login
username=mann
password=secret
```

The server verifies your credentials.

If login is successful, the server creates a session:

```text
Session ID: x7f92ab1
User: mann
Role: user
```

This session data is stored on the **server**.

Then the server sends:

```http
HTTP/1.1 200 OK
Set-Cookie: sessionid=x7f92ab1; HttpOnly; Secure
```

The browser receives this response and stores the cookie.

---

# What Happens Next?

When you visit another page:

```http
GET /profile
```

The browser automatically adds:

```http
Cookie: sessionid=x7f92ab1
```

The server looks up:

```text
sessionid=x7f92ab1
```

and finds:

```text
User: mann
Role: user
```

Now the server knows who you are.

---

# How Developers Set Cookies

## PHP

```php
setcookie(
    "username",
    "mann",
    time()+3600
);
```

Creates:

```http
Set-Cookie: username=mann
```

---

## Node.js (Express)

```javascript
res.cookie(
    "username",
    "mann"
);
```

Produces:

```http
Set-Cookie: username=mann
```

---

## Java

```java
Cookie cookie =
new Cookie("username", "mann");

response.addCookie(cookie);
```

---

# Secure Cookie Example

A good developer usually writes:

```javascript
res.cookie("sessionid", token, {
    httpOnly: true,
    secure: true,
    sameSite: "Strict"
});
```

Which becomes:

```http
Set-Cookie:
sessionid=abc123;
HttpOnly;
Secure;
SameSite=Strict
```

As a pentester, this is exactly what you look for.

---

# Pentester Question #1

## Can I Set My Own Cookie?

Yes.

In Burp Suite:

```http
Cookie:
role=user
```

can be changed to:

```http
Cookie:
role=admin
```

Then observe the response.

This is called **cookie tampering**.

---

# Pentester Question #2

## Can I Create a Cookie in the Browser?

Yes.

If HttpOnly is absent:

```javascript
document.cookie =
"role=admin";
```

The browser will create that cookie.

This is important during XSS testing.

---

# Pentester Question #3

## How Does the Browser Know Which Cookie Belongs to Which Site?

Suppose:

```http
Set-Cookie:
sessionid=123
Domain=example.com
```

The browser remembers:

```text
example.com
    sessionid=123
```

When visiting:

```text
example.com
```

the cookie is sent.

When visiting:

```text
google.com
```

it is NOT sent.

This prevents websites from reading each other's cookies.

---

# Pentester Question #4

## If the Hacker Doesn't Know the Secret, How Can They Use the Cookie?

Because most session cookies are just identifiers.

Example:

```http
Cookie:
sessionid=abc123
```

The attacker doesn't need to know:

* Password
* Session secret
* Session generation algorithm

They only need:

```http
sessionid=abc123
```

to impersonate the victim.

This is why cookie theft is dangerous.

---

# Pentester Question #5

## Can We Decode Session Cookies?

Sometimes.

Example:

```http
Cookie:
user=bWFubg==
```

This is Base64.

Decoding gives:

```text
mann
```

Not encryption.

Many beginners confuse encoding with encryption.

---

# Pentester Question #6

## Where Do I Look for Cookies in Burp?

### Response

```http
Set-Cookie:
sessionid=abc123
```

This tells you how the cookie is created.

### Request

```http
Cookie:
sessionid=abc123
```

This tells you how it is used.

A pentester should always inspect both.

---

# Real Pentester Mindset

Whenever you see:

```http
Set-Cookie:
```

ask:

1. What is this cookie used for?
2. Is it authentication related?
3. Is it predictable?
4. Is it encrypted?
5. Is it signed?
6. Can I modify it?
7. Does the server validate it?
8. Is HttpOnly present?
9. Is Secure present?
10. Is SameSite present?

These questions form the basis of many cookie-related findings in bug bounties and web penetration tests.
