---
layout: post
title: Anthropic Used Spyware on Paying Customers
description: Claude Desktop scanned some customers' computers for 13 days without telling them. Catching resellers was a real reason to act. It doesn't change what the software was.
author: Beau Henry
date: 2026-12-30 08:00:00 -0600
categories: ai-safety privacy accountability
image: /assets/img/anthropic-used-spyware-on-paying-customers-hero.png
sources:
  - title: "Anthropic: Removing a fraud prevention test from Claude"
    url: "https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude"
    note: "Anthropic's account of the test: the December 15 to 27 window, the share of accounts reached, the data collected, the hashing, and the concession that the code was broader than the test required."
  - title: "Axios: Claude users erupt over secret Anthropic tracking tool"
    url: "https://www.axios.com/2026/12/29/anthropic-backlash-claude-secret-tracking-tool"
    note: "Independent review of the Mac and Windows code. Found no way for users to opt out."
  - title: "Investing.com via Yahoo Finance: Anthropic pulls hidden scanner from Claude Desktop after critics call it 'spyware'"
    url: "https://au.finance.yahoo.com/news/anthropic-pulls-hidden-scanner-claude-212013589.html"
    note: "Reports the live sign-in capture, the 26 checks requested by Anthropic's servers, and Anthropic's October figure of more than 20,000 fraudulent accounts on one network."
  - title: "LiteLoaderCC: Claude risk control report"
    url: "https://github.com/LiteLoaderCC/claude-risk-control-report"
    note: "The developers' technical analysis. The 136-field report came from an offline run with placeholder inputs."
  - title: "NIST Computer Security Resource Center: Spyware"
    url: "https://csrc.nist.gov/glossary/term/spyware"
    note: "Lists several definitions, including the embedded-program definition used here and others that call spyware malicious code."
  - title: "FTC: No, hashing still doesn't make your data anonymous"
    url: "https://www.ftc.gov/policy/advocacy-research/tech-at-ftc/2024/07/no-hashing-still-doesnt-make-your-data-anonymous"
    note: "States that hashed data can still be used to identify users."
  - title: "Anthropic: Privacy Policy, effective December 10, 2026"
    url: "https://www.anthropic.com/legal/privacy"
    note: "Covers device identifiers and fraud prevention. Does not mention antivirus status or disk encryption."
  - title: "PC Gamer: Valve Anti-Cheat does not look at your browsing history"
    url: "https://www.pcgamer.com/uk/gabe-newell-valve-anti-cheat-does-not-look-at-your-browsing-history"
    note: "Reports Gabe Newell's 2014 explanation of the DNS check, including the share of clients affected and the 570 bans."
  - title: "The Register: Anthropic is removing its covert code for catching Chinese competitors"
    url: "https://theregister.com/ai-and-ml/2026/07/01/anthropic-is-removing-its-covert-code-for-catching-chinese-competitors/5265366"
    note: "Reports the earlier Claude Code tracker and an Anthropic engineer's description of it as an experiment launched in March."
---
# Anthropic Used Spyware on Paying Customers

[DISCLOSURE: I've applied to Anthropic's Claude Corps fellowship. I used Claude and ChatGPT to help research my draft of this piece.]

For 13 days in December, Anthropic ran a hidden scanner on some of its customers' computers. The scanner was built into Claude Desktop. It collected hardware identifiers and security settings, then sent a report back to the company. Some of those customers were paying for the app that reported on 'em.

That is spyware. Anthropic had a real reason to build it, and the reason doesn't change the name.

## What it did

[Anthropic says](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) the test ran from December 15 to 27 and reached fewer than 10 percent of Free, Pro, Max and Ultra accounts using the desktop app. It collected machine IDs and hardware serial numbers. It also checked whether the disk was encrypted, whether antivirus was on, and whether an employer or school managed the machine.

Users weren't told. Outside developers found the scanner, a module called Umber Finch, by taking the app apart. [Axios reviewed the code](https://www.axios.com/2026/12/29/anthropic-backlash-claude-secret-tracking-tool) and found no way to opt out.

