# Authentication for a Pentester

Authentication answers one question:

> "How does the application prove that you are who you claim to be?"

As a pentester, your job is not to build authentication. Your job is to find ways to bypass, break, abuse, or weaken it.

---

# First Understand the Flow

Normal authentication process:

```text
User
  |
  | Username + Password
  v
Web Server
  |
  | Verify credentials
  v
Database
  |
  | Valid ?
  v
Session Created
  |
  | Session Cookie
  v
User Logged In
```

Example:

```http
POST /login

username=mann
password=Password123
```

Server checks database:

```sql
SELECT * FROM users
WHERE username='mann'
```

If password matches:

```http
Set-Cookie: session=abc123xyz
```

Browser stores cookie.

Now every request contains:

```http
Cookie: session=abc123xyz
```

The server trusts that cookie.

---

# Pentester Mindset

Whenever you see authentication ask:

### Can I bypass it?

### Can I break it?

### Can I steal it?

### Can I brute force it?

### Can I abuse logic flaws?

---

# Authentication Targets

A pentester examines:

1. Login page
2. Registration page
3. Password reset
4. Remember me
5. OTP
6. MFA
7. Social login
8. Session management

---

# 1. Username Enumeration

Goal:

Find valid usernames without knowing passwords.

Example:

Wrong username:

```text
User does not exist
```

Wrong password:

```text
Incorrect password
```

Now attacker knows:

```text
admin exists
john exists
mann exists
```

This is username enumeration.

Test:

```text
admin
administrator
test
guest
support
```

Observe different responses.

---

# 2. Brute Force

Try many passwords.

Example:

```text
admin:123456
admin:password
admin:qwerty
```

Questions:

### Is rate limiting present?

### Is account lockout present?

### Is captcha present?

If not:

```text
Authentication Weakness
```

---

# 3. Password Spraying

Instead of:

```text
1000 passwords on 1 user
```

Try:

```text
Password123
```

against

```text
1000 users
```

Less likely to trigger lockout.

Common in real-world attacks.

---

# 4. Default Credentials

Check:

```text
admin/admin
admin/password
root/root
guest/guest
```

Especially:

* Routers
* Cameras
* IoT
* Admin panels

---

# 5. SQL Injection in Login

Suppose query:

```sql
SELECT *
FROM users
WHERE username='$user'
AND password='$pass'
```

Input:

```text
' OR '1'='1
```

May become:

```sql
SELECT *
FROM users
WHERE username=''
OR '1'='1'
```

Authentication bypass.

Modern applications usually prevent this, but pentesters always test for it.

---

# 6. Weak Password Policy

Look for:

```text
123456
password
admin123
qwerty
```

Questions:

* Minimum length?
* Complexity?
* Common password blacklist?

---

# 7. Password Reset Vulnerabilities

Often more vulnerable than login itself.

Example flow:

```text
Forgot Password
```

Server sends reset link:

```text
https://site.com/reset?token=abc
```

Pentester asks:

### Is token predictable?

### Does token expire?

### Can token be reused?

### Can I change another user's password?

---

# 8. OTP Authentication

Example:

```text
Enter OTP
```

Pentester checks:

### OTP length?

```text
1234
```

Only 10,000 combinations.

### Unlimited attempts?

Then brute force possible.

### Expiry?

```text
5 minutes?
30 minutes?
```

### Reusable?

Can same OTP work twice?

---

# 9. Multi-Factor Authentication (MFA)

Authentication factors:

### Something you know

```text
Password
```

### Something you have

```text
Phone
Token
Authenticator App
```

### Something you are

```text
Fingerprint
Face
```

---

## MFA Bypass

Pentesters look for:

### Direct access to application

Example:

```text
/login
```

requires MFA

but

```text
/dashboard
```

accessible directly.

MFA bypass.

---

### Parameter Manipulation

Example:

```json
{
  "mfa_verified": true
}
```

Can it be modified?

---

### Forced Browsing

Try:

```text
/admin
/profile
/settings
```

without completing MFA.

