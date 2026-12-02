# Blind Chess Trainer: self-hosted version

This folder is the whole app. Host it on any static web host, open it on your phone, and add it to your home screen.

## 1. Add the two library files (needed for offline use)

Download these two files and put them in the `lib` folder with exactly these names:

| Save as | Download from |
|---|---|
| `lib/chess.min.js` | https://cdnjs.cloudflare.com/ajax/libs/chess.js/0.10.3/chess.min.js |
| `lib/stockfish.js` | https://cdnjs.cloudflare.com/ajax/libs/stockfish.js/10.0.2/stockfish.js |

Open each link on a computer and use **File > Save Page As** (or right-click > Save As).

You can skip this step: the app then loads both files from the internet instead. It works the same, but it won't work offline the first time.

## 2. Put it online with GitHub Pages (free)

1. Sign in at github.com and create a new **public** repository, e.g. `chess-trainer`.
2. On the repository page click **Add file > Upload files**. Drag in everything from this folder (`index.html`, `sw.js`, `manifest.webmanifest`, and the `icons` and `lib` folders), then click **Commit changes**.
3. Go to **Settings > Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two your app is live at `https://<your-username>.github.io/chess-trainer/`.

Netlify Drop (https://app.netlify.com/drop) and Cloudflare Pages work too: drag this folder onto the page. A home server works as well; serve the folder over HTTPS (needed for the offline cache and the home-screen app).

## 3. Install it on your phone

Open your new URL on the phone, then:

- **iPhone (Safari):** Share > **Add to Home Screen**
- **Android (Chrome):** ⋮ > **Add to Home screen** / **Install app**

It opens full-screen like a normal app. After the first load (with the lib files present) it also works offline.

## Updating it later

1. Upload the new `index.html` over the old one.
2. In `sw.js`, change `const VERSION = 'trainer-v1';` to `'trainer-v2'` (and so on) and upload that too.
3. Close and reopen the app on your phone, twice if needed, to pick up the new version.

## Notes

- Opening `index.html` directly from your computer's files (a `file://` address) won't run the engine; it has to be served from a web address.
- Stockfish runs on the phone itself. It thinks for about 1.5 seconds a move, so the phone may warm up during long sessions.
- Rook + minor piece endings: positions 4 and 5 are left out of this version because they turned out to be draws, not traps. Replacements are coming.
