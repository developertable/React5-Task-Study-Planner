# Team Reflection — Rahul

## What went well for you during the team sprint?

Communication and coordination across the team were genuinely smooth. We agreed early on who was working on what part of the project, and people stayed in their lanes most of the time. When my turn came to take on the styling and responsiveness work, the rest of the team had already laid down a working foundation — basic CRUD, Firebase integration, the Filter component, and an initial pass at the Header, Footer, Stats Bar, and Features/About sections. Coming into a project that was already functional made it much easier to focus on the visual layer without worrying about whether the underlying app worked.

Other things that went well:

- We caught issues early because we were all running the app locally and noticed things like the broken Home anchor and the green banner not matching the rest of the page.
- Everyone owned their part of the build, so there wasn't a "who's doing this?" situation at any point.
- The handoffs were clean — when I picked up the project for styling, the project structure and the files were easy to navigate.

## What would you do differently next time?

The biggest thing I'd change is our git workflow. We pushed directly to `main` instead of using feature branches and pull requests. It worked because we had clear ownership of different files, but it only takes one overlapping edit to cause a problem — and we did get one merge conflict during the sprint that we had to resolve manually. With branches and PRs, that wouldn't have happened, and we'd also have the benefit of code review where teammates can flag issues before they hit `main`.

Other process changes I'd make:

- **Agree on a design direction earlier.** I came in with my styling work and ended up replacing significant CSS that a teammate had written, because the original slate/indigo palette didn't match what I felt the app needed. I gave the team a heads-up before pushing, but agreeing on a single design direction at the start of the sprint would have saved that work.
- **Establish a `.env.example` file in the repo on day one.** New team members or graders cloning the project couldn't run it without manually figuring out which Firebase environment variables were needed. A documented example makes onboarding instant.
- **Update the README as we go, not at the end.** I wrote the README near the end of the sprint, but if it had existed from day one and been updated with each new feature, it would have served as a running document of what the project actually does.

## What did you learn about working in a dev team?

A few things landed for me:

- **Code is shared territory.** Even when you "own" a file, others have opinions about it. Replacing a teammate's CSS — even with their permission — feels different than writing your own from scratch. You have to be respectful of the work that's already there and explain your reasoning.
- **Coordination is more important than individual skill.** A team where everyone communicates clearly and stays aligned will outperform a team of stronger individual developers who don't talk to each other. We didn't have the most complex git workflow, but because we kept each other informed, we shipped a working final project.
- **There's a difference between "it works on my machine" and "it works."** Several times during the sprint I ran into issues that turned out to be environment-specific — Node version mismatches, missing `.env` files, stale `node_modules`. Real team development means making sure your project runs cleanly on someone else's machine, not just yours.
- **Decisions accumulate.** Small choices made early (which library to use, what folder structure, what naming convention) lock in larger decisions later. The original choice to install `react-router-dom` without using it, or to bundle stock images with each task, were things we never quite cleaned up because they were baked in.

## How confident are you in contributing to a real team project after this experience?

Somewhat confident. Technically, I feel comfortable — I've done full-stack work before, I understand React and TypeScript, and I can navigate an unfamiliar codebase to figure out what needs doing. What I'm still learning is the soft side of team development: when to push back on a decision, how to give feedback on someone else's code without sounding critical, how to negotiate design choices when people have different opinions.

In a real team setting with code review, branch policies, stand-ups, and clearer ownership boundaries, I think I'd contribute meaningfully. But I also know that "professional" team development has rituals and tools (Jira, Slack channels, sprint planning, deployment pipelines) that this project didn't expose me to. So I'm confident enough to start contributing on day one, while recognizing there's a learning curve for the team-level processes I haven't worked with yet.
