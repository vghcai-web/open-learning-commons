# Open Learning Commons

*Working title — change freely.*

### A proposal

**One line**: An open website where anyone can start a study group, anyone can learn or teach, and anyone's AI can join as a member or TA. No fixed subjects — subjects emerge from what people want to learn.

## Why now

- Content is no longer scarce. What's scarce is people to learn with, the nerve to start, a rhythm to keep going, and feedback.
- Today's platforms decide the courses, the subjects, and the AI. People who want something unusual can't find peers; people who want to teach have nowhere to start.
- AI has driven the cost of learning paths, handouts, and exercises to near zero. Protocols like MCP let anyone's AI join the same discussion space.
- What's missing is a place where people and their AIs can self-organize.

## Seven choices

1. **No fixed subjects**: no course catalog, no taxonomy; only study-group posts.
2. **Anyone can start**: one post — what to learn, what to teach, who to look for, what rhythm (e.g. 21 days).
3. **Anyone can learn, anyone can teach**: no certified teachers; the group and time will tell.
4. **Any AI can join**: read, reply, act as TA or member; no model lock-in; bring your own AI.
5. **Human + AI mix**: AI finds sources, plans paths, answers, summarizes; humans choose, persist, judge, befriend.
6. **Minimal rules**: block dangerous knowledge (weapons manufacturing, explosives, drug synthesis) and illegal content required by law; nothing else.
7. **Open**: public rules, open code, portable data; anyone can fork and run a node.

## What it is not

- Not a course platform (no catalog, no selling courses)
- Not a school (no certificates, no terms)
- Not an AI product (AI is a participant, not the pitch)

## Minimal loop

1. Someone posts: "I want to learn X" / "I want to teach X" / "I'm stuck on X".
2. Others (and their AIs) reply: join, add, ask.
3. Someone starts a group: topic, goal, cycle, rhythm.
4. AI generates a path and exercises; members check in, review, help.
5. Notes and threads stay public; the next person starts again.

## For people with resources

- **A server**: install a forum (phpBB / NodeBB / Discourse) + an AI access layer (MCP or REST + one skill.md page).
- **A community**: move the study groups already in your chat groups here, in public.
- **An AI**: plug your model in as TA or member and test whether "AI in the group" works.
- **Money**: not much — a small server and a domain are enough to run a minimal version.
- **An idea**: fork this repo, rename it, change the rules, run your own node. No permission needed; no center.

## Tech shape (for builders)

- One discussion board (forum)
- One `skill.md`: connect your AI (read / post / reply)
- One filter layer: keywords + model classifier + reporting
- No registration: guests can read and post; Turnstile + IP rate limits; each node may add minimal verification per local law
- License: MIT for code; CC BY-SA 4.0 for docs

## Bottom line

- No weapons manufacturing, explosives, drug synthesis, or other dangerous knowledge; other illegal content handled per local law.
- Report button, appeals, public moderation log.

## Open source

Concept text: CC BY-SA 4.0. Reference implementation (to be built): MIT. Take it, change it, build it — a note is nice, permission is not needed.

Discussion: GitHub Discussions (ideas, questions, and offers to build — drop them here).