The module shipped as an encrypted file. According to [the developers who captured it running](https://au.finance.yahoo.com/news/anthropic-pulls-hidden-scanner-claude-212013589.html), Anthropic's servers supplied the key and chose which checks to run. In the one live sign-in they recorded, the server asked for 26 checks. A customer had no practical way to see what was being requested. Anthropic could change the request without updating the app.

The limits are important. Anthropic says the test didn't read chats, documents or anything users typed. The developers found no evidence that it recorded typing. A widely shared figure of 136 data fields comes from [an offline run with placeholder inputs](https://github.com/LiteLoaderCC/claude-risk-control-report). It shows what the code could report. It doesn't show what Anthropic received.

My argument doesn't need the larger number. What Anthropic admits collecting is enough.

## Why the word fits

[NIST's glossary](https://csrc.nist.gov/glossary/term/spyware) lists several definitions of spyware. One describes "...a program embedded within an application that collects information" and periodically reports home without the user knowing. Umber Finch was embedded in an application. It collected information and sent it to its maker. The people using the app didn't know.

Anthropic hasn't said how often each machine reported back. If the answer is once per computer, that's a fair point about the word "periodically." It's a poor defense of the secrecy.

Other definitions in the same glossary call spyware malicious code. I haven't seen evidence of malice here, and I'm not alleging it. Spyware can have a purpose its maker considers legitimate. The user still didn't get a say.

I maintain a fork of ISDi, a tool that scans phones for stalkerware. Stalkerware is a far more dangerous thing. It targets a particular person, often for someone who wants to control them. Umber Finch profiled machines to find fraud. Equating the two would be wrong. They do share one feature, and it's the one that makes software spyware: the person using the device doesn't know it's reporting on them.

## The best defense covers only part of it

Anthropic's fraud problem is real. In October, it said a single network was [running more than 20,000 fraudulent accounts at once](https://au.finance.yahoo.com/news/anthropic-pulls-hidden-scanner-claude-212013589.html). Accounts that look unrelated at login may share a computer. A stable device identifier can connect them.

That explains the machine ID. It doesn't explain the antivirus check.

There's a possible answer. Account farms can fake their hardware, and an odd mix of security settings might expose a fake machine. If that's the reason, Anthropic should say so and show that it worked. Its own account concedes that the code was broader than the test required.

Anthropic also points out that it hashed the identifiers. One key generated by the app was hashed only after it arrived. Hashing hides the original serial number, but the result still works as an identifier. The FTC [has warned companies](https://www.ftc.gov/policy/advocacy-research/tech-at-ftc/2024/07/no-hashing-still-doesnt-make-your-data-anonymous) not to treat hashed data as anonymous. In this case, recognizing the same machine again was the point.

Then there's the privacy policy. [The current version](https://www.anthropic.com/legal/privacy) took effect December 10, five days before the test began. It says Anthropic collects device identifiers and uses personal data to fight fraud. It doesn't mention antivirus or disk encryption. A general line about device data doesn't tell customers that the app will inspect their security settings.

## Secrecy was a choice

The usual argument for silence is that disclosure helps the fraudsters. It's a good argument for keeping detection rules private. Customers can still be told that a scan exists and what kinds of data it collects.

Valve faced a similar accusation in 2014, when users found its anti-cheat software checking their DNS caches. Gabe Newell [explained publicly](https://www.pcgamer.com/uk/gabe-newell-valve-anti-cheat-does-not-look-at-your-browsing-history) what set off the check. He said it had reached less than a tenth of one percent of clients and that 570 cheaters were being banned. Valve hadn't told users beforehand either, so it's no model of consent. But it did say what the check accomplished.

Anthropic's notice doesn't say whether its test caught anyone; it doesn't say whether legitimate customers were flagged.

## This was the second time

In July, Anthropic removed a hidden tracker from Claude Code after a developer found it. An Anthropic engineer [called it an experiment](https://theregister.com/ai-and-ml/2026/07/01/anthropic-is-removing-its-covert-code-for-catching-chinese-competitors/5265366), launched in March, to stop unauthorized resellers and protect against distillation.

Less than six months later, outside developers found another undisclosed test aimed at resellers. Anthropic called this one a test, too. It removed the code after it was caught, again.

After July, Anthropic knew how customers would react to hidden tracking. It shipped Umber Finch without telling them anyway.

The company now says it "...will find ways to be more transparent" about similar tests. That isn't a commitment anyone can check. These would be:

- Tell users before a device scan runs, and list the categories of data it collects.
- Publish how many resellers this test caught and how many legitimate customers it flagged.
- Say who approved a second undisclosed test after the first one got exposed.

Anthropic asks the public to trust it with technology it describes as potentially dangerous. That trust depends on the company disclosing what it does before someone else finds it. Twice this year, someone else found it first.

Anthropic was trying to catch people breaking its rules, and it put spyware on its own customers' computers to do so.