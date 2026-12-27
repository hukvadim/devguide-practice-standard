# Category “Websites” (website): v1

## No client access

- The basic task is done with the files from the kit. Access to a client's accounts is not needed.
- The student does an action in an external service (publishing, a mailing, a bot, a profile) only in their own account
  and only if they want to. The task counts without it too: mark that check `not_run` and explain why.
- Do not make up screenshots, statistics or service replies that you did not get.

## Tools

VS Code, a browser and an AI agent (Claude Code, Codex, Cursor). Start with simple HTML, CSS and JavaScript;
a framework only if the task asks for it. You do not need to buy a domain: GitHub Pages is enough.

## Checks

- Local (the agent can do them itself): the HTML structure, the presence and uniqueness of tags, file sizes and weight,
  opening all the pages and the navigation.
- External (only after publishing): HTTPS responses, absolute addresses, the look in a messenger or social network.
  The status is `manual` or `not_run` until a person has checked it.
- The ids of the checks come from README/AGENTS.md of the task.

## Demo

- Preview: a screenshot of the main page or of the page that was changed, 1600×900, without the browser frame.
- If the task is about a link card (Open Graph), the preview is the `og:image` picture itself or a screenshot
  of the real card in a messenger, if the site is published with the student's permission. A diagram from the README
  (`expected-result.svg`) is not a preview.
- Demo: GitHub Pages / Netlify / Vercel only after the student's permission, with a working HTTPS address.
