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

## Authentication Client & Server

- Client Side
- Server Side

## SQL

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

## Auth Flow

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

## Experiment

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
