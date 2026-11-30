---
layout: post
title: People still have to test it
date: 2026-11-30
slug: people-still-have-to-test-it
permalink: /2026/11/30/people-still-have-to-test-it/
---

The series so far:

1. [The specification comes first](https://rsiena.github.io/MyBlog/2026/11/08/the-specification-comes-first/). Why I write a specification before any screens, and the tests I hold one to.
2. [The specification had to change](https://rsiena.github.io/MyBlog/2026/11/09/the-specification-had-to-change/). The review of version 3 asked for decisions, not features, and those decisions became version 4.
3. [Build in stages](https://rsiena.github.io/MyBlog/2026/11/10/build-in-stages/). The build order version 4 created, the five stages in the running site, and why payments waited.
4. [What you can do on the site today](https://rsiena.github.io/MyBlog/2026/11/11/what-you-can-do-on-the-site-today/). A tour of Exit 719 as it stood: one account, many groups, what members and owners see, and what was not built yet.
5. [AI is the assistant, not the staff](https://rsiena.github.io/MyBlog/2026/11/15/ai-is-the-assistant-not-the-staff/). Who is in the room while I build: the AI tools I use, the weekly limit on each, and the decisions I keep.
6. [Adding journaling to the site](https://rsiena.github.io/MyBlog/2026/11/20/adding-journaling-to-the-site/). The Journal, from an 18-page specification to the live site, built as seven pull requests and finished by my own Q&A.
7. [Analytics for my sites, and for Grok](https://rsiena.github.io/MyBlog/2026/11/25/analytics-for-my-sites-and-for-grok/). How I get a daily read of my sites and of Grok usage, and keep both as monthly pages on a private site.
8. [Checkout, built last on purpose](https://rsiena.github.io/MyBlog/2026/11/26/checkout-built-last-on-purpose/). In the third post I said payments would wait. Stage 6 was checkout, it needed the classes to exist first, and a priced class told the member that checkout was not in this…
9. [Making the site findable](https://rsiena.github.io/MyBlog/2026/11/27/making-the-site-findable/). A site nobody can find is a private site with a public address. Post 6 mentioned that one stage of the Journal build added search engine pages and first-party view counts. This…
10. This post. Why my own Q&A finds what the automated tests cannot, with the real list from this project.

* * *

Exit 719 has a lot of automated tests. Every change arrives as a pull request, and it is not merged until the whole suite passes. I still test the site myself, by hand, the way a member would. This post is about why that second kind of testing is not optional, even when an AI writes the code and the tests.

## What the automated tests are for

The automated tests are the regression net. A test fails if a rule in the specification disappears. A member who is not an owner cannot change a price. A visitor cannot comment. A purchase cannot be paid twice. When the coding agent changes something, the suite tells me whether it broke something that already worked.

That suite grows with the site. It had 122 tests after the first stage of the Journal work, and more than 150 when the Journal shipped. By the end of the checkout work it was at 266. Each fix adds a test, so the same bug cannot quietly come back.

That is valuable. It is also limited. A test checks what someone thought to write down. It cannot tell me that a page is confusing, that a button has the wrong name, or that the order of a list feels wrong. It passes when the code does what the specification said, even when the specification said the wrong thing.

## What my Q&A found on the Journal

After the Journal was built and every test passed, I used it the way a member would. I came back with a list of changes.

- The feed should open newest first, with other orders available, including most popular.
- Reactions should show as emojis, with the name when you hover.
- You should be able to edit your own posts.
- The Journal menu should go straight to the journal, with Your drafts, New post, and a choice of what to show.
- A visitor who is not signed in should see only public entries on the home page, and should not be able to comment.

None of those were failures. Every test passed. The specification was not wrong, it just had not answered questions that only come up when you sit in front of the page. I called them things I could only feel by using the site, and that is still the best description I have.

## What my Q&A found this week

The same thing happened again with checkout and the class tools. My notes from one session include these:

- On a group's payments page, linking an existing Stripe account went to a page-not-found error.
- Creating a Stripe account opened Stripe in the same window. It should open in a new tab.
- Some buttons did not say what they do. I had to ask what "refresh account" and "stop allowing the site account" actually change.
- In the test editor there was only an Add next question button. There was no way to save a question, and when I went back in, question 1 was not saved.
- A Remove button at the bottom appeared to delete the whole test. If that is what it does, it should say Delete test.
- During a test there was no way back to the lessons.
- The difference between Files and Gallery in the group menu was not obvious.

Some of those are bugs. Most are wording and flow. All of them would have reached a real owner if I had trusted a green test run.

## The bug the health checks missed

One problem was not about wording at all.

After launch, a class page failed because a new database table had been created without giving the site's own database account access to it. The same kind of problem also broke the public calendar on a candidate build, while the health check, the home page, and the sign-in page all answered normally. Anything that only checked those pages would have said the site was fine.

The fix took a minute. The lesson took longer. It went into the project notes, so every new table now gets that access when it is created. The setup script for the checkout tables takes the name of the site's database account, refuses a bad one, and grants access in the same step that creates the table. A person found the failure. The process makes sure it cannot come back the same way.

## Why AI makes this more important, not less

With a coding agent, a whole stage can arrive overnight with its tests passing. That is a real gain, and it moves the risk. The code is faster to write, so the gap between what I meant and what I got can grow faster too.

The agent tests what the specification says. I test what the specification meant. Only one of us knows what Exit 719 is for.

## How I run my Q&A

A few habits have held up:

**Test as a member, not as the builder.** The point is to use the site the way a member or an owner would, not to check the code. The builder already knows where every button is.

**Write it all down, then hand it over once.** I collect everything from a session into one document instead of sending twenty small requests. A weekly usage limit rewards one good list.

**Separate bugs from changes.** A broken link is a bug. A button name that confuses me is a change to the specification. Both get fixed, and the second kind gets written into the document so the next stage does not repeat it.

**Retest after the fix.** The list comes back implemented, and I test it again.

**Turn what bit me into a rule.** If something failed once, I want a test or a written step that stops it from failing the same way again.

## What I want you to take from this

Automated tests tell you the code does what you said. A person using the site tells you whether you said the right thing. You need both. The faster the code arrives, the more the second one matters.

If you build with AI and you have cut back on hands-on testing, I would like to know what it cost you, or what you do instead.

## Come test it with me

Check out the site at [exit719.com](https://exit719.com). It is my live test site, up 24/7. Register, try to break something, and send me what you find. That is the kind of Q&A I cannot do alone.
