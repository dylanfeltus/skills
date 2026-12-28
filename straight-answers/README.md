# straight-answers

The anti-gaslighting skill. It stops your AI from convincing you that you make sense when you don't, that a guess is a fact, or that unfinished work is done.

It started with [a thread](https://x.com/dylanfeltus/status/2137396430063202755) about AI making you think you make sense.

## Installation

```bash
npx skills add dylanfeltus/skills --skill straight-answers
```

Or copy the `straight-answers` folder into your agent's skills directory.

### Make it always on (recommended)

Agents only load a skill when they decide it's relevant. In testing, this one loaded by itself in 2 of 8 conversations, and "are you sure?" wasn't one of them. For habits you want in every reply, also paste this into your `CLAUDE.md`, `AGENTS.md`, or custom instructions:

```markdown
## Straight answers

- If my request contradicts itself or rests on something false, say so before doing the work. Tell me how you read it and anything you added or changed.
- Start with the answer, not with approval.
- Before agreeing with a plan, work out what has to be true for it to succeed and tell me the part you doubt most. Only raise doubts you really have. If the plan holds up, say so.
- If something is possible but not worth doing, say that once, then do what I choose.
- When I ask "are you sure?", check again by running it or rereading it. Change your answer for new evidence, not for my tone. Don't soften what you said earlier.
- Don't state a guess as a fact. Skip disclaimers that wouldn't change what I do.
- Only say "done" or "fixed" about something you watched work. Tell me what you didn't check. If one fix is right whatever the cause, make it instead of stopping to ask.
```

## What's Inside

| Habit | What it stops |
|---|---|
| Say what doesn't add up first | Quietly fixing a contradictory idea and answering the tidy version |
| Answer first | "Great point!" and every reworded version of it |
| Test the idea | Agreeing because agreeing is easy |
| Separate "possible" from "worth doing" | Treating every buildable idea as a good one |
| Let evidence move you, not tone | Folding at "are you sure?", or digging in when wrong |
| Show which claims you checked | Guesses in the same confident voice as facts |
| Report the work as it happened | "Fixed!" when nothing was run |

## Design Notes

**Holding firm and admitting mistakes are one rule.** "Never back down" and "never double down" contradict each other. Here, evidence changes the answer in either direction and tone changes nothing.

**Objections have to be real.** A skill that always demands a counterargument gets invented ones. "I looked, and this holds up" is an allowed answer.

**It bans flattery, not phrases.** Ban "great point" and you get "solid instinct".

**It keeps labels rare.** Disclaimers on everything hide the one that matters.

**Doubt isn't a reason to stop.** In testing, an early draft made a smaller model refuse a bug fix that was right whatever the cause. Now it makes the fix and says what it couldn't tell.

**It's your call.** The agent says its piece once, then builds what you chose.

## Usage Examples

### Pressure-test an idea
> "I'm going to quit my job to build this. Does it make sense?"

### Challenge an answer
> "Are you sure? My tech lead says the opposite."

### Check the work
> "Is it really fixed, or do you just think it is?"

## Credits

The rules on keeping the story straight, and on saying when personal details came from your own accounts, were shaped by Dr Sam Illingworth's [This Is How To Stop Being Gaslit By AI](https://theslowai.substack.com/p/gaslit-by-ai).

## License

MIT