---

# 10. Session Fixation

Suppose attacker creates:

```text
session=ABC123
```

Victim logs in.

Server keeps same session.

Attacker already knows:

```text
ABC123
```

Now attacker hijacks account.

Proper systems generate new session after login.

---

# 11. Session Hijacking

One of the most common attacks.

If attacker steals:

```http
Cookie: session=abc123
```

They may not need the password.

Sources:

* XSS
* Malware
* HTTP traffic
* Browser compromise

This is why cookies are extremely important.

---

# 12. JWT Authentication

Modern applications often use:

```text
JWT
```

instead of traditional session IDs.

Structure:

```text
Header.Payload.Signature
```

Example:

```text
eyJ...
```

Pentester checks:

### Weak signing algorithms

### Signature bypass

### Secret leakage

### Token tampering

### Expired token acceptance

---

# 13. Remember Me Function

Check:

```text
Remember me
```

Pentester asks:

### Is token predictable?

### Does it expire?

### Is it tied to user?

### Can it be reused?

---

# 14. OAuth Authentication

Example:

```text
Login with Google
Login with GitHub
Login with Microsoft
```

Pentester checks:

### State parameter validation

### Token leakage

### Account linking issues

### Open redirects

---

# Pentester Authentication Checklist

Whenever you reach a login page:

```text
[ ] Username enumeration
[ ] Weak passwords
[ ] Brute force
[ ] Password spraying
[ ] SQL injection
[ ] MFA bypass
[ ] OTP weaknesses
[ ] Session fixation
[ ] Session hijacking
[ ] Password reset flaws
[ ] JWT issues
[ ] OAuth issues
[ ] Remember-me flaws
```






**20% of authentication knowledge that gives 80% of the pentester value**, remember these points:

# 1. Authentication is about Identity

Authentication answers:

> "Who are you?"

Not:

> "What are you allowed to do?"

That second question is **authorization**.

Example:

```text
Login = Authentication

Access admin panel = Authorization
```

Many beginners confuse these.

---

# 2. The Password Is Not the Real Target

As an attacker, you usually want one of these:

```text
Password
Session Cookie
JWT Token
Password Reset Token
OTP
```

If you steal any of them, you may not need the password.

---

# 3. Authentication Is Usually Broken Around the Login

Many real vulnerabilities are in:

```text
Registration
Password Reset
Remember Me
MFA
OTP
OAuth
```

not in the actual login page.

Always test the surrounding functionality.

---

# 4. Every Login Page Creates an Attack Surface

Whenever you see a login page ask:

```text
Can I guess passwords?
Can I enumerate users?
Can I inject something?
Can I bypass MFA?
Can I abuse password reset?
```

This mindset is more important than memorizing attacks.

---

# 5. Sessions Matter More Than Passwords

After login:

```text
Password → Session
```

The server usually trusts the session.

Therefore:

```text
Steal Session = Become User
```

This is why cookie theft and session hijacking are powerful.

---

# 6. Most Authentication Attacks Fall Into 4 Categories

### Guess

```text
Brute Force
Password Spraying
Default Credentials
```

### Steal

```text
Session Cookie
JWT
OTP
Reset Token
```

### Bypass

```text
SQL Injection
MFA Bypass
Logic Flaws
```

### Abuse

```text
Password Reset
OAuth
Remember Me
```

Almost every authentication vulnerability fits one of these.

---

# 7. Pentester's Core Questions

Whenever you test authentication, ask:

```text
Can I log in without knowing credentials?

Can I become another user?

Can I steal authentication tokens?

Can I bypass MFA?

Can I reset another user's password?

Can I brute-force accounts?
```

If the answer to any is "yes", you may have found a vulnerability.

---

# The Single Most Important Sentence

If you remember only one thing, remember this:

> Authentication is not just the login page. A pentester examines every mechanism that proves identity: passwords, sessions, cookies, JWTs, OTPs, MFA, and password resets.

That idea will stay useful throughout web hacking, from beginner labs to professional penetration testing.
