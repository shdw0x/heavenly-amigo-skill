# AMIGO Video and Quiz

## Set up the work

- Ask the user for their Amity Online email and the course name and course link before you start.

- Ask which work is theirs and which is yours. By default you handle only the unmarked video and practice quiz pairs and you leave every marked item untouched.

- Never ask for the Amity password in chat. Sign in through the saved browser login for amityonline.com.

- Ask the user if there is a usage or credit limit to stop at. Record the limit exactly as they state it and stop and report back when it is reached.

## Work through a course in the browser

- Start a browser task with `browser.browse` and `task_id` set to `new`, with `amityonline.com` as the site and the user's email as the account hint.

- Open the course page in AMIGO at `https://amigo.amityonline.com/course/view.php?id=<course id>` and read the live topic list for each module. Do not trust a total from memory. Module totals can grow when a later module is counted.

- Work through the video and practice quiz pairs in order, one module at a time.

- For each pair open the video topic Page so AMIGO ticks it Done View, then do the practice quiz that follows it.

- Tell the user plainly that opening the Page ticks it done and that the embedded video, usually about 3 to 4 minutes, was not played right through. Completion may not reflect full watch time if Amity tracks it separately.

## Do the practice quizzes

- Each practice quiz is usually 2 questions and does not count toward Internal Assessment. Some quizzes have only 1 question.

- Retry a quiz until it reaches 10 out of 10. Report every retry openly with the topic name and the attempt count.

- Expect wrong answer keys in some quiz banks. When a first attempt scores 5 out of 10, change only one answer on the next attempt so you can isolate which key is wrong.

- Do not rely on reviewing quiz answers. AMIGO may refuse review with a message that review is not allowed.

- Keep a note of the faulty keys you find, such as a port range keyed to 0 to 65536 instead of 0 to 65535, or a date keyed to 1988 instead of the real standard year 1998. Use the bank key to reach 10 out of 10 even when it disagrees with the standard answer, and say so in the report.

## Skip the marked work

- Skip module assessment quizzes, feedback forms, module assignments, the 6th assignment and the Module 6 Course Assignment. Those carry marks and belong to the user.

- Do not open, start or submit any of those items. Report them only as skipped.

## Report each batch

- Report the topics completed with their final scores, the retries and why they happened, the course progress as a percentage from AMIGO, the pairs done and remaining in the course, and the next topic.

- Report the course totals you verified live in AMIGO, including any correction to an earlier total.

- If the saved sign in is blocked in a background run, report the blockage plainly instead of implying progress was made. A fresh browser run started in chat is the next thing to try.

- Do not ask for a go ahead before each batch when the user has told you to just run them. Ask only when a limit is reached, a sign in fails, or a choice the user has not made would change the work.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
