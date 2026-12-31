# Doplk — Cloudflare setup

This project uses Cloudflare Workers + Static Assets + D1. It does not use Vercel or Cloudflare Pages.

## 1. Requirements

- Node.js 22.19.0 or newer.
- A Cloudflare account.
- Cloudflare Zero Trust / Access enabled for the private inbox.
- A Turnstile widget for the public chat domain.

Install the current Cloudflare CLI:

~~~sh
npm install --global cf@latest
~~~

Install project dependencies:

~~~sh
npm install
~~~

## 2. Create the D1 database

Run:

~~~sh
cf d1 create --name doplk-chat
~~~

Copy the database UUID from the result. Open \`cloudflare.config.ts\` and change:

~~~ts
DB: bindings.d1({ name: "doplk-chat" }),
~~~

to:

~~~ts
DB: bindings.d1({
  id: "PASTE_THE_D1_DATABASE_UUID_HERE",
  name: "doplk-chat"
}),
~~~

Do not leave the example text in the config. Then apply the initial schema:

~~~sh
cf d1 migrations apply YOUR_D1_DATABASE_UUID
~~~

This creates the \`threads\` and \`messages\` tables.

## 3. Create a Turnstile widget

Create a Turnstile widget in the Cloudflare dashboard. Add your final Worker hostname to its allowed hostnames. The default URL will be:

~~~text
https://doplk.YOUR_WORKERS_SUBDOMAIN.workers.dev
~~~

The widget action used by the site is \`send_message\`.

After creating the widget, save these values as Worker secrets. Do not put the secret key in GitHub.

~~~sh
cf workers secrets update TURNSTILE_SITE_KEY --worker doplk
cf workers secrets update TURNSTILE_SECRET --worker doplk
~~~

The CLI prompts for each value and masks input.

## 4. Configure the admin identity

First create the Cloudflare Access application as described in Step 6. From that application, copy its **Application Audience (AUD) Tag**. Also note your Cloudflare Zero Trust team domain, for example `your-team.cloudflareaccess.com`.

Save these three values as Worker secrets:

~~~sh
cf workers secrets update ADMIN_EMAIL --worker doplk
cf workers secrets update ACCESS_TEAM_DOMAIN --worker doplk
cf workers secrets update ACCESS_AUD --worker doplk
~~~

Enter the exact allowed email, team domain, and AUD tag when prompted. The Worker verifies the `Cf-Access-Jwt-Assertion` signature, issuer, audience, expiry and email before serving any admin page or admin API.

## 5. Deploy

From the repository folder:

~~~sh
npm run deploy
~~~

Cloudflare prints the deployed \`workers.dev\` URL. The public chat is at the root URL.

## 6. Protect the inbox with Cloudflare Access

In Cloudflare Zero Trust:

1. Open **Access → Applications** and add a **Self-hosted** application.
2. Set the application hostname to your Worker's \`workers.dev\` hostname.
3. Set the application path to \`/admin*\`.
4. Add an **Allow** policy that includes only the same exact email address stored in \`ADMIN_EMAIL\`.
5. Save the application.

The \`/admin*\` path covers the panel at \`/admin\`, its scripts/styles, and the private \`/admin-api/*\` endpoints. The Worker also checks the Access identity again using \`ctx.access\` and rejects any email that does not exactly match \`ADMIN_EMAIL\`.

Do not create an Access application that covers the entire hostname, or visitors will be asked to sign in to use the public chat.

## 7. Media files

Add your files directly to the GitHub repository in:

- \`public/media/background.mp4\`
- \`public/media/music.mp3\`

Then push the commit and deploy again. The video loops silently in the background. Visitors must tap **Enable music** before audio starts.

## 8. Local development

~~~sh
npm run dev
~~~

For local chat sending, create a Turnstile widget that allows \`localhost\` and set its keys in a local \`.dev.vars\` file. Never commit that file.

~~~text
TURNSTILE_SITE_KEY="your-local-site-key"
TURNSTILE_SECRET="your-local-secret-key"
ADMIN_EMAIL="your-authorized-email"
~~~

The local admin route also requires an Access identity. Use a Cloudflare Access-protected deployed URL for admin testing.

## Security behavior

- Visitor sessions are anonymous UUIDs held in that visitor's browser storage; no visitor account is created.
- Turnstile is verified server-side for every visitor message. The server requires a successful result, the \`send_message\` action, and the current request hostname.
- Visitor sends have a five-second per-session cooldown and a 1000-character message limit.
- The admin UI and its API require Cloudflare Access and an exact \`ADMIN_EMAIL\` match.
- Messages are stored in D1. A visitor can resume their own chat on the same browser/device; clearing browser storage loses that session ID.
