# Category “Automation” (automation): v1

## No client access

- The basic task is done with the files from the kit. Access to a client's accounts is not needed.
- The student does an action in an external service (publishing, a mailing, a bot, a profile) only in their own account
  and only if they want to. The task counts without it too: mark that check `not_run` and explain why.
- Do not make up screenshots, statistics or service replies that you did not get.

## Tools

Google Sheets with Apps Script, n8n on your own computer or a simple script. Choose what is simplest for the student.

## Order

1. Draw the path: an event, a check, an action, what to do with an error.
2. First locally on test events, without sending. Then, if the student wants, to their own chat or email.
3. Tokens only in settings or in `.env`, which is in `.gitignore`. Do not ask to paste a token into the chat.

## Checks

- The same event twice does not create a duplicate.
- Empty and wrong data give a clear error.
- The service is not available: the event is not lost.
- Real sending: `passed` only after it was actually received, otherwise `not_run`.

## Demo

A screenshot of the table, log or diagram with test data, without tokens and people's addresses.
