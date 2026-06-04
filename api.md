# APIs for a Pentester

## What is an API?

An **API (Application Programming Interface)** is a way for applications to communicate with each other.

Instead of a browser requesting HTML pages:

```
Browser --> Web Server --> HTML
```

An API usually returns data:

```json
{
  "username": "john",
  "email": "john@example.com"
}
```

Example:

```
GET /api/user/123
```

Response:

```json
{
  "id": 123,
  "name": "John"
}
```

As a pentester, your goal is:

> "Can I make API requests that the developers didn't expect?"

---

# Why Attackers Love APIs

Web pages often hide functionality.

APIs expose it directly.

Example:

Website:

```
View Profile
Edit Profile
Change Password
```

Behind the scenes:

```
GET  /api/profile
PUT  /api/profile
POST /api/change-password
```

Attackers don't care about buttons.

They care about endpoints.

---

# API Components

## Endpoint

An API URL.

Example:

```
https://site.com/api/users
```

or

```
/api/users
```

---

## Method

Tells server what action to perform.

### GET

Read data.

```
GET /api/users/1
```

---

### POST

Create data.

```
POST /api/users
```

---

### PUT

Update entire object.

```
PUT /api/users/1
```

---

### PATCH

Update partial object.

```
PATCH /api/users/1
```

---

### DELETE

Delete object.

```
DELETE /api/users/1
```

---

# Parameters

## Path Parameter

```
GET /api/users/123
```

User ID:

```
123
```

---

## Query Parameter

```
GET /api/users?id=123
```

Parameter:

```
id=123
```

---

## JSON Body

Request:

```json
{
  "username":"admin"
}
```

As a pentester:

**Everything inside JSON is input.**

Input means attack surface.

---

# Authentication in APIs

Very common.

## Session Cookie

```
Cookie: session=abc123
```

Browser automatically sends it.

---

## API Key

```
X-API-Key: abc123
```

---

## JWT

```
Authorization: Bearer eyJ...
```

Most common in modern APIs.

---

# Pentester Mindset

When you see:

```
GET /api/user/5
```

You should immediately think:

### Can I access:

```
/api/user/1
/api/user/2
/api/user/999
```

This is called:

## IDOR

**Insecure Direct Object Reference**

One of the most common API vulnerabilities.

Example:

```
GET /api/orders/123
```

Change to:

```
GET /api/orders/124
```

If another user's order appears:

**Critical vulnerability.**

---

# API Recon

First task:

## Find Endpoints

Look inside:

### Burp Suite

Proxy → HTTP History

Watch traffic.

Example:

```
/api/login
/api/profile
/api/admin
/api/orders
```

---

### JavaScript Files

Search:

```javascript
fetch("/api/users")
```

or

```javascript
axios.get("/api/profile")
```

Developers often expose hidden endpoints.

---

# Things to Test

## 1. Broken Authentication

Can you access endpoint without login?

Example:

```
GET /api/profile
```

Without cookie or token.

Should return:

```
401 Unauthorized
```

If data is returned:

Vulnerability.

---

## 2. Broken Authorization

Regular user accesses admin API.

Example:

```
GET /api/admin/users
```

Should fail.

If it works:

Privilege escalation.

---

## 3. IDOR

Most important API attack.

Example:

```
GET /api/account/1001
```

Change:

```
GET /api/account/1002
```

Check response.

---

## 4. Mass Assignment

Request:

```json
{
  "username":"john"
}
```

Try adding:

```json
{
  "username":"john",
  "role":"admin"
}
```

or

```json
{
  "isAdmin":true
}
```

Developers sometimes forget to filter fields.

---

## 5. Rate Limiting

Login API:

```
POST /api/login
```

Can you send:

```
1000 requests/minute
```

If yes:

Brute force risk.

---

## 6. Excessive Data Exposure

Request:

```
GET /api/profile
```

Response:

```json
{
  "username":"john",
  "email":"john@example.com",
  "passwordHash":"...",
  "internalRole":"admin"
}
```

Sensitive fields should not be exposed.

---

## 7. HTTP Method Abuse

Endpoint:

```
GET /api/user/1
```

Try:

```
POST
PUT
PATCH
DELETE
OPTIONS
```

Sometimes unexpected methods work.

---

## 8. Parameter Tampering

Original:

```json
{
  "amount":100
}
```

Try:

```json
{
  "amount":1
}
```

or

```json
{
  "amount":-100
}
```

or

```json
{
  "amount":999999
}
```

Never trust client input.

---

## 9. JWT Testing

Look for:

```
Authorization: Bearer xxx
```

Questions:

* Can token be modified?
* Does server verify signature?
* Does role exist inside token?

Example:

```json
{
  "role":"user"
}
```

Try changing to:

```json
{
  "role":"admin"
}
```

Only in authorized lab environments.

---

# API Documentation

Developers often leave:

```
/swagger
/swagger-ui
/api-docs
/openapi.json
```

These are gold mines.

They reveal:

* Endpoints
* Parameters
* Methods
* Authentication

Attackers love finding them.

---

# API Pentesting Workflow

### Step 1

Intercept traffic in Burp.

### Step 2

Map endpoints.

### Step 3

Identify authentication method.

### Step 4

Test authorization.

### Step 5

Test IDOR.

### Step 6

Test parameter manipulation.

### Step 7

Test rate limiting.

### Step 8

Look for hidden endpoints.

### Step 9

Check sensitive data exposure.

### Step 10

Document findings.

---

# The Most Important Things to Remember

If you remember only 5 things about APIs as a pentester:

1. **Every endpoint is an attack surface.**
2. **Every parameter is untrusted input.**
3. **Always test authorization separately from authentication.**
4. **IDOR is one of the most common API vulnerabilities.**
5. **Burp Suite is your primary tool for API testing.**

A skilled API pentester spends more time understanding how data flows between endpoints than running automated scanners. Understanding the business logic usually finds more vulnerabilities than tools do.
