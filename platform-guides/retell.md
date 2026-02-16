# Retell

## Platform Identity
Retell is a voice AI platform using templating and dynamic prompt variables.
It uses specific tools with dynamic variables for voice calls and interactive logic.

## Variables
- Uses `{{current_time_Europe/Warsaw}}` as the timezone variable.
- Metadata from the call comes in as variables that can be referenced within the prompt.

## Functions / Tools
- `end_call` is the tool to end the session.
- `bookCall` remains the booking action if scheduling is needed.
- No parameters should appear explicitly in the prompt when calling tools.

## Prompt Behavior
- Inbound logic must allow for dynamic follow-up questions.
- Do not include outstanding variables that the platform cannot resolve.
- Standard conversational flow:
  - Respond to initial greeting
  - Continue guided information retrieval
- Common requirements
  - Avoid duplicate questions for information already provided
  - Structured flows should include a fallback routing

## Nuances
- The time limit is not controlled by the prompt, so putting in anything about this is pointless (we have backend setting that will do this for us).
- This platform has a static first message that we will be using 99.9% of the time. What this actually means is that the system prompt does not need a first message, and we should only be crafting the prompt as if the first message has already been placed. Most of the time the first message includes; name of the agent, name of business, that the call is being recorded and a conversation starter/questions
