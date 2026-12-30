# Game Sprite Visual Qa Skill for Gemini

![Animated demo](demo.gif)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A game sprite visual QA skill for Gemini that QA-checks generated game sprites visually for consistency, readability, and defects.

This game sprite visual QA is for creators and builders who use Gemini and need a repeatable workflow instead of a one-off prompt. It solves this problem: You need a repeatable game sprite visual QA workflow instead of improvising each time.

**Platform:** for Gemini  
**Tier:** Basic (Biasa)

> Independent project for Gemini. Not official and not endorsed by Gemini.

## What it produces

A complete game sprite visual QA deliverable: compare frames against reference proportions/palette; readability at game size on real backgrounds; defect scan: extra limbs, drift, artifacts; animation smoothness frame by frame; verdict per state with fix prompts.

## Install

To install this game sprite visual QA: paste `GEM.md` as the system instruction when creating a Gem for Gemini, or as the first instruction in a Gemini chat, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (sprite sheets/frames; character reference you own; game size and background; states to verify), then ask it to run the game sprite visual QA workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Hero sprite QA.

Output (shortened):

> Defect list by state.

See `examples.md` for three worked examples.

## Guardrails

- Only QA assets you have rights to use.
- Flag defects; do not silently accept near-misses.

## FAQ

**Is this game sprite visual QA official?** No. It is an independent, MIT-licensed skill for Gemini, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Design Reference Taste Extraction Skill for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-design-reference-taste-extraction)
- [Portable Skill.Md Authoring Guide AI Agent Skill](https://github.com/Alkhasyyatulloh/ai-agent-skill-portable-skill-md-authoring-guide)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
