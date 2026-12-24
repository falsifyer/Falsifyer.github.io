---
layout: page
title: "Which host should we block?"
kicker: "Phishing triage · TLP:CLEAR · Synthetic case"
description: "Two alerts, one source and a decision that changes when the page is captured."
permalink: /phishing-triage/
---

**Decision at minute five.** Recommend a temporary block on `login.example` and preserve the page capture. Keep `go.example` under review. Ask the incident responder to check whether anyone visited the page. Credential exposure remains unknown.

## What changed my assessment

| Minute | Observation | Decision |
|---|---|---|
| 0–2 | Two alerts cite report 17. A message contains a link to `go.example`. | Count one source. Preserve the message and review the link. |
| 4–5 | Trace 10 follows a redirect to `login.example` and captures a page impersonating a sign-in service. | Recommend blocking the destination host. The redirect alone cannot establish malicious control of the first host. |
| 6–8 | A third host shares a provider. Sign-in records are incomplete. | Leave the third host out of the block. Keep exposure unresolved. |
| 12 | A second capture shows the same imitation page. | Retain the block. Check whether both captures used the same collection system. |

## How I would brief the incident lead

I have high confidence that the destination displayed an imitation sign-in page during the observation window. The captures establish what was displayed. They cannot establish who visited, whether a password was submitted or who operated the page.

I would ask the response team to compare authorised click records with sign-in events for the same interval and document any gaps. An absence of events in an incomplete log cannot settle the question of exposure.

## When to change course

At minute 30, the incident lead should review the original captures, the host names and the scope of any legitimate service affected. If the capture was mislabelled or the page was an authorised simulation, withdraw the recommendation and record the correction. If evidence of credential submission emerges, escalate to account protection.

## A check another analyst can repeat

Remove both page captures. One underlying report and a redirect remain. That takes my decision back to review. Duplicating the original report ten times would leave the decision unchanged.

All names, events and times are fictional. This exercise was prepared with AI assistance. It contains no customer or employer data and describes no live action.

[Read the analytical method](/method/) · [About Martín](/about/)
