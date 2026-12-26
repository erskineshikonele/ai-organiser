\# AI organiser



Turns messy notes into a summary and action items, and keeps them in one list.



\## Run it

1\. Install Node.js 22 or newer.

2\. Get a free API key at https://aistudio.google.com

3\. Copy `.env.example` to `.env` and paste your key in.

4\. Run `node --env-file=.env server.js` and open http://localhost:3000



Test notes are in `samples/`.



\## Decisions

\- A small server makes the AI call, so the key stays out of the browser and the repo.

\- The AI is told not to invent owners or dates. Unclear tasks go to "Needs your input".

\- Tasks are sorted by due date, then priority.

\- A repeated task with the same title updates the open one.

\- No dependencies. Tasks are saved in the browser's local storage.



\## How I used AI

Claude wrote the code, including the fixes. I ran it, tested it with sample

notes, and reported the wrong dates, missing owners and duplicates.



\## One place the AI got it wrong

On 26 December 2026, "end of next week" became 8 January instead of 1 January.

A prompt rule did not fix it, so the Friday dates are now calculated in code.

The first version of that code, also written by AI, gave a past Friday on a

weekend. Testing the voice-note sample caught it.



\## What does not work yet

\- Duplicates can appear if the AI words a title differently.

\- Priority can differ between runs of the same note.

\- Tasks cannot be edited or deleted, and do not sync between devices.

\- The AI service is sometimes busy (error 503), so you have to try again.


## Live demo
https://ai-organiser-4ygm.onrender.com/ (takes about a minute to wake up). Please use made-up notes, as free-tier AI requests may be used by Google.
