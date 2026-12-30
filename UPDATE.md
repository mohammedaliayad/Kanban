# Installing this update

Do it in this order.

1. Supabase > Edge Functions > **google-sync** > edit. Replace everything with `supabase/functions/google-sync/index.ts`, then Deploy. Keep "Verify JWT" off.
2. Supabase > Edge Functions > **google-oauth** > edit. Replace everything with `supabase/functions/google-oauth/index.ts`, then Deploy. Keep "Verify JWT" off.
3. GitHub > mohammedaliayad/Kanban > Add file > Upload files. Drop in `index.html` and `GOOGLE_SETUP.md`, then Commit. The site updates by itself if Amplify is linked to the repo.
4. Open Orbit > Google > **Sync from Google now**.

No database changes. To go back, paste the previous versions from GitHub history.

On the first few syncs, open tasks that Google says are deleted or completed move to Done (up to 40 per area each time). They are not deleted. Nothing is closed when Google can't be reached, or when an area is connected to a Google account that shows none of its existing tasks.
