# Responsible AI at echocare

How the AI in echocare is designed: what it does, what it does not do and the rules we follow.

> **Please note.** Echocare is in development. This document describes how we are designing the system and what we commit to. It is not a description of a certified product, and nothing here is medical advice.

## What the AI does

Echocare is designed as a team of 10 specialized AI helpers, built on GPT models. Each helper has one job:

| Helper | Job |
| --- | --- |
| Conversation partner | Holds the daily talk, by voice or text |
| Speech | Listens to pace, pauses, clarity and word-finding |
| Memory and thinking | Checks recall and orientation gently, through talk and games |
| Mood | Notices tone, sleep, worry and motivation, and early signs of a hard time |
| Exercise coach | Chooses daily exercises and adjusts how hard they are |
| Long-term memory | Keeps a timeline of months and years, so today can be compared with half a year ago |
| Trend analyst | Tells real slow change apart from ordinary ups and downs |
| Reports | Prepares the monthly report for the specialist |
| Safety | Watches for signs of a crisis at all times and calls in a person |
| Reviewer | Checks every conclusion against the actual conversations |

The first version is planned around speech recovery after a stroke, with five helpers: conversation partner, speech, exercise coach, safety and reports. Memory, mood and support for PTSD are planned for later.

Every person is compared with their own recent weeks and months, not with an average.

## What the AI does not do

- It does not diagnose.
- It does not replace therapy or a doctor's care.
- It does not pretend to be a person. It always says it is an AI.
- It does not tell a person that they are getting worse. Observations go to the specialist, who talks with the person.
- It does not try to keep a person to itself. It encourages time with family, friends and other people.
- It is not an emergency service.

## Who decides

A human specialist reads the results and decides. The monthly report contains charts, short quotes from real conversations that show what changed, and what to look at. It contains observations, never a diagnosis.

If the safety helper hears signs of a crisis, such as thoughts of suicide or sudden weakness or slurred speech, Echocare is designed to stop the usual conversation, share emergency contacts and alert the person or specialist chosen in advance. Crisis steps and who is responsible are to be agreed in writing with each clinic.

## Data and consent

Health data is handled as a special category of personal data.

- A separate consent before anything starts.
- Conversations stored encrypted.
- Deletion of all data at any time.
- Short summaries are kept instead of every raw conversation, and only the part that is needed is sent to an outside AI model.

## Rules we are building for

- **GDPR.** Health data is a special category under Article 9 of the EU General Data Protection Regulation, and we treat it that way.
- **EU Medical Device Regulation (MDR).** Software that monitors health can count as a medical device. We plan to start as a tool that collects observations for specialists, with no medical conclusions for patients, and to seek certification before going further.

## Contact

- Website: [echocare.help](https://echocare.help)
- Email: contact@echocare.help

## Licence

This text is licensed under [CC BY 4.0](LICENSE). The Echocare name and logos are not covered by this licence; see [brand-assets](https://github.com/echocare-help/brand-assets).
