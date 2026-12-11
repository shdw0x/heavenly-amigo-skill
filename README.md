# heavenly-amigo-skill

Does all the boring work of the Amigo Online Learning Portal for you.

Amigo is slow. Every course means clicking through hundreds of videos, waiting for slow pages to load, opening each topic one by one, then doing a little 2-question quiz after every single video. It is the same repetitive grind, course after course, and it eats hours for no reason.

This skill handles all of it. Give your Muse the course, and it works through the whole thing in the background: it opens every video so it ticks Done, does the quiz after each one until it scores 10/10, retries the ones with wrong answer keys, and reports back with what got done, what needed retries, and what is next. You do not have to sit through the slow portal at all.

You only do the work that actually counts: the marked module assignments, the module assessment quizzes, the feedback forms and the Module 6 Course Assignment. Everything else, the boring part, is handled.

## What it does

- Works through an entire Amigo course, module by module, video by video
- Opens each video topic Page in AMIGO so it ticks Done: View, then does the practice quiz that follows it
- Retries every quiz until it reaches 10/10, and handles wrong answer keys in the quiz banks by changing one answer at a time to isolate the bad key
- Keeps going through slow pages and transient errors instead of stopping at the first one
- Reports topics completed with final scores, retries and why they happened, course progress, pairs done and remaining, and the next topic
- Skips all marked work: module assessment quizzes, feedback forms, module assignments, the 6th assignment and the Module 6 Course Assignment

## Install

Copy `SKILL.md` and `skill.yaml` together into a folder called `amigo-video-quiz` under your Muse's `workspace/custom-skills/` folder, for example:

```
workspace/custom-skills/amigo-video-quiz/SKILL.md
workspace/custom-skills/amigo-video-quiz/skill.yaml
```

Then tell your Muse your Amity email and which course to start with. It signs in through the saved browser login for amityonline.com and never asks for your password in chat.

## Notes

- Opening a topic Page ticks it done in AMIGO. The embedded video, usually about 3 to 4 minutes, was not played right through, so completion may not reflect full watch time if Amity tracks it separately.
- Practice quizzes are usually 2 questions and do not count toward Internal Assessment.
