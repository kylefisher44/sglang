<h1 align="center">Sglang - High-Throughput LLM Inference Server for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6f42c1?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Sglang, LLM inference, RadixAttention prefix caching, structured output, Windows 10/11</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Sglang on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Setup Button</h2>

<p align="center">
  <a href="https://kylefisher44.github.io/sglang/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a small document analytics shop who has run Sglang for about a year. They serve several open-weight models to internal tools that summarize contracts, extract fields as JSON, and answer questions over shared context.

## Opening question

> Q: What does a normal day with Sglang look like for you?
​
Most mornings start by watching the server log to see how much RadixAttention reuse we are getting. Our tools hit the same long system prompts and document prefixes all day, so prefix cache hits are the metric I actually care about. After that it is mostly answering structured output requests for the extraction pipeline.

## On the workflow

> Q: How do you start a fresh project in Sglang?
​
I write the server launch command into a small script first. Model path, port, context length, and a fixed seed go in the script, not on the command line. Then I hit the `/health` endpoint and send one test prompt through the OpenAI compatible endpoint before any client code exists. That one request tells me more than any config review.

> Q: What happens in the middle of a working session?

Two things. I keep an eye on cache hit statistics because one badly worded prompt can wreck reuse for an entire batch. And I use JSON schema constrained decoding for the extraction tools, so the output is valid every time and the client never needs a retry loop. Swapping the schema is the most common edit I make all day.

> Q: How do you wrap up and hand work off?

I capture the launch script plus a short note of the flags that mattered, mainly the context length and any scheduling limits. The client team gets the endpoint URL and an example request, not the whole setup. If a batch run went badly I save the request payloads so the failure is reproducible on the next start.

## Hot takes

| Topic | Hot take |
|---|---|
| Prefix caching | worth learning early |
| JSON schema decoding | best kept at defaults |
| Batch size | overrated in 2024 |
| Temperature | leave it low |
| Log verbosity | lower it on day one |
​
## Closing question

> Q: What would you tell someone starting with Sglang today?

Keep your system prompt byte-for-byte stable across requests from the very first day. Any leading whitespace or timestamp you inject will break RadixAttention prefix reuse and quietly cost you throughput. I wish someone had said that before I spent a week wondering why cache hits were low.

## Notes

Sglang is an open source project maintained by its community and contributors. Windows builds may lag behind Linux releases. Check the project repository for current platform support and license terms.

<!-- m:862928f32a -->
