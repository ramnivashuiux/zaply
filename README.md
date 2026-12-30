# ZAPLY — responsive real-time chat starter

## 1) Configure Supabase
1. In Supabase, open **SQL Editor → New query**.
2. Paste and run all of `supabase/setup.sql`.
3. In your project folder, copy `.env.example` to a file named `.env`.
4. Fill `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` with the Project URL and **Publishable** key from Supabase Settings → API Keys. Never use a Secret/service_role key in the browser.
5. In Supabase Authentication settings, set your Site URL to your local app URL while testing (for example `http://localhost:5173`). Add your deployed domain to Redirect URLs when you deploy.

## 2) Run locally
```bash
npm install
npm run dev
```
Open the Local URL printed by Vite. Keep the terminal running.

## 3) Test two-user chat
Create two accounts using different email addresses (confirm email if Supabase email confirmation is enabled). Search for the other account's username in **Contacts**, start a chat, and send a message. Open the second account in another browser/incognito window to test realtime messages.

## Included now
- Supabase email/password signup, login and password reset
- User profile creation via database trigger
- Username search and private direct conversations
- Realtime text messaging, responsive mobile/desktop layout, dark mode, logout
- SQL tables, indexes, RPC and row-level security policies

## Not included yet
Group chats, attachments, voice/video calls, push notifications, typing/online presence, message editing/deletion, and end-to-end encryption. Do not market this starter as end-to-end encrypted.
