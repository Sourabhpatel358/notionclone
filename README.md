# NotionClone

A lightweight Notion-like workspace built with **Next.js** that supports the core Notion experience (pages, blocks, basic collaboration-ready structure), **AI-assisted document creation**, and a simple **Publish** feature to make pages publicly available.

This README contains a quick project overview, how to run it locally, environment variables, folder layout, and the standard cloning & setup process.

---

## 🔎 Project overview

NotionClone aims to give you the familiar Notion experience with minimal setup:

* Rich pages composed of blocks (text, headings, lists, images, code blocks).
* Nested pages and simple page navigation.
* Markdown import/export.
* AI document generation: ask an AI to create or expand content inside a page (powered by your choice of LLM via API key).
* Publish feature: turn any page into a publicly accessible URL (simple static or server-side published page with a slug).
* Built with Next.js (App Router), React, and TailwindCSS (or your CSS stack of choice).

> Designed to be a starter / foundation — add realtime collaboration, databases, or advanced permissions on top.

---

## ✨ Key features

* Page editor with block-based editing (rich text, headings, lists, code snippets).
* Page tree / sidebar for navigation.
* Create, rename, move, and delete pages.
* AI assistant to `Generate`, `Summarize`, or `Expand` content in a page.
* Publish page: generate a public slug and serve the page to unauthenticated visitors.
* Export page as Markdown / HTML.

---

## 🛠 Tech stack

* **Framework:** Next.js (App Router)
* **Frontend:** React, TailwindCSS (optional)
* **AI:** OpenAI (or any provider with compatible API) — configurable via env.
* **Database:** Configurable (SQLite for dev, Postgres / Mongo in production). Use `DATABASE_URL`.
* **Auth (optional):** NextAuth / Clerk / custom JWT
* **Deployment:** Vercel, Netlify, or any Node-friendly host

---

## 🚀 Standard cloning & setup process

Run these commands to clone and start the project locally.

```bash
# 1. Clone the repo
git clone https://github.com/<your-org>/notion-clone.git
cd notion-clone

# 2. Install dependencies (using pnpm / npm / yarn)
npm install
# or
# pnpm install
# yarn install

# 3. Copy env example and set secrets
cp .env.example .env.local
# Edit .env.local and fill in values (see .env.example section below)

# 4. Run database migrations (if using Prisma)
# npx prisma migrate dev --name init

# 5. Start dev server
npm run dev

# 6. Open app
# Visit http://localhost:3000
```

> If your project uses a different package manager, replace the install and run commands accordingly.

---

## ⚙️ Environment variables (.env.example)

Provide these environment variables in your `.env.local`:

```
# Next.js
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXTAUTH_URL=http://localhost:3000

# Database
DATABASE_URL=sqlite:./dev.db
# or for Postgres
# DATABASE_URL=postgresql://user:pass@localhost:5432/notion_clone

# AI provider (OpenAI example)
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxx
OPENAI_MODEL=gpt-4o-mini

# Optional: Vercel/KV, S3 for images
STORAGE_PROVIDER=s3
S3_BUCKET=my-bucket
S3_REGION=ap-south-1
S3_KEY=xxxx
S3_SECRET=xxxx

# Publish feature settings
PUBLISH_SECRET=some-secret-if-you-want
```

---

## 🧭 How AI document generation works (example)

1. Select or create a page in the editor.
2. Click the **AI Assist** button and choose `Create document`, `Expand`, or `Summarize`.
3. The UI opens a small prompt modal where you enter a short instruction (e.g. "Write a 3-paragraph product spec about a to-do app").
4. The frontend sends the prompt to the server (`/api/ai/generate`) — which uses `OPENAI_API_KEY` (or other provider) to request content.
5. The API returns generated text which is inserted into the page as blocks.

**Security & cost note:** calls to the AI provider should be done server-side to keep the key secret and to enforce rate limits and quotas.

---

## 🌍 Publish feature

The Publish feature converts a page into a public route with a friendly slug.

Basic flow:

1. Click **Publish** on a page.
2. The server creates a record: `{ pageId, slug, publishedAt, public: true }`.
3. The published page is available at `https://your-app.com/p/<slug>` (or `/public/<slug>` depending on routing).
4. Use incremental static regeneration (ISR) or server-side rendering to serve the published page for speed and SEO.

Example publish API call:

```http
POST /api/pages/publish
Content-Type: application/json

{ "pageId": "abc123", "slug": "my-awesome-post" }
```

The API returns the public URL:

```json
{ "url": "https://localhost:3000/p/my-awesome-post" }
```

---

## 📁 Suggested folder structure

```
/ (root)
├─ app/             # Next.js App Router pages and layout
│  ├─ (editor)/     # editor UI
│  └─ p/            # public published pages route
├─ components/      # shared components (Editor, Sidebar, Block types)
├─ lib/             # api wrappers, db clients, AI client
├─ prisma/ or db/   # schema & migrations (if using prisma)
├─ public/          # static assets
├─ scripts/         # helpers, migrations
├─ .env.example
└─ README.md
```

---

## ✅ Dev tips & recommended packages

* Editor: `slate`, `remirror`, or `prosemirror` are common foundations for block-based editors.
* State/Sync: `zustand` / `jotai` / `react-query` for local state and server sync.
* DB ORM: `prisma` (Postgres/SQLite) or `mongoose` (MongoDB).
* Image uploads: `@aws-sdk/client-s3` or `aws-sdk` + presigned uploads.
* AI: `openai` official SDK or a small HTTP wrapper.

---

## 🧪 Tests

Add unit tests for the editor helpers, AI API wrapper (mocking the provider), and the publish endpoint. Example command:

```bash
npm run test
```

---

## 🔒 Security

* Always keep the AI API key and DB credentials in environment variables.
* Rate-limit AI requests (to avoid runaway costs).
* Validate user input on server endpoints (publish, update page) and check auth.
* When publishing pages publicly, ensure you only expose the fields you intend.

---

## 🤝 Contributing

1. Fork the repo
2. Create a branch: `git checkout -b feature/some-cool-thing`
3. Commit your changes: `git commit -m "feat: add..."`
4. Push branch: `git push origin feature/some-cool-thing`
5. Open a pull request

---

## 📝 License

MIT — feel free to reuse and build on this starter.

---

If you'd like, I can also:

* Generate a `.env.example` file for you.
* Scaffold a minimal `pages/api/ai/generate` endpoint that calls OpenAI (server-side).
* Create a minimal editor page using `slate` or `remirror`.

Tell me which of those you'd like next and I will scaffold it.
