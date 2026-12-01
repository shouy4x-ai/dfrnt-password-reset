# DFRNT password reset

This GitHub Pages site is the hosted “Set a new password” page for the DFRNT app.

Supabase recovery emails redirect here so you can set a new password in the phone’s browser, then sign in to the TestFlight app. The page accepts both the implicit `#access_token` recovery redirect and a `?token_hash=...&type=recovery` link, then shows the set-password form. It uses the public DFRNT Supabase URL and anon key only (the same values already shipped in the app). It never logs or displays the password you type.

Do not use this page unless you opened it from a DFRNT password-reset email.
