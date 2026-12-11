# CTE Course Finder

A search tool for St. Charles Parish Public Schools career and technical education
courses. Students and parents type a career they are curious about — "nurse",
"welder", "game developer" — and see which high school courses lead there, what
each one certifies you in, what the work pays in the Greater New Orleans region,
and which local colleges continue the path.

Built from the 2026–27 SCPPS CTE career cards. 55 courses.

## What is in here

| File | What it is |
| --- | --- |
| `index.html` | The whole app. Course data is inside it, near the bottom. |
| `logo.png` | District seal, used in the header and as the site icon. |
| `social-preview.png` | 1200×630 banner shown when the link is shared. |
| `README.md` | This file. |

There is no build step, no framework and nothing to install. It is a plain web
page. You can also double-click `index.html` to run it straight off your computer
with no internet connection.

## Put it online with GitHub Pages

**The simple way, in a browser:**

1. Sign in to GitHub and click **New repository**. Name it something like
   `cte-course-finder`. Set it to **Public**. Click **Create repository**.
2. On the new repository page click **uploading an existing file**.
3. Drag in `index.html`, `logo.png` and `README.md`. Click **Commit changes**.
4. Go to **Settings → Pages**.
5. Under *Build and deployment*, set **Source** to `Deploy from a branch`,
   **Branch** to `main`, folder `/ (root)`. Click **Save**.
6. Wait a minute or two, then reload that page. GitHub shows the address, which
   looks like `https://YOURNAME.github.io/cte-course-finder/`.

That address is what you share. Anyone can open it — no GitHub account needed.

**If you use git on the command line:**

```bash
git init
git add .
git commit -m "CTE Course Finder"
git branch -M main
git remote add origin https://github.com/YOURNAME/cte-course-finder.git
git push -u origin main
```

Then follow steps 4–6 above.

## One thing to change once it is live

This makes a banner appear when someone shares the link in a text message, in
Teams, or on social media. Everything else works without it.

Open `index.html`, find this line near the top, and swap `YOURNAME` and the
repository name for your real address:

```html
<meta property="og:image" content="https://YOURNAME.github.io/cte-course-finder/social-preview.png">
```

So if your site is at `https://scpps-cte.github.io/course-finder/`, the line
becomes:

```html
<meta property="og:image" content="https://scpps-cte.github.io/course-finder/social-preview.png">
```

It has to be the full `https://` address. A relative path like
`social-preview.png` works for the browser but not for the services that build
link previews, and neither does a link to a web page about the logo — it must
point directly at an image file.

`social-preview.png` is the 1200×630 banner included here, with the district
seal and the site name on it. To check your work after the site is live, paste
your URL into [opengraph.xyz](https://www.opengraph.xyz/).

### Where the logo came from

The seal is the district's Color Circle Logo from the
[SCPPS branding guide](https://www.wearescpps.org/departments/public-information/branding-guide-logos/color-circle-logo).
That page is the reference for approved district marks; the copies used here
(`logo.png` and the banner) are web-sized PNGs with transparent backgrounds,
since the branding page offers the logo as print-ready CMYK PDF and AI files
that browsers cannot display.

## Updating course information

Course data lives in one block inside `index.html`, marked
`<script type="application/json" id="cte-data">`. It is one line of JSON holding
all 55 courses. Each course looks like this:

```json
{"id":"20-patient-care","title":"Patient Care","subtitle":"With Medical Terminology — Dual Enrolled",
 "pathway":"Health Sciences","grades":"11–12","credits":"2 credits","prereq":"None",
 "blurb":"...","demand":"...","accent":"#B02A46","learn":[...],"earn":[...],
 "jobs":[{"tier":"Entry","job":"...","pay":"$28k – $38k","path":"..."}],
 "careers":[...],"next":[...],"schools":[...],"tags":["health"]}
```

To change a course, edit its values in place and commit. Keep it valid JSON:
no trailing commas, and write any `<` character as `<`.

The `tags` field controls which interest buttons a course appears under, and
`careers` is what the search box matches against, so adding a job title there
makes that course findable by that title.

## Notes for whoever maintains this

- **Pay ranges are estimates** for the Greater New Orleans region, drawn from BLS
  occupational data and the GNO Jobs Report, and are meant for comparison rather
  than as a promise. Several trade ranges are calibrated regional estimates.
- **Course availability changes every year.** The footer tells families to confirm
  with their school counselor, which matters most in the spring.
- Saved plans are kept in the visitor's own browser only. Nothing is sent
  anywhere, there is no account, no tracking and no server.
- The page works in current versions of Chrome, Safari, Firefox and Edge, on
  phones as well as laptops, and supports dark mode.
