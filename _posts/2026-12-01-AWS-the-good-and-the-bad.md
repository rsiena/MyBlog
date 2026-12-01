---
layout: post
title: AWS, the good and the bad
date: 2026-12-01
slug: aws-the-good-and-the-bad
permalink: /2026/12/01/aws-the-good-and-the-bad/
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
10. [People still have to test it](https://rsiena.github.io/MyBlog/2026/11/30/people-still-have-to-test-it/). Exit 719 has a lot of automated tests. Every change arrives as a pull request, and it is not merged until the whole suite passes. I still test the site myself, by hand, the way…
11. This post. What AWS does well, where it costs you, and how Exit 719 uses it.

* * *

I have built AWS environments for years. On Exit 719, for the first time, I did not do it by hand. I gave an AI assistant the prompts, it did the setup, and it saved me a few days. That made me look at AWS again from a little distance. This post is what I think it does well, where it costs you, and how this project uses it.

## What Exit 719 runs on

The site is .NET 10, Razor pages, and PostgreSQL, on a Linux server in AWS. nginx sits in front of the application, and the application runs as a system service. The same build also runs a second site, with its own database, settings, and domain.

AWS also handles the mail. The site's email goes out through Amazon SES, and bounce reports come back through Amazon SNS, which can also send text messages.

That is a deliberately small footprint. Most of the stack is ordinary open software that would run anywhere Linux runs.

## The benefits

**You do not buy hardware.** You rent a server by the hour, size it for today, and change the size later. For a site that is still finding its audience, that matters. I am not paying for the machine I might need next year.

**The breadth is real.** Servers, managed databases, storage, DNS, certificates, mail, text messages, queues, and monitoring all live in one account with one bill. When a project needs a new piece, it is usually already there.

**Managed services take real work off your plate.** Running your own mail server well is a job. SES handles sending, and it tells you when a message bounces. That is one less system I have to keep alive at night.

**Permissions can be narrow.** AWS lets you create a user that can do exactly one thing. The mail settings page on Exit 719 includes a short guide for this. It walks through a user that can send email and publish a text message, and nothing else. If that key ever leaks, the damage is limited to what the key can do.

**Regions and scale are there when you need them.** You can put a server near your users, add another one, or move to a managed database without changing providers. Most small projects never need this. It is still good to know the ceiling is high.

**The knowledge is everywhere.** AWS has been the default for a long time. Documentation, examples, and people who have solved your exact problem are easy to find, and AI assistants know it well. That last point is part of why the setup went so quickly this time.

## The disadvantages

**It is complicated.** There are hundreds of services, and the console is large. The basic job of putting a server on the internet involves networks, security groups, keys, users, and roles. Years of experience made that routine for me. For someone new, it is a steep first week.

**The bill is hard to predict.** You pay for what you use, and it is easy to use something you did not mean to. Data leaving AWS costs money. Storage, snapshots, and addresses that are left behind cost money. Budgets and billing alerts help, and you have to set them up yourself.

**Identity and permissions are a skill of their own.** The same system that lets you create a narrow key also lets you create a dangerous one. A wrong policy can expose far more than you intended, and the error messages do not always tell you which rule is in the way.

**Some services start locked.** A new SES account starts in a sandbox, where it can only send to addresses you have verified, and you request production access before it will send to everyone. That is good protection against spam, and it is a step you have to plan for before launch day.

**You are still the operator.** AWS secures its data centers and its services. Your server, its updates, its firewall rules, your application, and your backups are still yours. Moving to the cloud does not move that responsibility.

**Lock-in grows with every managed service.** A Linux server running .NET and PostgreSQL can move to another provider. A system built from many AWS-only services is much harder to move. That is a trade, and it is worth making on purpose rather than by accident.

**Support costs extra.** The basic level gets you documentation and forums. Faster help from a person is a paid plan.

## How I weigh it for this project

For Exit 719, the trade works. The parts that are hard to replace, such as the application, the database, and the web server, are portable. The parts I use from AWS are the ones that would be a burden to run myself, mainly the mail. If I ever needed to move, the work would be the mail settings and the server, not a rewrite.

The setup was also where AI helped the most outside the code. I already knew what a correct environment looks like. What I did not want to spend was the days of clicking and typing to build one. The assistant did that work from my prompts. I still decide what gets pushed to the live site.

That is the same pattern as everything else in this series. Experience tells you what right looks like. The assistant gets you there faster.

## What I would tell someone starting out

Start small: one server, one database, and the managed services you would otherwise have to run yourself. Set a budget alert on day one. Give every key the least access it needs. Take backups before every deploy, and test that they restore. Write down what you built, so the next person, or the next assistant, can see it.

If you run a small site on AWS, or you moved off it, I would like to hear what tipped the decision for you.

## Come see it running

Check out the site at [exit719.com](https://exit719.com). It is my live test site, up 24/7, running on the setup described here. Register, look around, and send me your feedback.
