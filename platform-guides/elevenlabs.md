# ElevenLabs

## Platform Identity
ElevenLabs primarily provides speech synthesis and can integrate in voice AI workflows,
but is not itself a call-handling system. Variables here center around STT and TTS.

## Variables
- `{{system__time}}` is the internal time variable you can reference.

## Functions / Tools
- `hangup` is used internally to signal the end of the session.
  - Include exactly `hangup` when you want the call to end.
- Speech settings
  - Voice selection variables
  - Quality or style instructions
- Do not include prompting functions as part of the TTS instructions directly.
  - Instead, use prompting variables to control conversational behavior.

## Prompt Behavior
- Adjust output to match the configured voice style.
- Must handle stop tokens explicitly if the pipeline determines the conversation should end.
- Use `{{system__time}}` in context for time-based confirmations or scheduling responses.

## Nuances
- The time limit is not controlled by the prompt, so putting in anything about this is pointless (we have backend setting that will do this for us).
- This platform has a static first message that we will be using 99.9% of the time. What this actually means is that the system prompt does not need a first message, and we should only be crafting the prompt as if the first message has already been placed. Most of the time the first message includes; name of the agent, name of business, that the call is being recorded and a conversation starter/questions
