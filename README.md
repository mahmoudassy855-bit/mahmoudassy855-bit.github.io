# Mahmoud Abdelshafi — portfolio site

One page, English. Plain HTML, CSS and JavaScript. No framework, no build step, no database, no external fonts or libraries.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page: hero, about, skills, projects, education, contact |
| `styles.css` | All the styling, light and dark theme, mobile layout |
| `script.js` | Theme toggle, scroll-in animation, copy-email button |
| `portrait.jpg` | Your photo, used in the header and at the top of the hero |

Open `index.html` in any browser to see it. Everything is relative, so it works from a folder or from a web server.

## Put it online free with GitHub Pages

You need a GitHub account. You already have one: `mahmoudassy855-bit`.

### 1. Create the repository

1. Go to https://github.com/new
2. **Repository name:** `mahmoudassy855-bit.github.io` (exactly this, with your username)
3. Set it to **Public**
4. Do not add a README, .gitignore or licence
5. Click **Create repository**

Naming it this way makes the address short: `https://mahmoudassy855-bit.github.io`

### 2. Upload the three files

1. On the new repository page click **uploading an existing file** (or **Add file → Upload files**)
2. Drag in `index.html`, `styles.css`, `script.js` and `portrait.jpg` (and `README.md` if you want the repo to have a description)
3. Click **Commit changes**

The files must sit in the top level of the repository, not inside a folder.

### 3. Turn on Pages

1. Go to **Settings** (top of the repository)
2. In the left sidebar click **Pages**
3. Under **Build and deployment → Source** choose **Deploy from a branch**
4. Branch: **main**, folder: **/ (root)**, then **Save**
5. Wait 1–2 minutes, refresh the page. The link appears at the top of that screen.

Your site is now at: `https://mahmoudassy855-bit.github.io`

Put that link on your CV, in job applications and in your LinkedIn profile.

### Updating the site later

1. Open the repository on GitHub
2. Click the file, then the pencil icon to edit, then **Commit changes**
3. Wait about a minute and refresh your site

## Notes

- To change the photo later, replace `portrait.jpg` with a square image and keep the same file name.
- The phone number, email and links are in `index.html`. Search for `mahmoudassy855@gmail.com` to find the contact block.
- Colours are defined once at the top of `styles.css` in `:root` (light) and `[data-theme="dark"]`.
- The project cards are written to describe the work honestly: the two shop projects run locally with demo data, and the Dr Rawda design is a mockup only. Keep that wording if you edit them.
