![Uploading Screenshot 2026-05-24 at 8.05.23 PM.png…]()
# 🚀 Build Your Personal Portfolio Website

### A step-by-step workshop — no coding experience required

By the end of this workshop you will have a live personal portfolio website hosted for free on the internet.

**Tools needed:** A laptop, a browser, and a free GitHub account (we'll create it together)  
**Cost:** $0

---

## Before you start

You need three free accounts. Create them now if you don't have them:

| Tool                      | What it's for                          | Link                                              |
| ------------------------- | -------------------------------------- | ------------------------------------------------- |
| Lovable AI                | Builds your website from a text prompt | [lovable.dev](https://lovable.dev/invite/CAQ3OL3) |
| ChatGPT / Claude / Gemini | Fills in your JSON profile config      | Your choice                                       |
| GitHub                    | Hosts your website for free            | [github.com](https://github.com)                  |

---

## Step 1 — Generate your profile JSON

Before touching Lovable, you need to gather your content. We use a JSON template as a structured "brief" that you'll hand to an AI.

**1a.** Open your favourite LLM (ChatGPT, Claude, Gemini — any works).

**1b.** Paste this message:

```
Fill in the following JSON template with my personal information.
I will answer your questions. Ask me one section at a time, starting with identity.

{
  "identity": {
    "name": "",
    "role": "",
    "location": "",
    "tagline": "",
    "contact_email": "",
    "photo_url": ""
  },
  "mission": {
    "headline": "",
    "body": ""
  },
  "skills": [],
  "social": {
    "linkedin": "",
    "github": "",
    "other": ""
  },
  "projects": [
    {
      "title": "",
      "subtitle": "",
      "tags": [],
      "overview": "",
      "what_you_did": "",
      "interesting_detail": "",
      "outcome": ""
    }
  ],
  "style": {
    "vibe": "",
    "color_palette": "",
    "font_preference": ""
  }
}
```

**1c.** Answer the LLM's questions. Add as many projects as you have — even just one is fine.

**1d.** At the end, ask the LLM: _"Now give me the completed JSON in a single code block."_

**1e.** Copy the full JSON and save it somewhere (Notes app, a text file — anywhere).

> 💡 **Tip:** Don't have a photo URL yet? Use a LinkedIn profile photo link or leave it blank for now — you can add it later.

---

## Step 2 — Build your site with Lovable

**2a.** Go to [lovable.dev](https://lovable.dev/invite/CAQ3OL3) and sign up for a free account. <img width="134" height="124" alt="Screenshot 2026-05-24 at 8 05 44 PM" src="https://github.com/user-attachments/assets/e73a1910-8610-4c74-b751-79d68f88731d" />

or using emergent ai: https://app.emergent.sh/register?ref=japl913068 


**2b.** Click **"New project"**.

**2c.** In the chat box, paste this prompt — replacing the `[PASTE YOUR JSON HERE]` with your JSON from Step 1:

```
Build me a personal portfolio website using a single HTML file
(vanilla HTML, CSS, and JavaScript — no frameworks, no build tools).
The file should be fully self-contained and openable in any browser.

Use the following JSON as the content and style guide for the site.
Build sections for: hero, about/mission, skills, projects, and contact.
Make it modern, clean, and fully responsive.

[PASTE YOUR JSON HERE]
```

**2d.** Hit send and wait ~60 seconds. Lovable will generate a preview.

**2e.** Look at the preview. If something looks off, type a follow-up in the chat, for example:

- _"Make the hero section darker"_
- _"Add my photo to the about section"_
- _"Make the project cards bigger"_

Keep iterating until you're happy with the basic layout.

> 💡 **Tip:** Don't try to perfect everything now. Get the structure right first — colours and details can be tweaked later.

---

## Step 3 — Add your resume

Once you have a layout you like, you can give Lovable your resume to make the content richer and more accurate.

**3a.** Prepare your resume as a PDF or copy-paste the plain text.

**3b.** In Lovable's chat, type:

```
Here is my resume. Use it to update the skills, experience,
and projects sections of the website with more accurate details.
Keep the same visual design.

[PASTE RESUME TEXT HERE]
```

Or if uploading a PDF is supported, attach it directly.

**3c.** Review the updates. Ask Lovable to fix anything that looks wrong.

---

## Step 4 — Download your HTML file

**4a.** In Lovable, look for an **Export** or **Download** button (usually top right).

**4b.** Download the project. It will give you either:

- A single `index.html` file, or
- A zip folder containing `index.html` plus any assets

**4c.** Open the file in your browser locally to confirm it looks right — just double-click `index.html`.

> ⚠️ **If you get a zip file:** Unzip it. The main file you need is called `index.html`. Keep all the files together in the same folder.

---

## Step 5 — Create your GitHub account

GitHub is where your website will live for free. It's also the industry-standard tool for sharing code.

**5a.** Go to [github.com](https://github.com) and click **Sign up**.

**5b.** Choose a username — this will appear in your website URL, so pick something clean:

- ✅ `japleen-kaur` → `japleen-kaur.github.io`
- ✅ `japleeenk` → `japleeenk.github.io`
- ❌ Avoid numbers or random characters if you can

**5c.** Verify your email address when GitHub sends you a confirmation.

---

## Step 6 — Upload your site to GitHub

**6a.** Once logged in, click the **+** icon (top right) → **New repository**.

**6b.** Name the repository exactly:

```
YOUR-USERNAME.github.io
```

For example: `japleen-kaur.github.io`

> ⚠️ The name must match your username exactly or GitHub Pages won't work.

**6c.** Set it to **Public**.

**6d.** Check **"Add a README file"**.

**6e.** Click **Create repository**.

**6f.** Inside the repository, click **"Add file"** → **"Upload files"**.

**6g.** Drag and drop your `index.html` file (and any other files from the zip, if applicable).

**6h.** Scroll down and click **"Commit changes"**.

---

## Step 7 — Enable GitHub Pages

**7a.** In your repository, click **Settings** (top navigation bar).

**7b.** Scroll down to the **Pages** section in the left sidebar.

**7c.** Under **Branch**, select `main` and click **Save**.

**7d.** Wait 1–2 minutes. GitHub will show you a green banner with your live URL:

```
https://YOUR-USERNAME.github.io
```

**7e.** Open the link — your portfolio is live on the internet! 🎉

---

## Step 8 — Share & iterate

**Your site is live.** Now:

- Copy your URL and add it to your **LinkedIn profile** (Under "Website" in your intro)
- Add it to your **resume** header
- Share it in the workshop chat!

Whenever you want to update the site, just repeat Steps 2–4, then re-upload the new `index.html` to GitHub (it will overwrite the old one automatically).

---

## Troubleshooting

| Problem                  | Fix                                                                       |
| ------------------------ | ------------------------------------------------------------------------- |
| Site shows a blank page  | Make sure your file is named exactly `index.html`                         |
| GitHub Pages not showing | Wait 2–3 minutes and hard-refresh (Ctrl+Shift+R)                          |
| Images not loading       | Use hosted image URLs (e.g. from LinkedIn or Imgur), not local file paths |
| Lovable export is a zip  | Unzip it and upload all files together to GitHub, not just the HTML       |
| URL not working          | Double-check your repo name matches `YOUR-USERNAME.github.io` exactly     |

---

## What to do after the workshop

- [ ] Add a real headshot (upload to [imgur.com](https://imgur.com) and use the link)
- [ ] Add a testimonial from a professor, manager, or teammate
- [ ] Connect a custom domain (e.g. `japleen.dev`) — costs ~$12/year via Namecheap or Google Domains
- [ ] Add your site to your email signature

---

_Workshop created with ❤️ — feel free to share this README with anyone who wants to build their portfolio._
