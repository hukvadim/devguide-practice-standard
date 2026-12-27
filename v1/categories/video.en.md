# Category “Video” (video): v1

## No client access

- The basic task is done with the files from the kit. Access to a client's accounts is not needed.
- The student does an action in an external service (publishing, a mailing, a bot, a profile) only in their own account
  and only if they want to. The task counts without it too: mark that check `not_run` and explain why.
- Do not make up screenshots, statistics or service replies that you did not get.

## Tools

Ask the student what is more comfortable and offer one way, not the whole list:

- **With a mouse:** CapCut or DaVinci Resolve. Both have free versions.
- **With code and AI:** [HyperFrames](https://github.com/heygen-com/hyperframes) (HTML and CSS, needs
  Node.js 22.19+ and FFmpeg) or [Remotion](https://www.remotion.dev) (React). Remotion is free for
  one person and a team of up to 3 people, a larger company needs a license.
- **With commands:** FFmpeg, when you need to compress, cut or process many files in the same way.
- **Voice:** your own recording on a phone or a speech service, for example ElevenLabs. Its
  free plan gives no commercial rights and requires naming the source. Check the terms before the work.

## Order

1. A storyboard: second, frame, text, sound. First agree it with the student.
2. A draft in a small size, a viewing, changes. Only then the final render.
3. Music, fonts and footage come from the kit, are your own or have a license that allows the use.

## Checks

- The agent: `ffprobe` for length, frame size, frame rate, codec, sound; frames from the beginning, middle and end.
- A person: watch it in full with sound and without it, on a phone. Until then `manual`.

## Demo

The preview is a real frame (`kind: video`). The video itself is a link in `links.video`, not a file in the repository.
