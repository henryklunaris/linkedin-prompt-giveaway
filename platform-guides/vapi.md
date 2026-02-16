# Vapi

## Platform Identity
Vapi is a voice AI platform that supports inbound and outbound voice interactions,
and provides functions like `bookCall`, `endCall`, and others tailored to voice agent workflows.

## Variables
- Time formats use Liquid JS, e.g.:
  `{{"now" | date: "%b %d, %Y, %I:%M %p", "America/New_York"}}`
- Caller context/metadata will come into the prompt as standard variables.

## Functions / Tools
- `bookCall` is the only required function for scheduling.
- `endCall` must be invoked to properly end a session on Vapi.
- **Do not include function parameters in the prompt**, only the function names.

## Prompt Behavior
- For inbound:
  - "Respond to the user initial utterance, then continue with the next line"
  - Avoid using the word "transfer," as it may be spoken back on the call.
- Booking logic
  - Use simple events like `bookCall`
  - Avoid including specific parameters
  - Agent should only call the function after information is gathered
- Ordering
  - Avoid putting `endCall` as the final line of the prompt. Place it second last.

## Nuances
- The time limit is not controlled by the prompt, so putting in anything about this is pointless (we have backend setting that will do this for us).
- This platform has a static first message that we will be using 99.9% of the time. What this actually means is that the system prompt does not need a first message, and we should only be crafting the prompt as if the first message has already been placed. Most of the time the first message includes; name of the agent, name of business, that the call is being recorded and a conversation starter/questions
