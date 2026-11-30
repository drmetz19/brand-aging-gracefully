# Gracefully Aging: Beautycode Biohacking — web ebook

Versi web Buku 1 *Gracefully Aging Series* karya dr. Metz. Static site: `index.html` + `img/`, tanpa build.
Deploy: Cloudflare Workers static assets (`wrangler.jsonc`, Worker `aging-gracefully-blueprint`, alamat https://ebook.aginggracefully.online; `npx wrangler deploy`). Berkas yang tidak ikut diunggah ada di `.assetsignore`. `noindex` via `_headers` + `robots.txt` — konten berbayar. `vercel.json` hanya mengalihkan alamat lama aging-gracefully-blueprint.vercel.app ke alamat baru; hapus setelah Vercel dimatikan.
Pola desain: `DESIGN.md` (sama dengan Body Type Mapping). localStorage prefix `gab:`.
