---
name: supabase-expert
description: "Use when working with Supabase: database queries, migrations, RLS policies, Edge Functions, authentication, real-time subscriptions, or the Supabase Management API."
---

# Supabase Expert

## Overview

Expert patterns for Supabase: PostgreSQL database design, Row Level Security, Edge Functions, Auth, Realtime, and the Management API.

## Direct SQL Execution via Management API

For projects where we have the access token, execute SQL directly:

```bash
curl -X POST "https://api.supabase.com/v1/projects/{ref}/database/query" \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{"query": "SELECT * FROM table LIMIT 10"}'
```

## Database Design Patterns

### Table Creation
```sql
CREATE TABLE IF NOT EXISTS items (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  created_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE NOT NULL,
  name TEXT NOT NULL,
  status TEXT DEFAULT 'active' CHECK (status IN ('active', 'inactive', 'archived'))
);

-- Auto-update updated_at
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_updated_at
  BEFORE UPDATE ON items
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at();
```

### Indexes
```sql
-- For frequent lookups
CREATE INDEX idx_items_user_id ON items(user_id);
CREATE INDEX idx_items_status ON items(status);

-- For text search
CREATE INDEX idx_items_name_trgm ON items USING gin(name gin_trgm_ops);

-- Composite for common queries
CREATE INDEX idx_items_user_status ON items(user_id, status);
```

### Common Patterns

**Soft Delete:**
```sql
ALTER TABLE items ADD COLUMN deleted_at TIMESTAMPTZ;
CREATE INDEX idx_items_deleted ON items(deleted_at) WHERE deleted_at IS NULL;
-- Filter: WHERE deleted_at IS NULL
```

**JSONB for flexible data:**
```sql
ALTER TABLE items ADD COLUMN metadata JSONB DEFAULT '{}';
CREATE INDEX idx_items_metadata ON items USING gin(metadata);
-- Query: WHERE metadata->>'key' = 'value'
```

## Row Level Security (RLS)

### Always Enable RLS
```sql
ALTER TABLE items ENABLE ROW LEVEL SECURITY;
```

### Common Policies

**Users see only their data:**
```sql
CREATE POLICY "Users read own data"
  ON items FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users insert own data"
  ON items FOR INSERT
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users update own data"
  ON items FOR UPDATE
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users delete own data"
  ON items FOR DELETE
  USING (auth.uid() = user_id);
```

**Public read, authenticated write:**
```sql
CREATE POLICY "Public read" ON items FOR SELECT USING (true);
CREATE POLICY "Auth insert" ON items FOR INSERT WITH CHECK (auth.role() = 'authenticated');
```

**Service role bypass (for webhooks/n8n):**
```sql
CREATE POLICY "Service role full access"
  ON items FOR ALL
  USING (auth.role() = 'service_role');
```

## Supabase Client (JavaScript)

### Setup
```typescript
import { createClient } from '@supabase/supabase-js';

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);
```

### CRUD Operations
```typescript
// Read
const { data, error } = await supabase
  .from('items')
  .select('*, category:categories(name)')
  .eq('status', 'active')
  .order('created_at', { ascending: false })
  .limit(20);

// Insert
const { data, error } = await supabase
  .from('items')
  .insert({ name: 'New Item', user_id: userId })
  .select()
  .single();

// Update
const { data, error } = await supabase
  .from('items')
  .update({ status: 'archived' })
  .eq('id', itemId)
  .select()
  .single();

// Delete
const { error } = await supabase
  .from('items')
  .delete()
  .eq('id', itemId);

// Upsert
const { data, error } = await supabase
  .from('items')
  .upsert({ id: existingId, name: 'Updated' }, { onConflict: 'id' })
  .select()
  .single();
```

### Realtime Subscriptions
```typescript
const channel = supabase
  .channel('items-changes')
  .on('postgres_changes',
    { event: '*', schema: 'public', table: 'items', filter: `user_id=eq.${userId}` },
    (payload) => {
      console.log('Change:', payload.eventType, payload.new);
    }
  )
  .subscribe();

// Cleanup
channel.unsubscribe();
```

## Edge Functions

```typescript
// supabase/functions/my-function/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts';
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2';

serve(async (req) => {
  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  );

  const { data, error } = await supabase.from('items').select('*');

  return new Response(JSON.stringify(data), {
    headers: { 'Content-Type': 'application/json' },
  });
});
```

## Auth Patterns

### Sign Up / Sign In
```typescript
// Email
await supabase.auth.signUp({ email, password });
await supabase.auth.signInWithPassword({ email, password });

// OAuth
await supabase.auth.signInWithOAuth({ provider: 'google' });

// Magic Link
await supabase.auth.signInWithOtp({ email });

// Get current user
const { data: { user } } = await supabase.auth.getUser();

// Sign out
await supabase.auth.signOut();
```

### Auth in Next.js (App Router)
```typescript
// Use @supabase/ssr for server-side
import { createServerClient } from '@supabase/ssr';
import { cookies } from 'next/headers';

export function createSupabaseServer() {
  const cookieStore = cookies();
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    { cookies: { getAll: () => cookieStore.getAll() } }
  );
}
```

## Storage

```typescript
// Upload
const { data, error } = await supabase.storage
  .from('bucket-name')
  .upload(`${userId}/${fileName}`, file, { contentType: file.type });

// Get public URL
const { data: { publicUrl } } = supabase.storage
  .from('bucket-name')
  .getPublicUrl(filePath);

// Download
const { data, error } = await supabase.storage
  .from('bucket-name')
  .download(filePath);
```

## Performance Tips

1. **Select only needed columns**: `.select('id, name, status')` not `.select('*')`
2. **Use indexes** for columns in WHERE, ORDER BY, JOIN
3. **Pagination**: `.range(0, 19)` instead of loading all
4. **Use views** for complex repeated queries
5. **Connection pooling**: Use `pgbouncer` connection string for serverless
6. **Batch operations**: Insert arrays, not one-by-one

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Forgetting RLS | Always `ALTER TABLE x ENABLE ROW LEVEL SECURITY` |
| Using anon key server-side | Use service_role key for server/n8n |
| No error handling | Always check `{ data, error }` |
| Missing indexes | Add indexes for frequent query patterns |
| Exposing service key | Never use service_role in client/browser |
| Not using `.single()` | Use when expecting one row to get object not array |
