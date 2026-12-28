# Dolly Fun — Turn ON public uploads (Supabase setup)

Right now Dolly Fun works, but uploaded videos only show in the uploader's own
browser. To make uploads **public — visible to everyone** — connect a free
Supabase project. It takes about 10 minutes. Follow the steps in order.

> You do **not** need a credit card for the free plan.

---

## Step 1 — Create a free Supabase account and project

1. Open **https://supabase.com** and tap **Start your project**.
2. Sign up (you can use your GitHub or Google account, or email).
3. Tap **New project**.
4. Fill in:
   - **Name:** `Dolly Fun`
   - **Database password:** make a strong password and save it somewhere safe
     (you probably won't need it again, but keep it).
   - **Region:** pick the one closest to Malaysia, e.g. **Southeast Asia (Singapore)**.
5. Tap **Create new project** and wait 1–2 minutes while it sets up.

## Step 2 — Create the public storage bucket for videos

1. In the left menu, tap **Storage**.
2. Tap **New bucket**.
3. **Name:** type exactly `videos`
4. Turn **Public bucket** ON.
5. Tap **Create bucket**.

## Step 3 — Create the `videos` table (copy-paste SQL)

1. In the left menu, tap **SQL Editor**.
2. Tap **New query**.
3. Delete anything in the box, then paste **all** of this:

```sql
create table public.videos (
  id uuid default gen_random_uuid() primary key,
  url text,
  caption text,
  name text,
  likes int default 0,
  comments jsonb default '[]',
  created_at timestamptz default now()
);

alter table public.videos enable row level security;

create policy "Public can view videos"
  on public.videos for select
  to anon, authenticated
  using (true);

create policy "Public can add videos"
  on public.videos for insert
  to anon, authenticated
  with check (true);

create policy "Public can like and comment"
  on public.videos for update
  to anon, authenticated
  using (true)
  with check (true);
```

4. Tap **Run** (bottom right). You should see "Success. No rows returned".

This lets anyone view videos, add a video, and update likes/comments —
but nobody can delete rows through the website.

## Step 4 — Allow public uploads to the storage bucket

Still in **SQL Editor**, make a **New query**, paste this, and tap **Run**:

```sql
create policy "Public can view video files"
  on storage.objects for select
  to anon, authenticated
  using (bucket_id = 'videos');

create policy "Public can upload video files"
  on storage.objects for insert
  to anon, authenticated
  with check (bucket_id = 'videos');
```

## Step 5 — Copy your two public values and send them to sara

1. In the left menu, tap the **gear icon (Project Settings)**.
2. Tap **API** (or **Data API**).
3. Copy these two things:
   - **Project URL** — looks like `https://abcdefgh.supabase.co`
   - **anon public** key — a long key labelled `anon` / `public`
4. Send both to **sara** in chat. She will paste them into `index.html`
   (`SUPABASE_URL` and `SUPABASE_ANON_KEY`) and upload the updated site
   to GitHub for you.

> ⚠️ **Never send the `service_role` key** — not to sara, not to anyone.
> That key is a master key for your whole project. The **anon public** key
> is safe to share; it only allows what the policies above allow.

## Step 6 — Test it

1. Open your Dolly Fun website.
2. Tap the pink **+** button and upload a short video.
3. The upload box should say *"Public uploads are ON"*.
4. Open the same link on another phone/browser — your video should be there
   for everyone. 🎉

---

## Good to know (free plan limits)

- **Storage:** about **1 GB** of video files total on the free plan.
  Short phone videos are often 5–30 MB each, so that's roughly
  30–150 videos. When it's full, uploads will fail until you delete old
  videos in Supabase → **Storage → videos**, or upgrade.
- **Bandwidth:** free plan includes a monthly data-transfer allowance
  (about 5 GB). If many people watch many videos, you may hit it.
- **Pausing:** free projects can pause after about a week with no activity.
  If that happens, open supabase.com and tap **Restore project** — your
  videos and data come back.
- **You are responsible for what people upload.** Anyone with your link can
  upload. Check your bucket regularly and delete anything bad, illegal, or
  copyrighted (Supabase → **Storage → videos**, and the matching row in
  **Table Editor → videos**). Don't share the link publicly until you're
  ready to moderate it.
