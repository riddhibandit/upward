# Upward Goal Planner

Upward Goal Planner is a free investment goal calculator. Enter your target amount, timeline and current holdings to see how far short you are today. Then explore savings plans to close the gap: steady or rising monthly savings, a lump sum, more time, or higher returns. Includes a growth chart, inflation option and multiple currencies.

## Use it

It is a single static page with no build step. Open `index.html` in a browser, or host the repository with GitHub Pages (Settings, Pages, deploy from the main branch).

## Accounts and saved plans

Sign up and sign in are built into the page, and signed-in users can save and reload plans.

Until a backend is connected, accounts live in the browser's local storage on the device where they were created. Passwords are hashed there with PBKDF2 and never sent anywhere, and nothing syncs between devices.

### Cloud accounts with Supabase (one account per email, any device)

1. Create a free project at supabase.com.
2. In the SQL Editor, run:

```sql
create table public.plans (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null default auth.uid() references auth.users(id) on delete cascade,
  label text not null,
  snap jsonb not null,
  created_at timestamptz not null default now()
);
alter table public.plans enable row level security;
create policy "own plans" on public.plans for all
  using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

3. Under Authentication, URL Configuration, set the Site URL to where this page is hosted (for example the GitHub Pages address).
4. Under Project Settings, API, copy the Project URL and the anon public key into the `CONFIG` object near the top of the script in `index.html`. Both values are safe to publish. Never use the `service_role` key.

With `CONFIG` filled in, Supabase enforces one account per email and each person only sees their own plans.

## How the numbers work

- Each holding grows at its own expected annual return, compounded monthly.
- New savings are added at the end of each month and grow at the return you set for new money.
- Monthly savings can rise by a fixed percentage each year.
- If you turn on inflation, the goal is treated as today's money and raised each year.

Projections use the returns you enter. Real returns vary and are never guaranteed. This is a planning aid, not financial advice.
