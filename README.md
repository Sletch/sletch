# Wayne Sletcher

I build software and hands-on training, from South Africa. I run [Sletcher Systems](https://www.sletchersystems.com), and I build with **Forgeworx** ([LinkedIn](https://www.linkedin.com/company/forgeworx-ai/posts/) · [Hugging Face](https://huggingface.co/forgeworx-ai)).

## Built and running

**[Full Sight](https://www.sletchersystems.com/work/full-sight)** · [code](https://github.com/Sletch/full-sight)<br>
My first finished piece of free software: a security and network dashboard for one Windows PC, like Task Manager on super-buff mode. It shows every program, open port and connection, and says what each one is. When it finds something worth fixing, it offers the fix, and nothing changes until you confirm it.<br>
<sub>11 tabs in one window · most fixes can be undone · no account, cloud or database · MIT licence · Windows 10 and 11</sub>

**[Git From Zero To Hero](https://git-lesson.sletchersystems.com)** · [code](https://github.com/banditofsmoke/01-git-and-github)<br>
A Git course that simulates Git. The sandbox is a small Git engine I wrote, so commits, rebase and reflog behave like the real thing. It ends in an exam graded on the state of your repository, not on what you typed.<br>
<sub>10 steps · 11 graded tasks · one HTML file, no dependencies</sub>

**[Kubernetes & OpenShift](https://k8s.sletchersystems.com)**<br>
A course that won't let you read the answer. Every lesson waits until you commit to a prediction, and five sandboxes run in the browser with no cluster and nothing to install.<br>
<sub>21 lessons in six tracks · 5 browser sandboxes · a 15-question final test</sub>

**[The English System](https://esl.sletchersystems.com)**<br>
An English-learning site I built and run on my own, with paying students. It has readings written for each learner, feedback on their writing, a speaking partner and games, in 15 languages.<br>
<sub>Next.js · React · TypeScript · Supabase · Vercel</sub>

## Open source

**[5 merged into Unsloth](https://github.com/unslothai/unsloth/pulls?q=is%3Apr+is%3Amerged+author%3ASletch)**
- [#11142](https://github.com/unslothai/unsloth/pull/11142): the embedding code started a new GPU check on every call, 274 of them in about three minutes in one user's log. Now it checks once.
- [#12274](https://github.com/unslothai/unsloth/pull/12274): their daily compatibility check failed every morning. I fixed it and added a test that catches the same mistake on the pull request that makes it.
- [#10073](https://github.com/unslothai/unsloth/pull/10073): on Windows with an Intel GPU, PowerShell read the installer's `-d` flag as `-Debug`, so one install step had never worked.
- [#9924](https://github.com/unslothai/unsloth/pull/9924) and [#10075](https://github.com/unslothai/unsloth/pull/10075): two Windows error messages that hid the real cause now name it.

**[3 in review at LlamaIndex](https://github.com/run-llama/llama_index/pulls?q=is%3Apr+is%3Aopen+author%3ASletch)**: all Windows bugs. Their CI doesn't run the tests on Windows, so I do.

## How I work

- A fix isn't done until there's a test that fails without it.
- When I find a bug, I check everywhere else it could be hiding.
- I build with AI tools, mostly Claude Code, and I'm open about it.

<sub>TypeScript · React · Next.js · Node.js · Python · PostgreSQL · Docker · Kubernetes · Vercel</sub>

## In build

**[UTTU](https://www.sletchersystems.com/uttu)**<br>
An AI assistant that runs on your own computer instead of someone else's cloud. Nothing it does happens until a rule allows it and a record of it is written first. It isn't released yet, and every test it has run is on its page.
