# New skill: a voice-profile extension for Humanizer

This repository holds my work for **Expedition 3: Extend & Defend** in MKTG 6258, AI Applications in Marketing Strategy. I took an existing open-source Claude skill, made one change to it, and tested the original against my version.

## The original

[Humanizer](https://github.com/blader/humanizer) by Siqi Chen is a skill file (`SKILL.md`) that tells Claude how to remove the habits that make writing sound AI-generated. It has 26 patterns, based on Wikipedia's "Signs of AI writing," and a four-step process: mark the tells, draft a rewrite, check that no fact was lost, then write the final version. It is released under the MIT license.

## The limitation

In Expedition 1, Humanizer removed the tells from my text, but the rewrite felt cold and generic because the skill had nothing of my own writing to match.

## My change

I added one section, **Voice profile**, plus two one-line additions (one in the check step, one in the return format). The skill now reads a profile of how I write before it drafts the rewrite. Five rules limit what the profile can do:

1. The profile sets rhythm, word choice, structure and register. The original patterns still decide what gets cut, so a profile habit that matches a tell loses.
2. The profile is style, never content. The skill may not add a fact, number, name, date or quote I did not supply.
3. At most one personal aside, and only if the profile allows it.
4. A newer writing sample from me overrides the profile.
5. With no profile, the skill works exactly as the original does.

## Files

| File | What it is |
|---|---|
| `SKILL-humanizer-voice.md` | The full modified skill. Rename it to `SKILL.md` inside a skill folder to use it. |
| `humanizer-voice.diff` | Only what I added or changed, compared with the original `SKILL.md`. Start here to see the change. |

The voice profile I used is a separate personal skill that describes my writing: plain words, the point first, the reason in the same breath, and light hedging. It is not included here, because it is my own writing profile.

## How I tested it

I ran the same four texts through the original Humanizer and through my version. They covered product copy, a project summary, a short reflection and a slide caption. I shuffled each pair, hid which version was which, and picked the one that sounded more like me before seeing the key.

| Test | My pick | It was |
|---|---|---|
| 1. Product copy | A | Original |
| 2. Project summary | A | Voice profile |
| 3. Reflection | B | Voice profile |
| 4. Slide caption | B | Voice profile |

**Result:** the voice version won 3 of 4. The one it lost was product copy, where a style profile has little to change.

**A risk I found:** in Test 2 the voice version added "only one reached Warm." That statement is true, but it came from my own notes and was not in the text I gave it. Rule 2 above exists to prevent exactly this.

## Limits

- Four tests and one reader is a pilot, not proof.
- My reasons for each pick were mostly surface features, such as semicolons and fewer choppy sentences. The test shows the profile moves the style in the intended direction. It does not prove the result sounds like me in a deeper sense.
- The rewrites for my version were produced by following the edited instructions in a Claude session. Anyone repeating the test should run the modified skill themselves.

## Recommendation

Use the modified skill as a **supplement** to the original, for my own drafts, with a fact check on every output. Keep the original for everything else.

## Credit and license

The base skill is Humanizer by Siqi Chen, MIT license, copyright 2025. My modified file is a derivative of it, so the original MIT license and copyright notice apply to it. Everything I added is limited to the Voice profile section and the two one-line additions shown in the diff. This repository contains no employer data, customer data or credentials.
