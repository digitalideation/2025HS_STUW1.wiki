# Supabase mit Node.js

## Erstelle Tabelle

```sql
create table if not exists public.todos (
  id bigint generated always as identity primary key,
  task text not null,
  done boolean not null default false,
  created_at timestamptz not null default now()
);
```

## Setup

Initialiere NPM & Client-Libraries

```bash
npm init -y
npm install @supabase/supabase-js dotenv
```

Vergiss nicht, `"type": "module",` in `package.json` hinzuzufügen.

Erstelle ein .env File

```js
SUPABASE_URL=https://YOUR-PROJECT.supabase.co
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJI...
```

Erstelle `supaClient.js`

```js
import "dotenv/config";
import { createClient } from "@supabase/supabase-js";

// Using the service role key (bypasses RLS)
export const supabase = createClient(
  process.env.SUPABASE_URL,
  process.env.SUPABASE_SERVICE_ROLE_KEY,
  { auth: { persistSession: false } }
);
```

Erstelle `crud.js`

```js
import { supabase } from "./supaClient.js";

function checkError(data, error) {
  if (error) throw new Error(error.message);
  return data;
}

try {
  console.log("--- CREATE");
  const { data: inserted, error: insertError } = await supabase
    .from("todos")
    .insert({ task: "Learn Supabase 🚀" })
    .select()
    .single();
  checkError(inserted, insertError);
  console.log("Inserted:", inserted);

  console.log("\n--- READ");
  const { data: todos, error: readError } = await supabase
    .from("todos")
    .select("*")
    .order("created_at", { ascending: false });
  checkError(todos, readError);
  console.log(todos);

  console.log("\n--- UPDATE");
  const { data: updated, error: updateError } = await supabase
    .from("todos")
    .update({ done: true })
    .eq("id", 2)
    .select()
    .single();
  checkError(updated, updateError);
  console.log("Updated:", updated);

  console.log("\n--- DELETE");
  const { error: deleteError } = await supabase
    .from("todos")
    .delete()
    .eq("id", 2);
  checkError(true, deleteError);
  console.log("Deleted row id:", 2);

  console.log("\n✅ Done!");
} catch (e) {
  console.error("Error:", e.message);
}
```
