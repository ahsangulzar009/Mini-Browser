# Mini Browser

A browser, not a website builder. It runs in a tab and reads a small web that anyone can publish
to: an address bar, links, Back and Forward, per-person history, search, and Publish.

## What it does

- **Address bar** — type `tidepool.zz` and the page opens with the author's own styling.
- **Links** — a click inside a page is a visit, not an iframe jump.
- **Back / Forward** — instant, from memory; a new visit clears Forward.
- **History** — per person: where they went, how they got there, and when.
- **Search** — results in a dropdown as you type, matches highlighted.
- **Publish** — author, title, address and HTML; live and searchable immediately.

Two halves make it work: `backend/` holds the web (pages, people, visits) and `frontend/` is the
browser that reads it.

## How to use it

1. Pick who is browsing from the name in the top-right. History belongs to that person.
2. Type an address in the bar and press **Go** (or Enter).
3. Click links inside a page to move on; broken ones land on **Nowhere**.
4. **← / →** walk the trail you have made; going somewhere new clears Forward.
5. **History** opens a dialog — pick a person, see their trail, click a row to go there.
6. **Search** — start typing in the search box; results appear in a dropdown as you type.
7. **Publish** — give an author, title, address and HTML; the page opens for you right after.

---

## Run it

```bash
# 1. database
docker run -d --name smallweb -p 27017:27017 -v mongodb_data:/data/db mongo:7

# 2. backend → http://localhost:3001
cd backend && npm install && npm run seed && npm run start:dev

# 3. frontend → http://localhost:3000
cd frontend && npm install && npm run dev
```

`npm run seed` is repeatable — it rewrites the same sites at the same addresses. Defaults work
locally; override with `PORT`, `MONGO_URI` (backend) and `NEXT_PUBLIC_API_URL` (frontend).

---

## Tech

- **Frontend** — Next.js 16, React 19, Tailwind 4, shadcn/ui + Base UI, sonner toasts.
- **Backend** — NestJS 12, Mongoose.
- **Database** — MongoDB 7 (its text index powers search).

The backend exposes five routes (`/users`, `/visit` twice, `/sites/search`, `/sites/publish`); the
browser calls them through one file, `frontend/src/lib/api.ts`.

---

## How it works

The browser keeps **a list of pages you visited** (the `trail`) and **which one you are on**
(the `cursor`). A third value, `pending`, is the address that is loading right now. All three live
in `frontend/src/app/page.tsx`.

- **New address** — pages after your position are removed, the new page is added at the end, and
  you move to it. That is why Forward disappears.
- **Back / Forward** — only your position changes. The page is already saved, so it shows at once.
- **Nowhere** — an address that does not exist is saved in the list too, so Back and Forward move
  through it as well.
- **Change person** — the list is cleared, because history belongs to a person.

Pages written by strangers are shown in a locked box (an iframe) with `sandbox="allow-same-origin"`
and **no `allow-scripts`**. Their code cannot run, but their CSS still works. `allow-same-origin` is
only there so we can hear link clicks. Forms are blocked, and links like `javascript:` or `mailto:`
are ignored. The price: authors cannot add JavaScript.

**Why not `useRouter`?** Sites are rows in a database, not Next.js pages. Routing would keep the
same information in two places (the URL and the state) and lose the instant Back.

---

## Known limits

- The browser's own Back/Forward buttons do not move the list — use the arrows in the bar.
- Going back opens the page from the top again (scroll position is not kept).
- Search matches whole words only (`pool` works, `poo` does not).
- No accounts, tabs or images — the person is just a name from a list.

