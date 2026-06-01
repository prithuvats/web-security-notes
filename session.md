# Sessions from a Pentester's Perspective

A **session** is how a web application remembers who a user is after login.

Without sessions:

1. User logs in.
2. Server verifies credentials.
3. Server responds.
4. Next request arrives.
5. Server forgets who the user is.

HTTP is **stateless**, so sessions solve this problem.

---

# Normal Session Flow

### Step 1: Login Request

```http
POST /login HTTP/1.1

username=mann
password=secret123
```

---

### Step 2: Server Creates Session

Server generates:

```text
Session ID = a8f4b2d9e7c123
```

Stores it in a database:

| Session ID     | User |
| -------------- | ---- |
| a8f4b2d9e7c123 | mann |

---

### Step 3: Server Sends Cookie

```http
Set-Cookie: PHPSESSID=a8f4b2d9e7c123
```

Browser stores it.

---

### Step 4: Browser Sends Cookie Back

```http
GET /profile HTTP/1.1
Cookie: PHPSESSID=a8f4b2d9e7c123
```

Server checks session table and identifies the user.

---

# What Does a Pentester Look For?

A pentester asks:

> Can I steal, predict, manipulate, or abuse the session?

This is often more valuable than stealing passwords.

---

# 1. Session ID Disclosure

Sometimes session IDs appear in:

```http
https://site.com/profile?sessionid=12345
```

or

```html
<input value="sessionid=12345">
```

If another user gets that value:

```http
Cookie: sessionid=12345
```

They may become the victim.

### Test

Look for:

* URLs
* JavaScript files
* HTML source
* Logs
* Referer headers

---

# 2. Session Prediction

Weak session IDs:

```text
1001
1002
1003
1004
```

or

```text
user1_session
user2_session
```

Attacker guesses:

```text
1005
1006
1007
```

and hijacks accounts.

### Pentester Checks

* Length
* Randomness
* Entropy

Good session:

```text
8f4d9ab4e1f74d7c93f1b9a22c8f01d4
```

Bad session:

```text
123456
```

---

# 3. Session Fixation

Very important.

### Attack

Attacker creates a session:

```text
ABC123
```

Victim somehow uses that session.

Victim logs in.

Server keeps:

```text
ABC123
```

as the logged-in session.

Attacker already knows it.

Result:

```text
Attacker = Victim Account
```

### Pentester Test

1. Visit site.
2. Obtain session.
3. Login.
4. Check whether session changes.

If not:

```text
Session Fixation Vulnerability
```

---

# 4. Session Hijacking

Most common.

Attacker steals:

```http
Cookie: PHPSESSID=a8f4b2d9e7c123
```

and imports it into their browser.

Now server thinks:

```text
Attacker == Victim
```

### Ways Cookies Are Stolen

#### XSS

```javascript
document.cookie
```

#### Malware

#### Packet Sniffing

On insecure HTTP.

#### Browser Theft

---

# 5. Missing HttpOnly Flag

Bad:

```http
Set-Cookie: sessionid=abc123
```

Good:

```http
Set-Cookie: sessionid=abc123; HttpOnly
```

Without HttpOnly:

```javascript
document.cookie
```

can read the session.

### Pentester Check

Look at:

```http
Set-Cookie
```

header.

---

# 6. Missing Secure Flag

Bad:

```http
Set-Cookie: sessionid=abc123
```

Good:

```http
Set-Cookie: sessionid=abc123; Secure
```

Without Secure:

Cookie may travel over HTTP.

### Pentester Check

Review cookie attributes.

---

# 7. Session Never Expires

If a session remains valid for months:

```text
Steal once = Access forever
```

### Pentester Test

* Login
* Wait
* Retry session

Check timeout behavior.

---

# 8. Logout Weakness

Some applications do:

```text
User clicks logout
```

but session remains valid.

Old cookie still works.

### Test

1. Login
2. Copy cookie
3. Logout
4. Replay cookie

If access continues:

```text
Broken Logout
```

---

# 9. Session in Local Storage

Developers sometimes store tokens in:

```javascript
localStorage
```

Example:

```javascript
localStorage.setItem("token", token);
```

XSS can steal it easily.

Pentesters inspect:

```javascript
Application → Storage
```

in browser DevTools.

---

# 10. JWT Sessions

Modern applications often use:

```text
JWT (JSON Web Token)
```

instead of traditional sessions.

Example:

```text
eyJhbGciOiJIUzI1Ni...
```

Pentester checks:

* Weak secret keys
* Signature bypasses
* Missing expiration
* Information disclosure
* Algorithm confusion

---

# Burp Suite and Sessions

In Burp, focus on:

### Proxy

Capture:

```http
Cookie:
Set-Cookie:
Authorization:
```

headers.

### Repeater

Replay sessions.

### Comparer

Compare session tokens.

### Sequencer

Analyze session randomness.

`Sequencer` is specifically designed to test whether session IDs are truly random.

---

# Pentester's Mental Model

Whenever you see a login page, immediately think:

1. Where is the session stored?
2. Cookie or JWT?
3. Is the session random?
4. Does login regenerate the session?
5. Can I steal it through XSS?
6. Does logout destroy it?
7. Is `HttpOnly` set?
8. Is `Secure` set?
9. Can I replay another user's session?
10. Does the session expire properly?

If you master sessions, cookies, JWTs, authentication, authorization, and access control, you will understand a large portion of real-world web application attacks.
