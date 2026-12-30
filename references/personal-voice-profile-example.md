# Personal Voice Profile Example

Use this file only as a schema for building a user's own local voice profile. Do not apply it as a default voice.

Create `local/personal-voice-profile.md` when the user wants a persistent private profile. Keep personal writing samples, names, unpublished materials, and company-specific style rules out of the public skill repository unless the user explicitly wants to publish them.

## Profile Schema

```text
# Personal Voice Profile

## Source Basis
- materials reviewed:
- date or version:
- confidence and gaps:

## Scene Scope
- full-strength scenes:
- light-layer scenes:
- scenes where this profile should not apply:

## Core Voice
- stance:
- authority level:
- directness:
- emotional temperature:

## Reasoning Habits
- typical decision axes:
- preferred evidence:
- common boundaries or tradeoffs:
- characteristic openings and endings:

## Rhythm
- sentence length:
- paragraph length:
- use of questions, lists, and short emphasis:

## Diction
- preferred words:
- words used sparingly:
- banned words or patterns:
- known unnatural collocations:

## Scene Adaptation
- public article:
- client proposal:
- executive report:
- email or IM:
- social post:

## Hard Negatives From User Feedback
- rejected phrase:
  failure class:
  preferred correction:
```

Use [反馈修订](correction-propagation.md#required-procedure) to decide which preferences belong here. Apply the profile only when the request calls for that user's voice.
