# The Galaxy of Wishes — 2027

A responsive, interactive galaxy for launching New Year wishes. Built with React, Vite, CSS-rendered animated space, Lucide icons, and optional Supabase persistence and realtime updates.

## Run locally

```sh
npm install
npm run dev
```

Without Supabase credentials the site starts in **Preview mode**. Wishes, appreciation hearts, search, zoom and pan work in the current browser session, but preview wishes are intentionally not saved or shared.

## Connect a shared Supabase project

1. Create a Supabase project and open its SQL Editor.
2. Run the schema below.
3. Enable Realtime for the `public.wishes` table (the final SQL block adds it to `supabase_realtime`).
4. Add the project URL and its **publishable** key (or legacy `anon` key) to a root `.env.local` file:

   ```dotenv
   VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR_PUBLISHABLE_OR_ANON_KEY
   ```

5. Restart the Vite dev server.

The browser key is public by design; row-level security is required. **Never place a Supabase service-role/secret key in a `VITE_` variable or browser code.**

```sql
create table if not exists public.wishes (
  id uuid primary key default gen_random_uuid(),
  sender_name text not null check (char_length(btrim(sender_name)) between 2 and 48),
  message text not null check (char_length(btrim(message)) between 3 and 300),
  star_color text not null check (star_color in ('#f5d58a', '#ff8ba7', '#bc9bff', '#84cfff', '#8be8cb')),
  star_position_x integer not null check (star_position_x between 0 and 100),
  star_position_y integer not null check (star_position_y between 0 and 100),
  created_at timestamptz not null default now(),
  hearts integer not null default 0 check (hearts >= 0),
  is_hidden boolean not null default false
);

alter table public.wishes enable row level security;

drop policy if exists "Anyone can see visible wishes" on public.wishes;
create policy "Anyone can see visible wishes" on public.wishes
  for select to anon, authenticated using (is_hidden = false);

drop policy if exists "Anyone can launch a wish" on public.wishes;
create policy "Anyone can launch a wish" on public.wishes
  for insert to anon, authenticated
  with check (is_hidden = false and hearts = 0);

grant select, insert on public.wishes to anon, authenticated;

create or replace function public.appreciate_wish(target_wish_id uuid)
returns integer
language plpgsql
security definer
set search_path = public
as $$
declare
  updated_hearts integer;
begin
  update public.wishes
  set hearts = hearts + 1
  where id = target_wish_id and is_hidden = false
  returning hearts into updated_hearts;

  if updated_hearts is null then
    raise exception 'Wish not found';
  end if;

  return updated_hearts;
end;
$$;

revoke all on function public.appreciate_wish(uuid) from public;
grant execute on function public.appreciate_wish(uuid) to anon, authenticated;

create table if not exists public.wish_reports (
  id uuid primary key default gen_random_uuid(),
  wish_id uuid not null references public.wishes(id) on delete cascade,
  reason text not null check (char_length(reason) between 1 and 120),
  created_at timestamptz not null default now()
);

alter table public.wish_reports enable row level security;

drop policy if exists "Anyone can report a visible wish" on public.wish_reports;
create policy "Anyone can report a visible wish" on public.wish_reports
  for insert to anon, authenticated
  with check (exists (
    select 1 from public.wishes
    where wishes.id = wish_reports.wish_id and wishes.is_hidden = false
  ));

grant insert on public.wish_reports to anon, authenticated;

do $$
begin
  if not exists (
    select 1 from pg_publication_tables
    where pubname = 'supabase_realtime'
      and schemaname = 'public'
      and tablename = 'wishes'
  ) then
    alter publication supabase_realtime add table public.wishes;
  end if;
end;
$$;
```

Moderate reported wishes in the Supabase dashboard: inspect `wish_reports` and set `wishes.is_hidden = true` for content that should no longer be visible. Basic duplicate, link, repeated-character, and client-side cooldown checks are included; add server-side rate limiting or a CAPTCHA before opening the project to untrusted high-volume traffic.

Run `npm run build` to create a production bundle and `npm run lint` to check the project.
