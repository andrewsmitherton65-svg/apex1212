# apex1212

A React + Vite mental performance coaching app.

## Run locally

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the app:
   ```bash
   npm run dev
   ```
3. Open in your browser:
   ```
   http://localhost:4173
   ```

## Make it accessible to anyone with a link

### Best option: deploy it

For a permanent public URL, deploy the app to a static hosting provider:

- Vercel: https://vercel.com/new
- Netlify: https://app.netlify.com/start
- Cloudflare Pages: https://dash.cloudflare.com/pages

Push this repo and connect it to one of those services. They will give you a public link anyone can use.

### Temporary public access from your machine

If you want a quick public URL while your computer is running the app, use a tunnel service.

Example with `localtunnel`:

```bash
npm install --save-dev localtunnel
npm run dev
npx localtunnel --port 4173
```

That will give you a URL like `https://abcd1234.loca.lt` that you can share.

> Note: anyone with that shared link can use the app while your machine and dev server are running.

