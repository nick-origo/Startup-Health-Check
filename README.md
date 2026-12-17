# Startup Due Diligence

A static web app (one `index.html`) with a founder questionnaire and a reviewer dashboard.
Submissions are stored in Supabase. Reviewers sign in to see a radar chart and an auto-generated analysis.

## 1. Set up Supabase (free tier is fine)
1. Create a project at https://supabase.com.
2. Open **SQL Editor**, paste the contents of `supabase-setup.sql`, and click **Run**.
3. Go to **Authentication > Sign In / Providers** and turn **off** "Allow new users to sign up".
   This matters: any signed-in user can read submissions, so only people you invite should have accounts.
4. Go to **Authentication > Users > Add user** and create an account (email + password) for each reviewer.
5. Go to **Project Settings > API** and copy the **Project URL** and the **anon public key**.

## 2. Configure the app
Open `index.html` and replace the two placeholders near the top of the script:

    const CFG={url:"YOUR_SUPABASE_URL",key:"YOUR_SUPABASE_ANON_KEY"};

The anon key is designed to be public. Row Level Security (from the SQL file) is what protects the data.

## 3. Publish on GitHub Pages
1. Create a GitHub repository and upload `index.html` (and the other files if you like).
2. Go to **Settings > Pages**, choose branch `main` and folder `/ (root)`, then **Save**.
3. Your site appears at `https://<username>.github.io/<repo>/`.
   Share that link with founders. Reviewers open the same page and click **Review dashboard**.

## Notes
- Anyone with the link can submit, so spam is possible. Add a CAPTCHA or an Edge Function later if that becomes a problem.
- The analysis is rule-based: it is built from the scores and the founders' answers, with no external AI service.
  An LLM-written version would need a server-side function (for example a Supabase Edge Function) so the API key stays private.
- Edit the `Q` array to change questions, and `PH`/`NX` to change the analysis wording.
