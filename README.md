# Xchange

A second-hand textbook exchange for students. Browse listings, filter by course and condition, post your own books, and draft a message to a seller.

**Live:** [hulax-xchange-campus.vercel.app](https://hulax-xchange-campus.vercel.app)

## What works

- Search, filter and sort listings by price and condition
- Add, save and delete your own listings, with input validation and HTML escaping
- Draft an exchange request you can copy and send yourself. Nothing is sent automatically.

The demo saves everything in your browser's local storage. There's no shared database or accounts yet, so other people won't see your listings. Don't put real contact details in it.

## Run it

The current app is a plain HTML, CSS and JavaScript site in `site/`:

```bash
python -m http.server 4173 --directory site    # http://localhost:4173
node --test tests/model.test.mjs
```

`vercel.json` deploys the `site/` folder as is. The original React and Express version is still in the repo (`src/`, `backend/`, `server.js`) for reference.

## Next

A shared database with university sign-in, seller verification, moderation and in-app messaging.

---

Built by [Rahul Khanke](https://portfolio.hulax.uk/) · [GitHub](https://github.com/HuLaxx)
