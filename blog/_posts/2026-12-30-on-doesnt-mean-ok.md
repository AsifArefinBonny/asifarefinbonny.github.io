---
layout: post
title: "“On” doesn't mean “OK”"
subtitle: "What testers can learn from a hard autumn in retail"
date: 2026-12-30
image: /images/retail-on-doesnt-mean-ok.jpg
description: "Hot freezers, gift cards that stopped working and leaked customer data: simple lessons for anyone who tests retail software."
---

It is 2 in the morning in a supermarket in Stockholm. The freezers are on. They are also at 50°C.

![A shop that is switched on, with a warm freezer, a refused gift card and a leaking customer card in the window](/images/retail-on-doesnt-mean-ok.jpg)

<!--more-->

Nobody noticed for hours. The freezers were doing something. It just wasn't freezing.

I test retail software, and that night says a lot about my job. This autumn several retailers in Europe were attacked, and it can happen to anyone in our business. So I read the public reports with a tester's eyes. This is what happened, and what I took from it, with respect for the teams who had to fix it.

## What happened

**Freezers got hot.** The Stockholm shop was not alone. On 2 November, the same kind of thing happened at [dozens of supermarkets in Europe](https://live.euronext.com/en/financial-news/new-cyberattack-supermarket-fridges-sweeps-across-europe), and a lot of food ended up in the bin.

**Gift cards stopped working.** On 2 December, a large gift card company in the Netherlands [took its system offline](https://www.status.intersolve.com/) after an attack. On 21 December it said the cards would probably not work until after New Year. In the UK, another gift card company [had its own incident](https://therecord.media/runa-britain-gift-card-cyberattacks) in November.

**Customer data leaked.** Sometimes it leaked through a supplier. In one case it was [a company that handles customer reviews](https://www.business-standard.com/world-news/europe-cyberattack-france-spain-poland-italy-portugal-banks-power-grids-126122300223_1.html). Names and email addresses were exposed.

A freezer, a gift card and a review form don't have much in common. But each one is something the shop depends on and the customer never thinks about, until it fails. (The reports I read don't show that the cases are connected.)

## My key takeaways

### 1. "On" doesn't mean "OK"

A green light tells you that a system is running. It says nothing about whether it does its job. Ask any freezer in this story.

So check the result too. Did the sale go through? Is the price right? Did the receipt arrive?

### 2. A good error message tells you what to do next

"Error 500" doesn't help a cashier with a long queue. "Gift cards are down. Please use another payment" does.

The first message is written for us. The second is written for the person who has twelve customers waiting and one of them sighing loudly. When I test an error, I want to know if that person can move on.

### 3. Fixed doesn't mean finished

"It's back up!" is a lovely message to get. It is also a good moment to start testing. Is any sale missing? Is any sale counted twice? The day after an outage deserves as much attention as the outage.

### 4. Data you never sent can't leak

This is the cheapest security advice I know. If a supplier only needs an email address, don't send the phone number. Testers can help, because we can look at what is really sent, and not only at what the document says.

## A small checklist

These are general ideas for any team that builds or tests retail software. Use a test environment, made-up data and permission from the right people.

- Turn off one supplier. Can the shop still sell something?
- Make that supplier very slow. Does the queue still move?
- Read the error message out loud. Would a new cashier understand it?
- Turn the supplier on again. Do all the numbers match at the end of the day?
- Look at the test data. Is it made up, or are there real people in it?

If you find something that looks like a security problem, report it to the right people in your company and let the specialists take over.

## If you want to learn more

- [OWASP Top 10](https://owasp.org/Top10/2025/0x00_2025-Introduction/): the most common security risks in web applications. A good place to start.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/): how to test, step by step.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework): the big picture, from preventing problems to recovering from them.

Most of this isn't new, and many of you know it better than I do. If you have a number 5, I would love to hear it.

Until then: check your freezers.

*Views are my own, based on public reports as of 30 December 2026. This post is about retail software in general. It does not describe any specific product or company I work with.*
