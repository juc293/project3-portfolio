# June Chen · Portfolio ("Gone Fishing")

My personal portfolio website for Project 3 in Composing Digital Media (ENGCMP 0610).

The home page is an interactive fishing scene: as you scroll, the fishing line drops deeper into the ocean, and each fish is one of my projects. You can reel fish in, and the treasure chest at the bottom links to my About page, resume and contact info.

## Pages

| Page | File | What's on it |
| --- | --- | --- |
| Home | `index.html` | The scroll-driven fishing scene (separate layouts for computer and phone) |
| Portfolio | `portfolio.html` | Every project in a clear list: what it is, my role and the skills I built |
| About | `about.html` | Who I am, my goals and photos |
| Resume | `resume.html` | Education, experience, projects and skills |

## How to view it

Open `index.html` in a web browser. No install or server is needed.

To publish it with GitHub Pages: in the repository, go to **Settings → Pages**, choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then save. The site will be live at `https://<your-username>.github.io/<repository-name>/`.

## How it's built

- Plain HTML, CSS and JavaScript.
- The interactive pages (home and portfolio) use [Preact](https://preactjs.com/) with [htm](https://github.com/developit/htm), included in `assets/js/preact-htm.js` (MIT License).
- Fonts: Fredoka and Inter from Google Fonts.
- Screenshots from my PinIT project are in `assets/img/`.

## Credits

Designed by June Chen. PinIT is a student concept made for Intro to User Research and is not affiliated with Pinterest.
