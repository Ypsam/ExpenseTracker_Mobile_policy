# ExpenseTracker_Mobile_policy

Hosts the Privacy Policy for the **Expense Tracker** Android app, for submission to Google Play
Console's "App content" → "Privacy Policy" section.

## Files

- `index.html` — the published policy page (used for GitHub Pages hosting)
- `PRIVACY_POLICY.md` — same content in plain Markdown (for reference / GitHub rendering)

## Before publishing

1. Open `index.html` and `PRIVACY_POLICY.md`, and replace
   `REPLACE_WITH_YOUR_CONTACT_EMAIL` with a real support/contact email.
2. Double check the feature list in section 3/4 still matches the app's actual permissions
   before you submit to Play Console (e.g. if you later add cloud backup, this policy must be
   updated and the "fully local" claims removed/adjusted).

## Publish with GitHub Pages (free, gives you a public URL)

1. Push these files to the `main` branch of this repo.
2. On GitHub: go to **Settings → Pages**.
3. Under "Build and deployment", set **Source** to `Deploy from a branch`.
4. Set **Branch** to `main` and folder to `/ (root)`, then **Save**.
5. Wait 1–2 minutes. Your live URL will be:
   ```
   https://ypsam.github.io/ExpenseTracker_Mobile_policy/
   ```

## Submit to Google Play Console

1. Go to **Play Console → your app → Policy → App content → Privacy Policy**.
2. Paste the GitHub Pages URL above.
3. Save, then continue with the rest of the **Data Safety** form — since the app collects no
   data and has no `INTERNET` permission, you'll select "No data collected" / "Data is not
   shared with third parties" throughout that questionnaire.

## Local push instructions (from your machine)

```bash
cd path\to\ExpenseTracker_Mobile_policy
git add .
git commit -m "Add privacy policy"
git push origin main
```
