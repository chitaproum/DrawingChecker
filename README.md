# Drawing Checker

A browser-only tool that checks construction shop drawings (PDF) and marks them up like a hand-checked set.

- Yellow highlight = item read and checked
- Red circle / X with a comment = problem found
- Manual tools: highlight, circle, cloud, pen, X, note, undo
- Full screen button for the drawing viewer (Esc to exit)
- Zoom: Ctrl + mouse wheel (or trackpad pinch) on a computer, two-finger pinch on a tablet or phone; hold the mouse wheel button and drag to pan; Fit button resets the view
- Responsive layout for computer, tablet and phone
- Download PDF (marked sheets plus a findings page) or Download HTML (a single self-contained report file) once the check is done

The PDF is read in the browser with pdf.js and is never uploaded anywhere.

## Login (only you)

The page starts locked and shows a "Sign in with Google" screen. After you sign in, it checks the Google account's email against the
`ALLOWED` list near the end of the script in `index.html` (currently one address). Any other account is signed out again.
To allow someone else, add their address to that list and add them as a test user in Google Cloud (Audience -> Test users).
Signing in also connects your Google Drive, and stays valid for about an hour or until you close the tab. Use "Sign out" to end it early.

Important limit: this is a lock in the web page itself, and the page's code is public on GitHub Pages. It keeps your Drive data safe
(that needs your Google account) and stops casual visitors, but it cannot hide the page's code. For a truly private site, put the site
behind Cloudflare Access or host it on a private service.

## Project folders in Google Drive (optional)

The left panel lists recently checked files (kept on this device) and your project folders (kept in your Google Drive).
Projects are folders inside a "Drawing Checker" folder that the page creates in your Drive. Select a project and every PDF you check
is saved into it, and "Save marked PDF to Drive" stores the marked-up result. Click a saved PDF to check it again.

The page only asks for the `drive.file` permission, so it can see only files and folders it created itself. A folder you made by
hand in Drive will not appear; create the project from the page instead (New project box, then Add).

This copy already contains the Google client ID for https://chitaproum.github.io, so you can just press "Connect Google Drive".
The steps below are only needed if you want to use a different Google project or site address.

One-time setup (about 5 minutes):

1. Go to https://console.cloud.google.com and create a project (or pick one).
2. APIs & Services -> Library -> enable "Google Drive API".
3. APIs & Services -> OAuth consent screen: choose External, fill in the app name and your email, and add your Google account as a test user.
4. APIs & Services -> Credentials -> Create credentials -> OAuth client ID -> Web application.
5. Under "Authorized JavaScript origins" add your site address, for example `https://<your-username>.github.io` (no path, no trailing slash).
6. Copy the client ID, open the site, press "Setup" in the Project folders box, paste it, Save, then press "Connect Google Drive".

Google sign-in lasts about an hour, so press Connect again on your next visit. The client ID is stored only in your browser.
This feature needs the GitHub Pages (or any normal web) version, not the preview inside Claude.

## Run it on GitHub Pages

1. Create a new repository on GitHub.
2. Upload `index.html` (and this README) to the repository root.
3. Go to Settings -> Pages, set Source to "Deploy from a branch", pick `main` and `/ (root)`, then Save.
4. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

You can also open `index.html` directly in a browser. An internet connection is needed to load pdf.js (cdnjs) and the handwriting font (Google Fonts).

## Current checks (version 4)

- Bar schedule: Nr x length = total length, unit weights, per-diameter and grand totals, missing bar marks
- Plan callouts: lengths not in the schedule, callouts without a quantity, schedule bars with no callout (heuristic)
- Title block and notes: conflicting dates or status, blank cover values, typos, levels with 3 decimals

- Dimension chains (parts add up to the overall), drawing numbers vs detail tags and revision, member names, project reference, dates (valid and consistent across sheets), column schedule vs plan labels, spelling by consistency across the set
- Markup: yellow = checked OK, red = error with a comment; Delete tool and pen colour picker

Not yet checked: scanned PDFs (no text layer) and geometry that is not in the text layer.
Not a substitute for engineer review.
