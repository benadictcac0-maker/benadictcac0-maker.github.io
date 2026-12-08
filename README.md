# Links from my reels

Link-in-bio page: https://benadictcac0-maker.github.io/

- Visitors see every topic from the reels (heading, cover photo, link, copy button), searchable by name or #number.
- To edit: open the page, tap **Edit** at the bottom, **Sign in with Google** with the owner's Gmail. Then use **+** to add topics, the pencil to edit, arrows to reorder, bin to delete. Changes are live at once. **Log out** in the top bar when you're done on a shared device.
- Topics and uploaded photos live in Firebase project `bio-links-benadict` (Firestore: `site/main` holds the page as JSON, `images/*` holds uploaded photos). Only the owner's Gmail can write; that rule is in Firestore → Rules.
- `data.json` and `img/` in this repo are the starting copy and a fallback if Firebase can't be reached. **Backup** (in edit mode) downloads the current topics as JSON.
