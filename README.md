# StockWise: shared inventory + online deployment

Folder layout
- `site/`  = the website (this is the folder you publish): index.html, sync.js, config.js, sw.js, manifest, icons
- `supabase_setup.sql` = database tables, security rules, PIN check (NOT published, keep it out of `site/`)
- `netlify.toml` = Netlify settings (publish folder = `site`)

## Step 1: Supabase (the shared database)
1. Go to supabase.com, sign up, click **New project**. Save the database password somewhere safe.
2. Open **SQL Editor**, paste all of `supabase_setup.sql`, press **Run**.
3. In a NEW SQL Editor tab, run only this line (replace `MyStorePin2026` with your own PIN, 8+ characters is safer). Never save your real PIN in a file:
   `insert into sw_config (id, pin_hash) values (1, extensions.crypt('MyStorePin2026', extensions.gen_salt('bf'))) on conflict (id) do update set pin_hash = excluded.pin_hash;`
4. Open **Project Settings > API**. Copy the **Project URL** and the **anon public** key. Never use the `service_role` key.
5. Open `site/config.js` and paste both values.

## Step 2: Netlify (the public URL)
Easiest: go to **app.netlify.com/drop** and drag the whole `site` folder onto the page. You get an `https://something.netlify.app` link. (You can rename it in Site settings.) To publish a new version, drag the folder onto the site's **Deploys** page.
Option B: put the project on GitHub, then in Netlify choose **Add new site > Import from Git**. Netlify reads `netlify.toml` (publish folder `site`, no build command).
No environment variables are needed: this site has no build step, and the anon key is designed to be public.

## Step 3: Use it on every device
1. Open your Netlify link on the laptop first. Enter the store PIN. The laptop's inventory (including the sample data) is uploaded to the shared database.
2. Open the same link on the iPhone and iPad (Safari) and enter the same PIN. They load the same inventory. A small chip at the top right shows the sync status.
3. Home Screen: in Safari tap **Share > Add to Home Screen > Add**. On iPad it is the same. Windows laptop: Edge/Chrome menu > **Install StockWise**.
4. Scanner: allow camera access when asked (Safari: aA menu > Website Settings > Camera). If the camera will not start from the Home Screen icon, open the link in a normal Safari tab.

## How data is protected
- The tables have Row Level Security turned ON with no policies, and public access is revoked. The public key cannot read or write them directly.
- The only doors are two database functions, `sw_pull` and `sw_push`. Both check your PIN (stored only as a salted hash) before doing anything.
- Limits: anyone who has the link AND the PIN can change the inventory. Because the anon key is visible in the page, someone could try to guess a short PIN. Use a long PIN and share it only with trusted people. Change it by re-running step 1.3. This is suitable for a school demo and a small store, not for sensitive data.

## How saving works
Every change is saved on the device first, then sent to the database within a second. The chip shows: Saving, Saved to shared database, Offline, or Not saved. Changes made offline stay on the device and are sent when the internet returns. Each record has its own unique id, so a retry cannot create a duplicate sale. Other devices refresh within seconds (live ping plus a check every 20 seconds).
First connection never silently overwrites: an empty database receives this device's data; a database that already has data is used, and you are asked whether to add this device's own records too.

## Limitations
- If two devices change the SAME batch at nearly the same moment (for example two phones selling the last item), the later save wins and one sale may not reduce the stock. Different products are fine. This is why stock should be checked after busy moments.
- Offline mode: the app opens and records changes, but the scanner library and fonts need internet the first time. Do not rely on it for long offline periods.
- Deleting everything in Settings deletes it for all devices.
- Not tested on real iPhones or iPads, or against a real Supabase project (see the test list given with this project).
