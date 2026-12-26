# Welcome to your Lovable project

## Project info

**URL**: https://lovable.dev/projects/1169db3a-30f3-49bc-bd0b-9cda42ae0ebe

## How can I edit this code?

There are several ways of editing your application.

**Use Lovable**

Simply visit the [Lovable Project](https://lovable.dev/projects/1169db3a-30f3-49bc-bd0b-9cda42ae0ebe) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with:

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

## How can I deploy this project?

### Cloudflare Workers

The repository includes `wrangler.jsonc` to serve Vite's `dist` directory as
static assets, with an `index.html` fallback for navigation.

Connect the repository in Cloudflare Workers Builds and use:

- Root directory: `/` (repository root)
- Build command: `bun run build`
- Deploy command: `npx wrangler deploy`
- Worker name: `portfolio-v2` (must match `wrangler.jsonc`)

Commit and push `package.json`, `vite.config.ts`, and `wrangler.jsonc` before
retrying deployment. The Vite configuration uses `@vitejs/plugin-react` rather
than the SWC plugin to avoid the native SWC binding failure seen in the
Cloudflare build environment.

For the contact form, configure these build variables in Cloudflare before
building: `VITE_EMAILJS_SERVICE_ID`, `VITE_EMAILJS_TEMPLATE_ID`, and
`VITE_EMAILJS_PUBLIC_KEY`. `VITE_ADMIN_EMAIL` is optional. Vite embeds `VITE_`
variables in the public client bundle; use only client-safe values.

To verify locally, run `bun install` followed by `bun run build`.

### Lovable

Simply open [Lovable](https://lovable.dev/projects/1169db3a-30f3-49bc-bd0b-9cda42ae0ebe) and click on Share -> Publish.

## Can I connect a custom domain to my Lovable project?

Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

Read more here: [Setting up a custom domain](https://docs.lovable.dev/features/custom-domain#custom-domain)
