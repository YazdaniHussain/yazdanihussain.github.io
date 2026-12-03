<div align="center">

# Yazdani Hussain · My Archive

**Not a résumé. A file drawer of the things I build, learn and keep reworking. Open a file and a typewriter types it out for you.**

[![Live demo](https://img.shields.io/badge/Live%20demo-yazdanihussain.github.io-555846?style=for-the-badge)](https://yazdanihussain.github.io/)
[![Dreamwalker](https://img.shields.io/badge/Also%20see-the%203D%20portfolio-ff9a40?style=for-the-badge)](https://yazdanihussain.github.io/portfolio/)
[![Auto-updates](https://img.shields.io/badge/Project%20log-synced%20from%20GitHub-242722?style=for-the-badge&logo=github)](https://github.com/YazdaniHussain)

<img src="docs/screenshots/hero.jpg" alt="My Archive: six folders in a file drawer" width="100%">

</div>

## Links

- **Live site:** https://yazdanihussain.github.io/
- **My 3D portfolio (Dreamwalker):** https://yazdanihussain.github.io/portfolio/
- **LinkedIn:** https://www.linkedin.com/in/yazdani-hussain
- **GitHub:** https://github.com/YazdaniHussain

## Why

A list of technologies doesn't say much about a person. I wanted a personal site that feels like opening someone's archive: paper, folders, a typewriter, and the sound of keys. Each file is one side of me: who I am, what I've built, my stack, how I got here, life off-code, and where to find me.

I also didn't want to update it by hand every time I ship something, so the project log reads my GitHub on its own.

## Screenshots

**Desktop**

| | | | |
|:-:|:-:|:-:|:-:|
| <img src="docs/screenshots/01-archive.jpg" width="200"><br>The archive | <img src="docs/screenshots/02-folder-hover.jpg" width="200"><br>Folders lift on hover | <img src="docs/screenshots/03-typing.jpg" width="200"><br>The typewriter at work | <img src="docs/screenshots/04-about.jpg" width="200"><br>File 01: About me |
| <img src="docs/screenshots/05-project-log.jpg" width="200"><br>File 02: Project log (from GitHub) | <img src="docs/screenshots/06-stack.jpg" width="200"><br>File 03: Tech stack | <img src="docs/screenshots/07-journey.jpg" width="200"><br>File 04: Build journey | <img src="docs/screenshots/08-off-code.jpg" width="200"><br>File 05: Off-code |
| <img src="docs/screenshots/09-signal.jpg" width="200"><br>File 06: Signal / links | | | |

**Phone**

| | | | |
|:-:|:-:|:-:|:-:|
| <img src="docs/screenshots/m1-archive.jpg" width="160"><br>Archive | <img src="docs/screenshots/m2-about.jpg" width="160"><br>About me | <img src="docs/screenshots/m3-project-log.jpg" width="160"><br>Project log | <img src="docs/screenshots/m4-signal.jpg" width="160"><br>Links |

## Features

### The archive
- **Six folders** in a drawer, each with its own colour, tab, code number and symbol:
  - About me
  - Project log
  - Tech stack
  - Build journey
  - Off-code
  - Signal / links
- **Hover** a folder to lift it and open it wider. On phones the folders become a sideways swipe that snaps into place.
- **Paper look:** a grain overlay, a vertical "GRID DAILY" spine and paper colours throughout.

### The typewriter
- **Drawn entirely in CSS, with no images:**
  - arms, knobs, platen and paper bail
  - spools, type basket and a "HUSSAIN" badge
  - a keyboard of round keys
- **Types like a real machine:**
  - It strikes 2 to 4 letters at a time and pauses longer after punctuation.
  - The carriage slides along each line, and the paper feeds up for every new line.
  - A bell rings at the end of each paragraph, and the key for each letter goes down as it's typed.
  - Every letter is struck with slightly different ink and height.
- **Sound, built live with the Web Audio API (no audio files):**
  - each key: finger tap, key thump and the typebar hitting the paper
  - the bell, the carriage return and the paper feeding in
  - Your sound on/off choice is remembered.
- **Controls:**
  - **Skip** (or Space/Enter) finishes the page at once.
  - **Esc** or **×** closes it.
  - When a page is done, scroll or drag to roll the paper by hand. It ticks as it moves.
- **Link buttons** at the side of each file open the projects, GitHub and the portfolio.

### Project log synced from GitHub
- **New repos:** when you open File 02, it reads my public repos from the GitHub API, newest first.
  - Each repo's description becomes its text.
  - Its "Website" field becomes the link, or GitHub if it has no website.
- **Curated text:** some repos (StudyMind, NEXA, Smart Eggy Timer) have hand-written titles and text.
- **Filters:** forks, archived repos, this repo, and repos with the topic `hide-from-portfolio` are skipped.
- **Folder card:** the Project Log card on the front updates to name my three newest projects.
- **Caching and fallback:** results are cached for 30 minutes. If GitHub doesn't answer within 7 seconds, a built-in list is used instead.

## What I built and why

| Choice | Why |
|---|---|
| A typewriter that types every file | Reading becomes something you watch happen, and it suits an archive. |
| Drawing the machine in CSS | No image files to load. It stays sharp at any size and scales down for phones. |
| Generating the sound live | Real typewriter sounds would mean audio files. The Web Audio API builds each click, bell and return on the spot, with small random differences so it never sounds looped. |
| Laying out every letter before typing it | The page layout never jumps. Letters are placed hidden and then revealed one by one, so the carriage knows exactly where to move. |
| Reading projects from GitHub | Shipping a new repo is enough to update the site. |
| One `index.html` file | No framework, no build step. GitHub Pages serves it as is. |

## Architecture

```mermaid
flowchart LR
  V[Visitor] --> P[index.html on GitHub Pages]
  P --> A[Archive: 6 folders]
  A -->|click| T[Typewriter viewer]
  T --> L[Lay out letters hidden]
  L --> S[Strike loop: letters, keys, carriage, paper feed]
  S --> AU[Web Audio: keys, bell, return]
  S --> D[Done: roll paper by hand]
  P -->|on load| G{Cached in last 30 min?}
  G -- no --> API[GitHub REST API<br>/users/:user/repos]
  API --> F[Filter: forks, archived, hidden] --> PL[File 02: Project log]
  API -. fails or 7s timeout .-> FB[Built-in list] --> PL
  G -- yes --> PL
```

## Tech stack

- **Page:** HTML, CSS and vanilla JavaScript, all in one file
- **Fonts:** Space Grotesk, IBM Plex Mono and Courier Prime (Google Fonts)
- **Sound:** Web Audio API
- **Data:** GitHub REST API (no login needed) and sessionStorage
- **Hosting:** GitHub Pages

## Run it locally

```bash
git clone https://github.com/YazdaniHussain/yazdanihussain.github.io.git
cd yazdanihussain.github.io
python -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` directly also works. Everything you'd want to change is at the top of the script:
- `files`: the text of each folder
- `CURATED`: hand-written project details
- `HIDE_REPOS`: repos to leave out
- `PROJECTS`: the link buttons

## Honest limits

- **Only the project log updates itself.** The other five files are written by hand in `index.html`.
- **GitHub API limits:** anonymous calls are limited to 60 per hour per visitor's network. If the limit is hit, or GitHub is slow, the site shows the built-in list of three projects.
- **New repos can take up to 30 minutes** to appear for someone who already has the page open in that tab.
- **Typing is deliberately slow:** a long file takes a while to type out. Skip is always there.
- **Fonts need an internet connection.** Without one the page falls back to system fonts.
- **Sound needs a click first:** browsers only allow it after you click, so the archive is silent until you open a file.

## Roadmap

- [ ] A certifications folder
- [ ] A link to my resume in Signal
- [ ] Sync the tech stack from my repos' languages, as the 3D portfolio does

## Author

**Yazdani Hussain**, a CSE student and builder who moves between code and design. Build / learn / ship.

[GitHub](https://github.com/YazdaniHussain) · [LinkedIn](https://www.linkedin.com/in/yazdani-hussain) · [Email](mailto:yazdanihussain1111@gmail.com) · [3D portfolio](https://yazdanihussain.github.io/portfolio/)
