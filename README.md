# Priya Tharsini G P – Portfolio

Personal portfolio website of **Priya Tharsini G P**, a full stack AI engineer (B.Tech Artificial Intelligence and Data Science, CGPA 8.54) building LLM, RAG and agentic AI applications.

🌐 **Live site:** https://priyaprakash-1.github.io

## Features

- **Live agent demo:** an animation of my Meeting-to-Action-Items agent turning a transcript into tasks, owners, deadlines and reminders.
- **LinkedIn-style profile header:** animated gradient cover, typed role line and an "open to work" badge.
- **Photo viewer:** click the profile photo to open it in a larger popup.
- **Who viewed my profile:** a visitor board where people can sign their name and role. Names are entered by visitors themselves and are not verified.
- **Page view counter:** a badge showing total page views.
- **Animations:** count-up stats, scroll reveals, a timeline that fills as you scroll, and a glow that follows the cursor on project cards.
- **Responsive and accessible:** works on phones, supports dark mode and respects reduced-motion settings.

## Sections

Projects · Experience and education · Skills · Certifications · Visitors

## Tech stack

- HTML, CSS and vanilla JavaScript in a single `index.html` (no build step, no dependencies)
- Google Fonts (Sora and Nunito Sans)
- Firebase Firestore REST API for the visitor board (optional)
- GitHub Pages for hosting

## Project structure

```text
.
├── index.html      # the whole site
├── profile.jpg     # your photo (optional, falls back to initials "PT")
└── README.md
```

## Run locally

```bash
git clone https://github.com/Priyaprakash-1/Priyaprakash-1.github.io.git
cd Priyaprakash-1.github.io
python -m http.server 8000
```

Then open http://localhost:8000. You can also double-click `index.html`.

## Deploy on GitHub Pages

1. Create a repo named `Priyaprakash-1.github.io`.
2. Upload `index.html`, `profile.jpg` and this README.
3. Go to **Settings → Pages**, choose the `main` branch and the `/ (root)` folder, then **Save**.
4. Your site goes live at `https://priyaprakash-1.github.io` within a minute or two.

## Set up the visitor board

Until you do this, the board runs in demo mode and only shows names saved in your own browser.

1. Create a free project at the [Firebase console](https://console.firebase.google.com/) and add a **Web app**.
2. Enable **Firestore Database**.
3. In **Firestore → Rules**, publish these rules:

   ```text
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /visitors/{id} {
         allow read: if true;
         allow create: if request.resource.data.name is string
                       && request.resource.data.name.size() > 0
                       && request.resource.data.name.size() <= 40
                       && (!('role' in request.resource.data)
                           || request.resource.data.role.size() <= 50);
         allow update, delete: if false;
       }
     }
   }
   ```

4. Open `index.html`, find this line near the top of the script, and fill in your project ID and web API key:

   ```js
   const FB = { project: "", key: "" };
   ```

5. In Google Cloud Console → **APIs & Services → Credentials**, restrict the API key to your site's domain (HTTP referrer) so others can't reuse it.

To remove an unwanted entry, delete the document in the Firestore console.

## Customize

| What | Where |
|---|---|
| Name, role line, contact links | the header and `roles` array in `index.html` |
| Projects, experience, skills, certifications | the matching sections in `index.html` |
| Colours | the `:root` variables at the top of the `<style>` block |
| Profile photo | add `profile.jpg` next to `index.html` |
| Page view badge | the `komarev.com` image URL (change the `username`) |

## Privacy note

The visitor board stores only the name and role a visitor chooses to type, plus a timestamp. The page does not track or identify anyone on its own.

## Contact

- 📧 priyaprakasham25@gmail.com
- 💼 [LinkedIn](https://www.linkedin.com/in/priya-tharsini-gp/)
- 🐙 [GitHub](https://github.com/Priyaprakash-1)
