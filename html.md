# HTML from a Pentester's Perspective

As a pentester, you do **not learn HTML to build websites**. You learn HTML to understand:

* What data is sent to the server
* What functionality exists
* What developers are trying to hide
* Where input enters the application
* How client-side security can be bypassed

Think:

> HTML is the map of the frontend.

---

# 1. Forms = Attack Surface

Normal HTML:

```html
<form action="/update-profile" method="POST">
    <input type="text" name="username">
    <input type="email" name="email">
    <input type="submit">
</form>
```

Pentester sees:

```http
POST /update-profile

username=test
email=test@gmail.com
```

Questions:

* Can I change parameters?
* Can I add new parameters?
* Is validation only client-side?
* Can I submit unexpected values?

---

# 2. Hidden Inputs

```html
<input type="hidden" name="role" value="user">
```

Developer thinks:

> User cannot see this.

Pentester thinks:

> Burp can.

Change:

```html
role=admin
```

Test for:

* Privilege escalation
* Price manipulation
* Account ownership changes

---

# 3. Disabled Fields

```html
<input name="price" value="1000" disabled>
```

Developer thinks:

> User can't edit.

Pentester thinks:

> Browser won't send it, but I can.

Add manually:

```http
price=1
```

Test whether server trusts client values.

---

# 4. Readonly Fields

```html
<input name="userid" value="123" readonly>
```

Browser prevents typing.

Burp does not care.

Change:

```http
userid=124
```

Test for:

* IDOR
* Unauthorized access

---

# 5. Client-Side Validation

```html
<input type="number" min="1" max="10">
```

Browser only allows 1-10.

Pentester:

```http
quantity=10000
```

Server must validate again.

Never trust browser validation.

---

# 6. JavaScript Validation

```html
if(password.length < 8)
{
    alert("Weak password");
}
```

Pentester:

* Disable JavaScript
* Intercept request
* Send directly

Client-side validation is never security.

---

# 7. Comments

```html
<!-- Admin panel coming soon -->

<!-- TODO remove test account -->
```

Developers forget these.

Pentesters read everything.

Interesting findings:

```html
<!-- admin.php -->

<!-- backup server 10.0.0.5 -->

<!-- api_key=TEST123 -->
```

---

# 8. Links

```html
<a href="/admin">Admin</a>
```

Maybe hidden with CSS.

HTML source reveals:

```html
<a href="/admin">
```

Try visiting manually.

Common discoveries:

* Admin panels
* Old endpoints
* Debug pages

---

# 9. File Upload Forms

```html
<input type="file" name="avatar">
```

Pentester immediately thinks:

* Can I upload PHP?
* Can I upload SVG?
* Can I upload HTML?
* Can I upload JS?
* MIME bypass?
* Extension bypass?

File uploads are high-value targets.

---

# 10. HTML Source Enumeration

View Source often reveals:

```html
/api/v1/user
/api/v1/admin
/api/internal
```

Useful for:

* API discovery
* Endpoint enumeration
* Hidden functionality

---

# 11. IDs and Classes

```html
<div id="adminPanel"></div>
```

```html
<button class="deleteUser"></button>
```

These reveal functionality.

Interesting names:

```html
deleteUser
superAdmin
internalAPI
adminDashboard
debugMode
```

Such names guide further testing.

---

# 12. CSRF Tokens

HTML:

```html
<input type="hidden"
       name="csrf"
       value="abx123">
```

Pentester checks:

* Is token present?
* Is it unique?
* Does it change?
* Can request work without it?

Testing CSRF starts from HTML forms.

---

# 13. HTML5 Restrictions

```html
<input type="email">
```

Browser checks email format.

Pentester sends:

```http
email=AAAA
```

Server should reject it.

If not:

* Validation flaw
* Potential injection paths

---

# 14. Discovering Parameters

HTML:

```html
<input name="username">
<input name="email">
<input name="phone">
```

You now know parameter names.

These become candidates for:

* SQL Injection
* XSS
* Mass Assignment
* Business Logic Testing

---

# 15. Inspect Element vs Security

Many beginners think:

```html
<button hidden>Admin</button>
```

means secure.

No.

HTML is completely controlled by the user.

Anything in:

* HTML
* CSS
* JavaScript

must be considered public.

Security must be enforced by the server.

---

# Pentester Checklist When Viewing HTML

Whenever you open a page, look for:

1. Forms
2. Hidden fields
3. Readonly fields
4. Disabled fields
5. File uploads
6. Comments
7. Links
8. API endpoints
9. CSRF tokens
10. Parameter names
11. Admin functionality
12. Client-side validation
13. JavaScript references
14. User IDs and object IDs

# The Most Important Rule

A pentester treats HTML as **information disclosure**.

Developers see:

```html
<input type="hidden" name="role" value="user">
```

Pentesters see:

> The application uses a parameter named `role`. I should test whether the server trusts it.

That mindset—looking for what the HTML reveals about backend behavior—is what separates a pentester from a normal web user.
