-- شغّل هذا الكود مرة واحدة في Supabase -> SQL Editor
-- لمزامنة العملاء والأكواد والصور والشات والآراء بين موبايل الإدارة وموبايلات العملاء

create table if not exists public.korsk_state (
  id text primary key,
  payload jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);

alter table public.korsk_state enable row level security;

drop policy if exists "korsk_public_read" on public.korsk_state;
create policy "korsk_public_read"
on public.korsk_state for select
using (true);

drop policy if exists "korsk_public_insert" on public.korsk_state;
create policy "korsk_public_insert"
on public.korsk_state for insert
with check (true);

drop policy if exists "korsk_public_update" on public.korsk_state;
create policy "korsk_public_update"
on public.korsk_state for update
using (true)
with check (true);
