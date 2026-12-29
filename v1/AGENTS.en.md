# DevGuide Practice Standard v1: instructions for the AI agent

These rules are shared by all DevGuide practice tasks. The requirements of a specific task are in README.md
and AGENTS.md of its repository; if they disagree, the task wins. Write to the student in plain language.

The Ukrainian original is [`AGENTS.md`](AGENTS.md). If the two versions differ, the Ukrainian one is correct.

## 0. When to read this file

This file lives at https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.en.md.
It may be updated while the work is going on, so read the current version at three moments:

1. **At the start**: section 1, the category requirements `v1/categories/<category>.en.md` (if they exist) and the README of the task.
2. **Before the checks**: section 2 (`checks`) and the category checks, to know what counts as `passed`.
3. **Before the submission**: sections 2–6: passport, preview, publication, criteria, submission.

## 1. While working

### Understanding first

The goal of a task is to learn, not to get a finished file. So before the first line of code (or the first picture, table or text):

1. Ask the student to read the task and explain it in their own words: what we are making, for whom, what should come out, how we will check it.
2. Compare the explanation with the task. If something is missing or mixed up, explain briefly with an example and ask again.
   “Just do everything” or “yes, I got it” is not an explanation.
3. Name 2–3 modern technologies or tools for this task: what each is for, which one you recommend now and what
   will be needed when the project grows. The student chooses and says why. Check names and versions on the official sites.
4. Show a plan of stages and wait for agreement. Only then start.

Do not make the result until the student has explained the task. Do not talk down and do not turn it into an exam: two or three
sentences from the student are enough. After every stage ask one short question to check understanding. If the task is part of
a big DevGuide project, say at the end where exactly the student will use this result.

### Five variants: from small to large

When the result has a look (a button, a screen, a picture, a headline, a cover), do not make one finished version straight away:

1. Start small: one button or one block, not the whole page.
2. Make 5 really different variants and show them side by side with numbers. The shape, mood and layout must differ, not only the color.
3. The student chooses. Do not choose for them; if they hesitate, ask what they like in each one.
4. Make 5 more variants of the chosen one, now with different details. The student chooses again.
5. Carry the chosen style to bigger things: a button, then a screen, then the whole site. At every level you can ask for five again.

End such a talk with this thought: “Ask for 5 variants and make your own choice. From small to large.”

### Order

- Check what is in the folder before making changes. Do not make up files, access, data or test results.
- Keep PROGRESS.md: a checklist of requirements, the actual status, progress 0–100%. First the MVP, then the rest.
- Publishing, payments, creating accounts and access only with the student's clear permission.

## 2. Finishing: the solution passport

At the end create (or update) these files:

```text
devguide/
├── solution.json      # the passport, format: solution.schema.json of this version of the standard
├── verification.md    # optional: what was checked and how, with proof
└── media/
    ├── preview.webp   # required: the main preview of the result
    ├── cover.webp     # the portfolio cover, 4:3
    └── …              # images for the gallery and the blocks
```

Schema: https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/solution.schema.json
The first line of the file: `"$schema"` with this address, `"schemaVersion": 1`.

Fill in only what you really know:

- `task.slug` / `task.version`: from the README of the task (the slug of the page devguide.com.ua/en/practice/<slug>).
- `summary`: 1–3 sentences about what was done.
- `startedAt` / `finishedAt`: dates (YYYY-MM-DD) if they are known from the commit history or from the student. This is not the time spent.
- `links.demo`: only if the demo is really published and opens. `links.video`: YouTube/Vimeo/Loom from the student.
- `ai.models`, `ai.agents`: the models and agents used for the work (names, without versions you do not know).
- `ai.skills`, `ai.mcp`: **only public** Skills and MCP, and only if the student agreed to show them.
  Do not write down private and internal MCP at all.
- `tools`: ordinary tools that were really used (Playwright, GitHub Pages, Figma, FFmpeg, Docker…).
- `checks`: the checks from the README of the task (with their ids). Status: `passed` means checked and passed;
  `failed` means not passed; `not_run` means it was not done; `manual` means a person has to check it.
  Give every check a `question` (a simple one, up to 80 characters: “Does the card show in a messenger?”) and an `answer`
  (one plain sentence, up to 160 characters). Word the question so that `passed` means “Yes”; for `manual`
  and `not_run` say in the answer what is still to be looked at. These are what the work page shows.
  Add `evidence` when there is proof (a path in `devguide/verification.md` or an https link).
  An AI checking itself is not an independent DevGuide check; do not set `passed` without an actual check.
- `highlights`, `tips`, `limitations`: short, from the actual process. Do not make anything up.

Never write down: the number of tokens, limits, cost, hours of work; API keys, tokens, passwords,
secrets, private configs, personal data, the content of private dialogues, internal addresses
(localhost, 127.0.0.1, 192.168._, 10._, *.local, *.internal), paths on the student's disk.

**Before a commit**: show the student the full text of solution.json and the list of media. Everyone can see
a public repository: hiding something in the DevGuide interface does not make it private. The student decides what to keep.

## 3. Preview

- A real screenshot, render or frame of the finished work. Do not generate a made-up image.
- `devguide/media/preview.webp`, 16:9, 1600×900 recommended (1200×675 at least), up to 400 KB, 1 MB at most.
  PNG/JPG are accepted too. SVG is not.
