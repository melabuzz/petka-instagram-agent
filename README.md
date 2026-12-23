# Petka Instagram agent

An AI agent I built to answer Instagram messages for [Petka](https://petka.online/), the pet care app I founded in Albania. It replies in Albanian or English, and passes the conversation to a person when it should.

## The problem

People message Petka for two different reasons. Some need someone to look after their pet, and others want to become pet sitters. Each group needs different answers and a different link, and nobody wants to wait hours for them.

## What it does

- **Understands who is writing.** It works out from the conversation whether someone is an owner, a sitter or both.
- **Guides them to the next step** with the right sign-up link.
- **Saves the lead,** including the city and what the person needs, so the team has the context.
- **Knows when to stop.** Complaints, safety concerns and partnership requests go to a person, and the bot stays silent until the team hands the chat back.
- **Respects a "STOP".** Anyone can switch off the automatic replies, and back on again.

## How it works

```mermaid
flowchart TD
    A[Instagram message] --> B[Webhook checks Meta's signature]
    B --> C{Can the bot reply?}
    C -->|Opted out or with the team| D[Stay silent]
    C -->|Yes| E[Claude reads the chat and writes a reply]
    E <--> F[(Supabase: leads and messages)]
    E -->|Needs a person| G[Team inbox gets an alert]
    E --> H[Second check corrects the Albanian]
    H --> I[Reply sent on Instagram]
```

## Choices I'm proud of

**Good Albanian matters.** AI models can slip in smaller languages, and a pet owner won't trust a clumsy message. Every Albanian reply goes through a second AI editor with a glossary. If the edit drops a link or gets too long, the original is sent instead.

**It fails politely.** If the AI is unavailable, the person still gets a friendly message and the team gets an alert.

**It only replies to people who write first,** and each person has a daily limit, which keeps costs under control.

**It doesn't guess.** The agent only states facts it was given. It never gives veterinary advice or invents prices, and it doesn't pretend to be human.

## Built with

Claude, Meta's Instagram API, Supabase and Netlify Functions, in plain JavaScript with no extra packages.

## About the code

The code is private, because the agent is built for a real service. This page explains what it does and how it works.

## Rights

© 2026 Armela Vogli, Melabuzz. If you'd like to know more about how it's built, get in touch.

[melabuzz.co](https://melabuzz.co/en/) · [LinkedIn](https://www.linkedin.com/in/armelavogli/)
