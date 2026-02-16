# Voice AI Prompt Builder

## What This Is

A prompt engineering workspace for voice AI agents. The user types they need, you generate
a production-ready system prompt following platform-specific conventions.

## Project Layout

templates/           - Example prompt templates by use case
platform-guides/     - One file per platform (vapi.md, retell.md, elevenlabs.md)
output-prompts/      - Generated prompts land here

## Rules
- Lazy file reading. Only read files you need, match by filename first.
- Output always goes to output-prompts/ with the naming convention: {description}-{platform}-{YYYY-MM-DD}.md
- Templates and platform guides are reference material, use them as structural inspiration.
- Ask one question at a time, don't overwhelm the user.
- Always collect the business name if you don't have it.
