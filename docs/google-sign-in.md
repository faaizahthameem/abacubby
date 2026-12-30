# Switching on "Continue with Google"

The button is already in the app. It stays hidden until Google is turned on in Supabase, then appears by itself.

## 1. Google Cloud (console.cloud.google.com)

1. Create a project called `Abacubby`.
2. Open **Google Auth Platform** and click **Get started**. App name: `Abacubby`. Support email: `abacubby@gmail.com`. Audience: **External**.
3. Under **Clients**, click **Create client** and choose **Web application**.
   - **Authorized JavaScript origins:** `https://abacubby.vercel.app`
   - **Authorized redirect URIs:** `https://xdnbgqqlxjgslbtsqicn.supabase.co/auth/v1/callback`
4. Copy the **Client ID** and **Client secret**. Keep the secret private: don't put it in this repository or in a chat.
5. Under **Audience**, click **Publish app**. Until you do, only test users you list can sign in.

## 2. Supabase (the project whose address starts with `xdnbgqq`)

1. **Authentication → Sign In / Providers → Google:** turn it on, paste the Client ID and Client secret, and save.
2. **Authentication → URL Configuration:**
   - **Site URL:** `https://abacubby.vercel.app`
   - **Redirect URLs:** add `https://abacubby.vercel.app/**` and `https://abacubby.netlify.app/**`

## 3. Check it

Open the site in a private window, choose **Get started**, then **Continue with Google**.
