---
layout: post
title: Switching from Untangle to OPNsense
date: 2026-12-08
slug: switching-from-untangle-to-opnsense
permalink: /2026/12/08/switching-from-untangle-to-opnsense/
---

We ran Untangle at home for over 8 years. The Home edition had the features we needed, at a price that made sense for a house: web filtering, application control, and a policy manager we had tuned over a long time. The interface was simple. The apps sat in a rack, and we could see what was happening on the network without living in a command line.

Then Arista Networks bought Untangle. A couple of years later, the Home edition was gone.

## What Untangle did well

Before the sale, Untangle was a good fit for a technical home user. The platform itself was free. A low-cost Home subscription unlocked the apps that actually mattered.

Policy Manager let us treat devices and users differently instead of running one set of rules for the whole house. Web Filter and Application Control did the day-to-day blocking and shaping. Reports made it easy to see what was going on. There was a real community around the Home product, and the company still treated home users as part of the product, not an afterthought.

We built up a lot of that over the years: policies, filters, and exceptions that matched how we actually use the network.

## What changed after the purchase

Arista Networks acquired Untangle on March 29, 2022, and folded it into its Edge Threat Management line. The software was rebranded. A few months later, an Arista manager said Home licensing would continue for the time being, but also said Arista is not a consumer company and would not focus on Home from a marketing standpoint.

That turned out to be the warning. In March 2024, Arista ended the Home subscriptions. No new Home Protect Basic or Home Protect Plus plans could be bought after March 11, 2024. Existing Home plans, including the older Home Complete and HomePro subscriptions, could be renewed only through April 30, 2024, and only for the current term. After that, each Home subscription simply expired at the end of its term.

The firewall did not disappear. It dropped back to NG Firewall Free: basic routing and security, plus a handful of free or limited apps. The paid apps stopped processing traffic. For a Home user, that is the part that mattered. Web Filter, Policy Manager, full Application Control, Threat Prevention, WireGuard, SSL Inspector, Bandwidth Control, and the rest of the paid library were gone unless you bought NG Firewall Complete, which is a commercial subscription.

We did not want to move a home network onto a business license. We started looking at OPNsense.

## Why OPNsense

OPNsense is an open-source firewall and routing platform, licensed under a 2-clause BSD license. There is no home tier that can be withdrawn. The features we need are in the product, not behind a residential add-on.

It ships a modern web interface and a regular release cycle: two major releases a year, in January and July, plus weekly security updates. Intrusion detection and prevention is built in, using Suricata. DNS is handled by Unbound, including block lists. WireGuard, OpenVPN, and IPsec are all there. If you want application control and web filtering closer to what Untangle's paid apps used to do, there is a plugin called Zenarmor, with a free edition and paid options.

The tradeoff is obvious. Untangle was easier. OPNsense assumes you will learn how a firewall is actually put together: interfaces, aliases, rules, NAT, and services. That is also the advantage. We own the configuration, and we can rebuild it.

## Installing and learning

The install itself is straightforward if you have installed an operating system before. The hard part is the model.

Untangle thought in apps and policies. OPNsense thinks in interfaces and rules. You assign WAN and LAN, you decide what is allowed, and you build from a default-deny stance. VLANs, DHCP, DNS, and VPN are separate pieces you wire together. The documentation is good, but it assumes more networking knowledge than Untangle ever did.

We had years of Untangle habits and a new system that did not map one-to-one. That is where the time goes: not in writing the installer to a USB drive, but in learning where each setting lives and how a change in one place affects another.

## Using Grok to get up to speed

We used Grok to shorten that learning curve.

We asked it to explain OPNsense in Untangle terms: where Policy Manager shows up, how a web filter rule becomes a firewall rule or a Zenarmor policy, how Unbound block lists compare to the old Web Filter, how WireGuard is set up. We had it walk through the first install and a baseline configuration: interfaces, updates, DNS, and a working firewall.

That first pass was useful. It got a working system up much faster than reading the manuals from front to back. It also was not finished work. An assistant can give you a clean default. It does not know the policies you spent years building, and it will happily skip a rule you care about or name things in a way you would not.

## Then we did it again by hand

It's handy to be married to a Cisco-certified network engineer. She's been approached by the NSA many times due to her level of certifications. After we learned the basics, we redid the setup.

The second pass was the real migration. We went through the policies we had created in Untangle over many years and put them into OPNsense one by one: who can reach what, which traffic is filtered, which devices are isolated, and how remote access works. We also set up GeoIP rules so only traffic from countries we allow gets in. Once the policies were in place, we turned on OPNsense's built-in intrusion detection.

That is slower, and it is the only way we trust the result. The AI pass taught us the system and gave us a starting point. The manual pass is what made the new firewall enforce the same decisions the old one did.

We still read the config. We still test it from the devices on the network. The assistant does not decide when the firewall is done.

## Your turn

If you are leaving Untangle, or you have already moved to another firewall, I would like to hear what you're using and how the cutover went. What did you keep, and what did you have to rebuild by hand?
