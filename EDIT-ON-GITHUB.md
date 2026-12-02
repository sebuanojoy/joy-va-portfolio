# Editing your portfolios straight on GitHub

Your VA portfolio, Her portfolio and personal hub now save to GitHub on their own,
just like your Written by Joy blog. No more uploading index.html every time.

## One-time setup (5 minutes)

1. Upload the new files from these zips to each repository (replace index.html, and add the `assets` folder).
2. Make a GitHub key:
   GitHub → your photo → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token.
   - Repository access: "Only select repositories" → pick joy-va-portfolio, her-portfolio (and your hub repo).
   - Permissions → Repository permissions → **Contents: Read and write**.
   - Copy the key (starts with `github_pat_`). You can reuse your Written by Joy key if you add these repos to it.

## Editing

1. Open your live site and add `#edit` to the end of the address, e.g.
   https://sebuanojoy.github.io/joy-va-portfolio/#edit
2. Paste your key once. Tick "Remember me" on your own device.
3. Tap the Edit (pencil) button, change anything (words, links, experiences, samples, photos, videos), then **Save**.
4. Visitors see the changes in about 1–2 minutes (GitHub needs a moment to rebuild the site).

- Uploaded photos/videos/PDFs go into the repo's `assets` folder automatically (max ~90 MB per file).
- "Lock editing" in the edit bar forgets the key on that device.
- Your key is never written into the website. Only your browser keeps it.
- Visitors never see the Edit button.

## Important
From now on, edit on the GitHub sites. Edits made in the Claude artifact version don't copy over to GitHub by themselves.

## The blog link
The "Written by Joy" cards and buttons use https://sebuanojoy.github.io/Written-by-Joy/ .
To change it: Edit → Connect page (VA/Her) or the edit panel's Links tab (hub) → "Written by Joy (blog) link". Leave it empty to hide the cards.

## New: share previews and the one-page summary (VA and Her portfolios)
Upload these extra files to the ROOT of each repo, next to index.html:
- joy-va-portfolio: `Joy-Sebuano-VA-One-Page.pdf` and `preview.jpg`
- her-portfolio: `Joy-Sebuano-Media-One-Page.pdf` and `preview.jpg`

`preview.jpg` is the picture that shows when someone shares your link (Messenger, LinkedIn, WhatsApp, etc.).
The "Download one-page summary" link on each home page opens the PDF. To update a PDF later, upload a new file with the same name.
Chat apps remember old previews, so if one looks stale, re-scrape the link (Facebook: developers.facebook.com/tools/debug).
The rate ($3/hour) and availability text are editable in edit mode on the home page.
