# isarfraz.github.io

Personal academic website. Plain HTML and CSS — no build step, no dependencies,
no framework. Edit `index.html`, push, done.

---

## Part 1 — Put it online (about 5 minutes)

GitHub gives every user one free site at `username.github.io`. Because your
GitHub username is `isarfraz`, your site will live at **https://isarfraz.github.io**.

### Step 1. Create the repository

1. Go to [github.com/new](https://github.com/new)
2. **Repository name:** `isarfraz.github.io` — this exact name matters. It must
   match your username followed by `.github.io`, or the site won't be served at
   the root URL.
3. Set it to **Public**. (Private repos need a paid plan for Pages.)
4. Do **not** check "Add a README" — you already have one.
5. Click **Create repository**.

### Step 2. Upload the files

**The no-terminal way (easiest):**

1. On your new empty repo page, click **uploading an existing file**.
2. Drag in `index.html`, `404.html`, `README.md`, and the `assets` folder.
3. Type a commit message like "Initial site" and click **Commit changes**.

> One catch: GitHub's web uploader silently skips dotfiles, so `.nojekyll`
> won't make it. You don't strictly need it for this site — skip it, or add it
> later via **Add file → Create new file**, naming it `.nojekyll` and leaving it
> empty.

**Or with git, from the folder containing these files:**

```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/isarfraz/isarfraz.github.io.git
git push -u origin main
```

If it asks for a password, GitHub wants a **personal access token**, not your
account password — create one at Settings → Developer settings → Personal access
tokens → Fine-grained tokens, with "Contents: read and write" on this repo.

### Step 3. Turn on Pages

Usually this happens automatically for a `username.github.io` repo, but check:

1. In your repo, go to **Settings → Pages** (left sidebar).
2. Under **Build and deployment**, set Source to **Deploy from a branch**.
3. Branch: **main**, folder: **/ (root)**. Click **Save**.

### Step 4. Wait, then visit

The first deploy takes 1–2 minutes. Watch progress in the **Actions** tab —
a green check means it's live. Then open:

**https://isarfraz.github.io**

If you get a 404, give it another minute and hard-refresh (Cmd/Ctrl + Shift + R).
GitHub caches aggressively.

---

## Part 2 — Filling in your content

Everything lives in `index.html`. Open it in any text editor and search for
`EDIT` or `[` — every placeholder is wrapped in square brackets and
highlighted in yellow on the page, so nothing hides from you.

### The yellow highlights

Placeholder text is wrapped like this:

```html
<span class="todo">[Lab / advisor name]</span>
```

Replace the whole thing — tag included — with your real text:

```html
Kowalski Lab
```

When every `class="todo"` span is gone, the yellow highlighting disappears on
its own. That's your progress bar.

### Adding a publication

Find the `<!-- ▼ COPY ONE <li class="entry"> BLOCK PER PAPER ▼ -->` marker in
the Publications section. Copy one `<li class="entry">…</li>` block, paste it
below, and edit. Keep `<span class="me">Sarfraz I</span>` around your own name —
that's what makes it bold. Delete any `<span class="tag">` you don't have a link
for.

Same pattern for talks, teaching entries, and research cards — each section has
a marked, repeatable block.

### Your photo and CV

See `assets/README.txt`. Short version: drop `photo.jpg` and `CV.pdf` into
`assets/`, then swap one line in `index.html` to show the photo. The CV links
already point to the right place.

### Restyling

The top of the `<style>` block has a `:root` section with every color and font
in one place. Change `--accent` to recolor the whole site — it currently uses a
deep crimson. A few alternatives:

| Look | Value |
|---|---|
| Navy | `#1b3b6f` |
| Teal | `#0f6b6b` |
| Forest | `#2d5540` |
| Slate (understated) | `#4a4a4a` |

Dark mode is automatic — it follows the visitor's system setting, and the
`@media (prefers-color-scheme:dark)` block right below `:root` controls it.

### Previewing before you push

Just double-click `index.html` — it opens in your browser and works fully
offline. No server needed.

---

## Part 3 — Nice-to-haves, later

- **Custom domain.** If you buy e.g. `irzamsarfraz.com`, add a file named
  `CNAME` containing just the domain, then point a CNAME DNS record at
  `isarfraz.github.io`. Settings → Pages has a field for this too.
- **Google Scholar.** Once the site is live, add the URL to your Scholar profile
  and your BU directory page — that's most of what makes it findable.
- **Analytics.** Skip Google Analytics; a privacy-friendly option like
  [GoatCounter](https://www.goatcounter.com) is one script tag and free for
  personal sites.
- **A blog.** If you later want dated posts, that's the point at which a static
  site generator (Jekyll, Hugo, Quarto) starts to earn its complexity. Quarto is
  the natural pick for a bioinformatician — it renders R and Python notebooks
  directly.

---

## File map

```
index.html          the entire site — all content and styling
404.html            shown for bad URLs
.nojekyll           tells GitHub to serve files as-is (no Jekyll processing)
assets/
  README.txt        where to put your photo and CV
  photo.jpg         ← you add this
  CV.pdf            ← you add this
```
