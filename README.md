# Voice AI Prompt Builder

## Setup

### Claude Code (Terminal)

1. Clone the repo:
   ```bash
   git clone https://github.com/your-username/voice-ai-prompt-builder.git
   cd voice-ai-prompt-builder
   ```
2. Open it with Claude Code:
   ```bash
   claude
   ```
3. Ask for a prompt:
   ```
   give me a prompt for an inbound FAQ agent for Acme Corp on Vapi
   ```

### Cursor

1. Clone the repo and open it in Cursor
2. The `CLAUDE.md` file will automatically give the agent context
3. Open the chat and ask for a prompt — same as above

## Usage

Just describe what you need in plain language:

- `"build me an appointment booking agent for a dental clinic on Retell"`
- `"I need an outbound lead gen prompt for a SaaS company, ElevenLabs"`
- `"customer service agent for a pizza shop on Vapi"`

The agent will ask a few clarifying questions, match your use case to a template, apply platform-specific conventions, and save the result to `output-prompts/`.

## Supported Platforms

| Platform | Guide | Key Conventions |
|----------|-------|-----------------|
| **Vapi** | `platform-guides/vapi.md` | `{{now}}` time variable, `transferCall` / `endCall` functions |
| **Retell** | `platform-guides/retell.md` | `{{retell_call_id}}`, `end_call` function |
| **ElevenLabs** | `platform-guides/elevenlabs.md` | `{{system__time}}`, `hangup`, static first message |

## Adding Templates

Drop a new `.md` file in `templates/` following the existing structure (Role, Rules, Context, Call Flow, Communication Rules, etc.). The agent will automatically pick it up when it matches a user's request.

## Learn more
If you'd like to learn how to create production ready voice builds, join us here: https://voiceaibootcamp.com/
