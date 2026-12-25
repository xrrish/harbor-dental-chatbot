**English** · [Bahasa Indonesia](README.id.md)

# Harbor Dental chatbot

![The chatbot page next to its four-step explanation](docs/cover.jpg)

A support chatbot that answers only from a business's own information and shows the source of every reply. It works in English and Indonesian. Harbor Dental Care is a fictional clinic made for this demo.

**[Try the live demo](https://harislabs.site/chatbot/)**

> **Preview only.** This is a personal project, so the source code is private.

## Example

![Two questions, one in English and one in Indonesian, each answered with its source](docs/conversation.jpg)

## How it works

1. The visitor asks a question on the page.
2. The server finds the sections of clinic information that match it.
3. Llama 3.3 70B on Cloudflare Workers AI writes a short answer from those sections only.
4. The reply comes back with the titles of the sections it was given.

## Limits and privacy

- Each visitor can send 12 messages per 10 minutes.
- A daily cap limits AI usage. Past the cap, or if the AI fails, the bot replies with the closest section of clinic information instead.
- Messages are never logged or stored. Only daily counters are kept.
- The bot doesn't ask for personal data, and bookings are simulated.

**Built with** Python (standard library only), JavaScript, nginx and Cloudflare Workers AI