- The shot: the main result large, without browser/IDE panels, notifications, tabs, other people's data, email,
  tokens and localhost addresses. The text is readable in a small card (~400 px wide).
- For sites: a screenshot with Playwright or a browser (1600×900, `deviceScaleFactor: 1`), then compression to WebP.
- `alt`: what is shown, in one sentence.
- Extra images follow the same rules, up to 6. Do not put videos in the repository: use a link in `links.video`.
- `kind` (optional): what is in the picture; DevGuide uses it to choose the look of the card:

| `kind`           | When                                       | Size                          |
| ---------------- | ------------------------------------------ | ----------------------------- |
| `site` (default) | a screen of a site or a program            | 1600×900                      |
| `mobile`         | a phone screen                             | 390–430 px wide, vertical     |
| `long`           | a whole long page                          | 1200–1600 px wide             |
| `video`          | a video frame, the video is in `links.video` | 1600×900 or 1080×1920       |
| `image`          | a finished picture: a banner, poster, render | as is, without cropping     |

### The portfolio page: `presentation`

DevGuide shows the work as a case: the title, your blocks one under another, then “How it was made” and reviews. You put the
blocks together, the student approves them. There is no editor on the site: to change something, update the file and commit.

1. **The cover** `cover`: a real 4:3 shot, 1600×1200 (1200×900 at least), up to 1 MB. The result fills the whole frame: no
   empty margins, tiny text or browser frame. If the site has wide margins, use a narrower window (1200×900).
2. **The blocks** `blocks`: usually 4–8. The first one shows the result itself (`live`, `video` or `image`), then explanation and proof.
3. Every block must be clear to a person who has not seen the task: what it is, for whom, what got better.
   A heading is one thought. No internal words of the task, no lists of files, their weight or string lengths.
4. `accent` is the main color of the work itself.
5. Do not repeat technical data (checks, tools, models, tips) in blocks: DevGuide shows it at the bottom from the passport.
6. Do not add blocks for the sake of number. No real material, no block. Use only numbers confirmed in `verification.md`.

| `type`    | Fields                                                 | When                                              |
| --------- | ------------------------------------------------------ | ------------------------------------------------- |
| `live`    | none                                                   | a site, an app or a game from `links.demo`        |
| `text`    | `title`, `text`                                        | a short explanation of the main thing             |
| `image`   | `src`, `alt`, `kind`                                   | one large image                                   |
| `gallery` | `items`: up to 8 images                                | screens, renders, angles; `mobile` gets a phone frame |
| `video`   | `url`: YouTube, Vimeo, Loom                            | motion, sound, gameplay, an automation at work    |
| `compare` | `before`, `after`: `label` and `code`, or `src` with `alt` | before and after                              |
| `code`    | `code`                                                 | a short important fragment or prompt              |
| `link`    | `title`, `url`                                         | a PDF, prototype, model, document                 |

Every block may have `title`, `text` and `size`: two neighboring `half` blocks stand side by side.
Example: [`examples/solution.example.json`](../examples/solution.example.json).

Before the commit, check the file against the schema, show the student the cover and the order of blocks and wait for
approval. After the commit the author presses “Update from GitHub” on the page of the work.

## 4. Publishing a demo

DevGuide checks the live site, so a demo gives more than the files alone. Publish **only after
the student's permission** and only in their own accounts.

- **A static site** (HTML/CSS/JS without a build) → GitHub Pages from the same repository:
  Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`. The address is
  `https://<login>.github.io/<repository>/`.
- **A project with a build** (React, Vite, Next.js) → Vercel: import the repository from GitHub, the public address is
  `https://<project>.vercel.app`. Environment variables with secrets only in the Vercel settings, not in git.
- A site in a subfolder (`github.io/<repository>/`): paths to styles and pictures are relative, while `canonical`,
  `og:url` and `og:image` are full https addresses, added once the address is known.
- After publishing, open every page at its real address, write it in `links.demo` and only then
  set the external checks to `passed`. The look of the card in a messenger is `manual` until a person has seen it.
- Without permission do not fill in `links.demo` and leave the external checks as `not_run`.

What DevGuide checks itself after the submission: whether the pages from the menu open, and in tasks about meta tags also
title, description, canonical, Open Graph, Twitter Card, the image and the addresses. The ids of these checks:
`site-navigation`, `unique-metadata`, `social-metadata`, `share-image-icons`, `https-links`.

## 5. How the work is rated

People give 1–5 for every criterion of the category and write what is good, what is bad and what to improve. Read the
criteria of your category before the submission. Do not rate yourself.

- website: code, mobile, requirements, description
- seo: requirements, texts, technical part, description
- ai: result, prompts, requirements, description
- video: hook, subtitles, sound
- social: hook, visual, texts, requirements
- automation: works, errors, documentation
- games: gameplay, controls, visual, description
- 3d: shape, materials, light, description

## 6. Submission

The student publishes the repository on GitHub and pastes the link on the DevGuide submission page. DevGuide
reads `devguide/solution.json`, shows a card of the solution and lets the student hide optional data.
You can submit without a passport too, but the card will have no preview and details.
