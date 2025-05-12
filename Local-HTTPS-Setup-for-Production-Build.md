
> **Why this doc exists:** When testing the production build locally, secure cookies (e.g., NextAuth session tokens) were not being sent over plain HTTP, causing protected routes to fail. This guide explains how to serve your Next.js production build over HTTPS on `localhost` using **mkcert** and, optionally, a custom server script.


## ⚠️ Local‐Only HTTPS Scripts

* The `dev:https` and `serve:https` scripts leverage **mkcert** to generate a trusted certificate for **local development and testing only**.
* **Do not** use these scripts or certificates in real production. Instead, rely on proper TLS.

---

## 1. Prerequisites

* **Node.js** (>=14) installed.
* **mkcert** installed and local CA trusted (Ubuntu example):

  ```bash
  sudo apt update
  sudo apt install libnss3-tools mkcert

  # Install the local CA
  mkcert -install
  ```

## 2. Generating Local Certificates

In your project root, run:

```bash
mkcert localhost 127.0.0.1 ::1
```

This generates:

* `localhost+2.pem`       ⇢ Certificate
* `localhost+2-key.pem`   ⇢ Private key

## 3. Custom HTTPS Server Script (Optional)

If you need to test your **production build** (`next start`) over HTTPS, create a `server.mjs` at the project root:

```js
import { createServer } from 'https';
import { parse }        from 'url';
import next             from 'next';
import fs               from 'fs';

const dev = process.env.NODE_ENV !== 'production';
const app = next({ dev });
const handle = app.getRequestHandler();

app.prepare().then(() => {
  createServer(
    {
      key : fs.readFileSync(new URL('./localhost+2-key.pem', import.meta.url)),
      cert: fs.readFileSync(new URL('./localhost+2.pem',     import.meta.url)),
    },
    (req, res) => {
      const parsedUrl = parse(req.url, true);
      handle(req, res, parsedUrl);
    }
  ).listen(3000, (err) => {
    if (err) throw err;
    console.log(`> Listening on https://localhost:3000 [${dev ? 'dev' : 'prod'}]`);
  });
});
```

This serves your built app over HTTPS, ensuring secure cookies are honored in “prod” mode.

## 4. Update `package.json` Scripts

Add or adjust:

```json
{
  "scripts": {
    "start:https": "NODE_ENV=production node server.mjs",
    "serve:https": "npm run build && npm run start:https"
  }
}
```

* **`npm run serve:https`** ⇢ Build + serve production build over HTTPS.

## 5. Running Locally

1. Generate certs (once per machine):

   ```bash
   mkcert localhost 127.0.0.1 ::1
   ```
2. Build your app:

   ```bash
   npm run build
   ```
3. Serve over HTTPS:

   ```bash
   npm run start:https
   ```
4. Visit [https://localhost:3000](https://localhost:3000).

Secure cookies will now be sent properly, even for `next start` in production mode.

## 6. Discord OAuth Redirect URIs

When testing Discord-based authentication or role checks, add these redirect URIs in your Discord Developer Portal:

```
http://localhost:3000/api/auth/callback/discord
https://localhost:3000/api/auth/callback/discord
```

This ensures both HTTP and HTTPS flows complete the OAuth handshake correctly.

## 7. Update `.env` to Use HTTPS 

Make sure to update your environment variables in `.env.local` or `.env` to reflect the `https://localhost:3000` base URL when running with HTTPS. This is critical for OAuth providers and secure cookies.

```env
# .env.local

NEXTAUTH_URL=https://localhost:3000
```

If this is left as `http://localhost:3000`, **secure cookies will not be sent**, and you'll encounter issues like:

* Session not persisting across requests
* OAuth callback errors (e.g. Discord redirect mismatch)

---

 

*For more on mkcert, see: [https://github.com/FiloSottile/mkcert](https://github.com/FiloSottile/mkcert)*
