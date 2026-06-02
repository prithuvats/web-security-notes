# Authorization from a Pentester's Perspective

Most developers think:

> "Is the user logged in?"

A pentester thinks:

> "Can this user access something they shouldn't?"

That is authorization.

---

# Authentication vs Authorization

| Authentication      | Authorization           |
| ------------------- | ----------------------- |
| Who are you?        | What can you do?        |
| Login process       | Permission process      |
| Username + Password | Role and Access Control |
| Session creation    | Permission checking     |

Example:

1. Login as `mann@gmail.com`
2. Server verifies password → **Authentication**
3. Access `/admin/users`
4. Server checks if you are admin → **Authorization**

---

# Pentester Mindset

Whenever you log in to a target application, immediately ask:

### Question 1

Can I access another user's data?

### Question 2

Can I perform actions meant for admins?

### Question 3

Can I access hidden URLs directly?

### Question 4

Can I modify requests to gain more permissions?

---

# Most Important Authorization Vulnerability

## IDOR

**Insecure Direct Object Reference**

This is one of the most common bugs.

### Normal Request

```http
GET /api/user/123/profile
```

User 123 sees:

```json
{
  "name":"Mann",
  "email":"mann@gmail.com"
}
```

---

Pentester changes:

```http
GET /api/user/124/profile
```

If data of user 124 appears:

```json
{
  "name":"Rahul",
  "email":"rahul@gmail.com"
}
```

Authorization failed.

This is IDOR.

---

# Why IDOR Happens

Developer only checks:

```text
Is user logged in?
```

But forgets:

```text
Is this user allowed to access this resource?
```

---

# Example

You log in as:

```text
User A
```

Request:

```http
GET /orders/100
```

Change:

```http
GET /orders/101
```

If order 101 belongs to another user and is visible:

```text
IDOR Found
```

---

# Horizontal Privilege Escalation

Same privilege level.

Example:

```text
User A → User B data
```

Both are normal users.

---

Example:

```http
GET /profile?id=10
```

Change:

```http
GET /profile?id=11
```

Access obtained.

This is horizontal privilege escalation.

---

# Vertical Privilege Escalation

Lower privilege → Higher privilege

Example:

```text
Normal User → Admin
```

---

Normal user discovers:

```http
/admin
```

or

```http
/api/admin/users
```

If accessible:

```text
Vertical Privilege Escalation
```

Critical bug.

---

# Forced Browsing

Developers hide pages.

Example:

```html
<button>Admin Panel</button>
```

Visible only to admins.

Pentester manually visits:

```http
/admin
```

If page opens:

```text
Authorization Failure
```

Remember:

**Hidden ≠ Protected**

---

# Parameter Tampering

Request:

```http
POST /change-role
```

Body:

```json
{
  "role":"user"
}
```

Change to:

```json
{
  "role":"admin"
}
```

If accepted:

```text
Privilege Escalation
```

---

# Role-Based Access Control (RBAC)

Many apps use roles.

Example:

```text
Admin
Manager
User
Guest
```

Pentester checks:

Can Guest perform User actions?

Can User perform Manager actions?

Can Manager perform Admin actions?

---

# JWT Authorization Testing

JWT often contains:

```json
{
  "user":"mann",
  "role":"user"
}
```

Pentester examines:

```json
{
  "role":"admin"
}
```

Can role be modified?

Can admin APIs be accessed?

Does server trust JWT role blindly?

---

# API Authorization Testing

Modern bug bounty targets are mostly APIs.

Example:

```http
GET /api/user/123
```

```http
GET /api/admin/users
```

```http
POST /api/delete-user
```

For every API ask:

### Can another user call it?

### Can a low-privileged user call it?

### Is authorization checked server-side?

---

# Common Authorization Test Checklist

After login:

### 1. Change IDs

```text
user_id
account_id
order_id
invoice_id
document_id
```

---

### 2. Visit Admin Endpoints

```text
/admin
/admin-panel
/api/admin
/dashboard/admin
```

---

### 3. Remove Front-End Restrictions

Disabled button?

Hidden menu?

JavaScript restriction?

Ignore it and send the request directly.

---

### 4. Compare Users

Create:

```text
User A
User B
```

Login as A.

Try accessing B's resources.

This finds many IDORs.

---

### 5. Test Every Action

Can you:

```text
Delete?
Update?
Read?
Download?
Approve?
Reject?
Create?
```

without proper permissions?

---

# Real Pentester Workflow

When you receive a request in Burp Suite:

```http
GET /api/orders/123
```

Your brain should immediately ask:

```text
Can I change 123?
```

When you see:

```http
GET /api/user/456
```

Ask:

```text
Can I access 457?
```

When you see:

```http
POST /admin/create-user
```

Ask:

```text
Can a normal user call this?
```

This mindset finds authorization bugs.

---

# The 5 Things to Remember for Interviews, Labs, and Real Pentests

1. **Authentication = Who are you?**
2. **Authorization = What can you do?**
3. **IDOR is the most common authorization vulnerability.**
4. **Horizontal Privilege Escalation = User → Another User.**
5. **Vertical Privilege Escalation = User → Admin.**

If you remember only one sentence:

> Authentication gets you in. Authorization decides what you're allowed to do after you're in.

That sentence captures almost the entire pentester view of authorization.
