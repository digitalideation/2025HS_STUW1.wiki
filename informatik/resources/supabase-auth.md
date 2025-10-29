# Supabase Authentication

## Methoden

Hier die wichtigsten Supabase-Auth-Methoden:

Sign Up

```js
const { data, error: err } = await supabase.auth.signUp({
  email: email.value,
  password: password.value,
});
```

Log In

```js
const { data, error: err } = await supabase.auth.signInWithPassword({
  email: email.value,
  password: password.value,
});
```

Get Session

```js
const { data: sessionData } = await supabase.auth.getSession();
```

Get User

```js
const { data: sessionData } = await supabase.auth.getUser();
```

Log Out

```js
await supabase.auth.signOut();
```

## Authentication Concepts

### JSON Web Token

[https://www.jwt.io/](https://www.jwt.io/)

JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

Although JWTs can be encrypted to also provide secrecy between parties, we will focus on signed tokens. Signed tokens can verify the integrity of the claims contained within it, while encrypted tokens hide those claims from other parties. When tokens are signed using public/private key pairs, the signature also certifies that only the party holding the private key is the one that signed it.

**Authorization:** This is the most common scenario for using JWT. Once the user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token. Single Sign On is a feature that widely uses JWT nowadays because of its small overhead and its ability to be easily used across different domains.

### Auth Flow

- Client Side
- Server Side

```
Client tries to add comment
↓
Supabase client sends request with JWT in Authorization header
↓
Supabase server validates JWT signature
↓
Database RLS checks policy: auth.uid() = user_id
↓
If valid: Allow ✅
If invalid/expired/missing: Reject ❌
```

### Auth Experiment

#### SQL

```sql
-- Create a comments table
CREATE TABLE comments (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id),
  content TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Enable RLS
ALTER TABLE comments ENABLE ROW LEVEL SECURITY;

-- Policy: Anyone can read comments
CREATE POLICY "Anyone can view comments"
  ON comments FOR SELECT
  TO authenticated, anon
  USING (true);

-- Policy: Only logged-in users can insert their own comments
CREATE POLICY "Users can insert their own comments"
  ON comments FOR INSERT
  TO authenticated
  WITH CHECK (auth.uid() = user_id);

-- Policy: Users can only update their own comments
CREATE POLICY "Users can update own comments"
  ON comments FOR UPDATE
  TO authenticated
  USING (auth.uid() = user_id);
```

#### Try to manipulate DB

1. Log in and open DevTools
2. In Console, type:

```js
// Create a temporary supabase client
const { createClient } = await import("https://esm.sh/@supabase/supabase-js@2");
const testSupabase = createClient("supabase-url", "public-key");

await testSupabase.from("comments").insert({
  user_id: "real-id",
  content: "hack attempt",
});
```

3. Even if you fake the user_id, RLS will reject it because the JWT's auth.uid() doesn't match.
