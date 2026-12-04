# BY KNOX — South Asia Challenge

A standalone, colorful geography game based on the supplied worksheet map. It has **16 quiz targets**: 14 countries and two water features (Arabian Sea and Bay of Bengal). India is one target even though the label appears twice on the worksheet. Other neighboring/context countries are hidden; only the worksheet targets remain on the map.

## Included features

- **Classic Mode:** Pin Easy, Pin Hard, or Typing. Only completed Classic runs go to the global boards. In Pin Easy, correctly found targets stay green until the round ends; in Pin Hard, they do not stay highlighted. Typing has one difficulty.
- **Speedrun toggle:** Optional 3–2–1–GO countdown. The timer starts after GO. Regular starts and countdown starts both qualify for the same Classic leaderboard.
- **Unlimited Mode:** Choose Pin or Typing. Pin is automatically Hard. Questions continue in shuffled cycles until Stop. A streak bar and larger flame milestones celebrate streaks. No leaderboard.
- **Hard Spelling:** A separate five-country spelling round for Sri Lanka, Myanmar, Tajikistan, Turkmenistan, and Uzbekistan. No letter clues, no hints, and no leaderboard.
- **No hints during active questions.** Mistake Review shows missed places after the run and offers a practice round.
- **Four wrong attempts:** The current question is skipped after four wrong attempts. Manual skip also works. Every skip has a five-second cooldown; the run timer keeps going during it. A skipped answer is not shown until Mistake Review.
- **Global leaderboards:** Top 20 Global Pin (All / Easy / Hard filter) and Top 20 Global Typing. Each nickname shows only its fastest record in each board category. Pin rows show Easy or Hard.
- **Placement celebrations:** Top 20 placement messages scale up for better ranks. First place gets the biggest champion celebration.
- **Personal Stats:** Completed runs, accuracy, longest streak, fastest Classic times, longest Unlimited session, and a 16-target completion tracker. Saved locally per nickname in the browser; this is not a personal leaderboard.
- **Perfect Run award, full-screen gameplay, colorful map, and decorative BY KNOX branding.**

## Files

- `index.html` — the website. GitHub Pages needs this file at the repository root.
- `supabase_setup.sql` — creates the shared leaderboard table, policies, and a view that keeps only each player's fastest entry in each category.
- `README_GitHub_Pages.md` — these instructions.

## A. Replace the website on your existing GitHub repository

Your existing repository already has GitHub Pages enabled. To replace the current site:

1. Download `BY_KNOX_South_Asia_Challenge.zip` and double-click it in your Mac's Downloads folder to unzip it.
2. Open the unzipped folder. You should see `index.html`, `supabase_setup.sql`, and `README_GitHub_Pages.md`.
3. Open your repository: `https://github.com/EDUCATION2025/south-asia-country-challenge`.
4. Click **Add file → Upload files**.
5. Drag those three files into GitHub's upload area. Upload the files themselves—not the ZIP. Keep `index.html` directly in the main repository folder, not inside a new folder.
6. Scroll down. Leave **Commit directly to the main branch** selected, then click **Commit changes**. This replaces the old `index.html` and SQL file with the new versions.
7. Click **Actions** and wait for the latest **pages build and deployment** to show a green checkmark.
8. Visit `https://education2025.github.io/south-asia-country-challenge/` and refresh. If the old version is cached, hard-refresh the page after the deployment finishes.

Official GitHub Pages instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## B. Connect the shared global leaderboards (one-time setup)

The games and personal stats work without Supabase. The Global Pin and Global Typing boards need a shared database. Have a parent or guardian help create and manage the database project.

1. Open https://supabase.com/ and create a project.
2. In the Supabase dashboard, open **SQL Editor → New query**.
3. Open this project's `supabase_setup.sql`, copy the entire file, paste it into the SQL Editor, and click **Run**. It creates a table named `by_knox_scores` and a view named `by_knox_best_scores`.
4. In Supabase, find your **Project URL** and **Publishable key**. The current dashboard location is **Settings → API Keys**; the Connect dialog may also show them.
5. Open `index.html` in a plain-text editor. On Mac TextEdit, choose **Format → Make Plain Text** first. Find these two settings near the top of the script:

   ```js
   const SUPABASE_URL = '';
   const SUPABASE_PUBLISHABLE_KEY = '';
   ```

6. Paste your real values between the quotes:

   ```js
   const SUPABASE_URL = 'https://YOUR-PROJECT-REF.supabase.co';
   const SUPABASE_PUBLISHABLE_KEY = 'sb_publishable_YOUR_KEY';
   ```

   These are examples, not real credentials. Use the values from your own Supabase project.
7. Save the file. Upload the updated `index.html` to GitHub again, replacing the previous version, and commit changes.
8. Wait for the GitHub Pages deployment to turn green. Open the website and press **Refresh boards**. The two global boards should load. Completed Classic runs will submit scores automatically.

You can also edit the two settings directly on GitHub: open `index.html` in the repository, click the pencil/Edit button, use Find to locate `SUPABASE_URL`, replace the empty quotes with your Project URL and publishable key, then commit the changes.

### Key and privacy rules

- Use the **publishable key** (`sb_publishable_...`) in the website. It is designed for public browser code and works with Row Level Security.
- NEVER put a **secret key** (`sb_secret_...`) or service-role key in `index.html`, GitHub, a browser, or a message. A secret key can bypass Row Level Security and expose or change project data.
- Global nicknames and times are public. Use a nickname only—never a full name, school name, email, phone number, or other personal information.
- This is a public no-login leaderboard. Visitors can inspect the site and can forge score submissions, so this is for friendly competition, not a verified or cheat-proof tournament.

Current Supabase documentation:
- API keys: https://supabase.com/docs/guides/getting-started/api-keys
- REST API: https://supabase.com/docs/guides/api
- Row Level Security: https://supabase.com/docs/guides/database/postgres/row-level-security

## C. Personal stats and scores

- Personal Stats are stored in browser storage for each nickname on that device. They do not automatically move to another computer or browser. The Unlimited statistic records your longest session because Unlimited has no fixed finish time.
- Global boards use Supabase and are shared by everyone who visits the site after the database is connected.
- The database view keeps only a nickname's fastest Pin Easy, Pin Hard, and Typing records. It prevents repeated attempts from filling every Top 20 slot for the same category.

## D. Gameplay notes

- Classic and Unlimited use all 16 worksheet targets: 14 countries plus Arabian Sea and Bay of Bengal.
- Hard Spelling uses only Sri Lanka, Myanmar, Tajikistan, Turkmenistan, and Uzbekistan.
- There is no Daily Challenge and no personal leaderboard.
- Wrong attempts and skips remain visible in the end-of-run Mistake Review. A skipped question is not revealed while the game is running.
- The five-second skip cooldown is included in the timer.
