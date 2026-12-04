---
layout: post
title: Reducing time to delivery
date: 2026-12-04
slug: reducing-time-to-delivery
permalink: /2026/12/04/reducing-time-to-delivery/
---

I am building a community site. This post is about how the time to deliver it got so much shorter.

A system like this used to be a long build. This time I got a working site up in a few weeks, and I did it alone.

## What used to take so long

At my last company I still did the coding, the AWS work, and the version control. The staff was lean. The product was C# on .NET 4, AJAX, and SQL Server. We used libraries that already contained the grids, the editors, and the other controls, so a screen started from a part that existed.

That was still a team. Someone else could look at a page. Someone else owned the stylesheet. Someone else had already built the control I was about to drop on a form.

This time I am solo. Exit 719 is .NET 10, Razor pages, and PostgreSQL, on a Linux machine I set up myself. There is no control library waiting for me, and there is no second developer at the next desk. AI is the assistant I use to review documents and code, and to help with setup. It is not the staff. It does not own the specification, and it does not decide when a stage is done.

## The specification came first

I did not start with the home page. I wrote a specification, I had it reviewed, and I changed it. The review asked for decisions, not more features. That is what turned a description into a build plan.

I built in stages, in the order the specification named. A later stage is not a reason to start a feature early. Checkout waited until the rest of the product was there. If I had built it first, I would have been designing a cash register for a store with no shelves.

When I want a change, I write a prompt document. I read it more than once. I fix the vague lines before I hand it to the bot. The writing is what flushes the idea out. By the time the bot sees it, the feature has a shape: what the screen shows, what it must not do, and what "done" means.

## The assistant, and the limit on it

On this computer I use SuperGrok and Grok Bot. Each one has its own weekly usage limit. When a tool is near the limit, I stop and decide what is worth the rest of the week. That limit is useful. It keeps me from asking for ten half-thought changes at midnight.

I also use Poe when I want another model, or when I want a document review that should not come from the same model that wrote the draft. I send the same review to more than one of them. They do not agree. That is why I do it.

 Grok has been the environment and the long specification work. Poe has been the second opinion. None of them replace the decision.

I have built AWS environments myself for years. This time I gave the bot the prompts, it did the setup, and it saved me a few days. It also set up the GitHub repository, prepared the machine, and pushed the builds to the live site when I told it to. I still decide what gets pushed. The bot does not ship on its own.

## People still have to test it

A whole stage can arrive with its tests passing. That is a real gain, and it moves the risk. The code is faster to write, so the gap between what I meant and what I got can grow faster too.

I still test the site myself, by hand, the way a member would. Automated tests tell me the code does what the specification said. My own Q&A tells me whether the specification said the right thing. A confusing page or a badly named button will not fail a test. Those only show up when you sit in front of the page.

I collect what I find into one document and hand it over once. Then I test it again after the fix.

## Why the weeks were enough

The difference was not faster typing. The hard part was already done: a clear specification, split into stages, reviewed before the code started. The building and the testing could then run back to back.

AI has let one person move at the speed of a small team. It has not let me skip the specification, the review, the stage order, or the hands-on testing. I still read the diff. I still decide what the system is, and I still decide when it goes on the public site.

## So what did it save me
From my experience, I created the site in a few weeks; it would have taken about a year and a half doing it as a single coder.

The live test site is at [exit719.com](https://exit719.com). Register, look around, and send me your feedback.
