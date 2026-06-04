That is actually a good sign.

Most modern applications are built to **ignore client-side manipulation** of sensitive fields.

For example, if you intercept:

```json
{
  "userId": 15,
  "role": "user"
}
```

and change it to:

```json
{
  "userId": 15,
  "role": "admin"
}
```

a secure backend will:

* Ignore the `role` field completely.
* Recalculate it from the database.
* Return an error.
* Validate your permissions.

So "nothing happened" often means the application is handling the request correctly.

## What a pentester does next

Don't stop after one modification.

### 1. Compare the response

Original:

```json
{
  "message": "Profile updated"
}
```

Modified:

```json
{
  "message": "Profile updated"
}
```

The response may look identical, but did the database actually change?

Always verify by refreshing the profile or making another API call.

---

### 2. Look for fields that matter

Changing:

```json
{
  "theme": "dark"
}
```

is usually uninteresting.

Changing:

```json
{
  "userId": 15
}
```

or

```json
{
  "accountId": 1001
}
```

or

```json
{
  "role": "user"
}
```

is much more interesting.

---

### 3. Try removing parameters

Instead of:

```json
{
  "email": "test@test.com",
  "otp": "123456"
}
```

send:

```json
{
  "email": "test@test.com"
}
```

Sometimes validation logic fails when fields are missing.

---

### 4. Try changing types

Original:

```json
{
  "quantity": 1
}
```

Test:

```json
{
  "quantity": "1"
}
```

```json
{
  "quantity": true
}
```

```json
{
  "quantity": null
}
```

```json
{
  "quantity": []
}
```

---

### 5. Look for IDOR opportunities

Suppose:

```json
{
  "userId": 15
}
```

Change:

```json
{
  "userId": 16
}
```

If you can access another user's data, that's an authorization issue.

Only test this in environments where you have permission to perform security testing.

---

### 6. Add unexpected fields

Original:

```json
{
  "name": "Mann"
}
```

Test:

```json
{
  "name": "Mann",
  "isAdmin": true
}
```

Secure applications ignore unknown fields.

Vulnerable applications sometimes accept them.

---

## Important mindset

A common beginner mistake is:

> "I changed a JSON value and nothing happened, so there's no vulnerability."

Professional pentesters often try dozens of variations:

* Different values
* Different data types
* Missing fields
* Extra fields
* Different user accounts
* Different request sequences

Many vulnerabilities are found because the tester understands **what the parameter controls**, not because they randomly change values.

When you intercept a request in Burp, the first question should be:

> "Which parameters influence authentication, authorization, business logic, money, files, or user data?"

Those are usually the most interesting places to investigate.


