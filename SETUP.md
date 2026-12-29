# Setup guide (about 30 minutes)

Things only YOU can do are marked **YOU**. Everything else is already done in the code.

1. **YOU:** Install Node.js (the LTS version) from nodejs.org.
2. **YOU:** Make a free account at supabase.com and create a new project (choose the Mumbai region). Wait until it finishes starting.
3. **YOU:** In Supabase open SQL Editor, click New query, paste everything from `supabase/schema.sql`, click Run. It should say Success.
4. **YOU:** In Supabase open Project Settings, then API. Copy the Project URL, the anon key and the service_role key.
5. **YOU:** In this folder, copy `.env.example` to a new file named `.env.local` and paste the three values after the = signs. The service_role key is a secret. Never share it.
6. **YOU:** Open a terminal in this folder and run `npm install` and then `npm run dev`. Open http://localhost:3000.
7. The first screen asks you to create the owner account. After that, open People and add your task creators and delivery boys (name, phone, PIN).
8. **YOU:** To put it online: upload this folder to GitHub, sign in at vercel.com, import the repository, add the same three values under Environment Variables, click Deploy.
9. **YOU:** On each phone open the Vercel link and choose Add to Home Screen. It then opens like an app.

How it works: boys sign in with phone number and PIN. A boy cannot tap Picked up or Done without a photo. The office screens update live.
