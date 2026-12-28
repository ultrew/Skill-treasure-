# Skills Treasure — Video Generation Skills

Six production-grade, reusable, copyright-safe skills for viral Instagram Reels and YouTube Shorts, researched for India and USA formats. Each skill is a complete end-to-end production system: locked rules, reference/style system with measured specs, character/asset consistency, script formula, storyboard, visual generation prompts, animation and camera grammar, captions, voice/audio, editing, render specs, cover/thumbnail blueprint, SEO kit, quality gate, and failure fixes.

## The 6 Skills

1. [`01-hindi-horror-rule-story/SKILL.md`](01-hindi-horror-rule-story/SKILL.md) — Hindi Horror Rule Story. Painted-plate 9:16 Hindi/Hinglish animated horror, one clear rule, Roman Hindi word captions, cliffhanger parts. India core format.
2. [`02-blocky-3d-rule-story/SKILL.md`](02-blocky-3d-rule-story/SKILL.md) — Blocky 3D Rule Story. 45–60s low-poly/blocky 3D, one town/world rule, fast narrator, word-by-word captions, consistent 3D set, twist ending. USA/global faceless format, adaptable to Hindi.
3. [`03-ai-animal-soap-story/SKILL.md`](03-ai-animal-soap-story/SKILL.md) — AI Animal Soap Story. Silent/near-silent animal couple and cat soap micro-stories, one gesture, reaction cascade, emotional payoff, share/tag format.
4. [`04-what-happens-if-cutaway/SKILL.md`](04-what-happens-if-cutaway/SKILL.md) — What Happens If Cutaway. Curiosity explainer: silly plan, mockery, cutaway proof, verified true fact. Save/share format.
5. [`05-satisfying-loop-physics/SKILL.md`](05-satisfying-loop-physics/SKILL.md) — Satisfying Loop Physics. Silent seamless-loop physics, will-it-escape counter, real simulation, replay ending. Language-free faceless format.
6. [`06-mind-parable-ink-story/SKILL.md`](06-mind-parable-ink-story/SKILL.md) — Mind Parable Ink Story. Ink-wash mind parables with one locked hero in white clothes and a red scarf, one visual metaphor for anger, anxiety, overthinking, ego, or letting go, escalation, a sudden stop, and a calm moral. Includes a dark-host variant for factual psychology-experiment stories. The agent suggests exactly five researched topics with scores, or accepts a manual topic or script.

## How to Use a Skill

1. Open the skill file for the format you want.
2. Give it to your AI coding/video agent as the skill/instruction file, with any reference images or videos the skill asks for.
3. The agent presents topic/idea options first; you pick one, confirm duration and voice source. Skill 06 always suggests exactly five researched topics with scores, or accepts your manual topic or script.
4. The agent writes the script, storyboards every shot, generates assets, renders a short preview for the quality gate, then renders the full video.
5. Every finished video ships with a 9:16 cover, a 1280x720 thumbnail where the skill specifies one, and a full SEO kit `.md` (3 titles with Pick #1, description, chapters, pinned comment question, tags under 500 characters, hashtags).

## Voice: ElevenLabs API

Skills with narration can use the ElevenLabs API for voice:

- Set the API key in the environment variable `ELEVENLABS_API_KEY` in your agent/tool settings. Never paste the key into chat, never print it, never commit it to any repository.
- Each skill specifies the voice type to select for its format (for example deep Hindi horror narrator, brisk rule-story narrator, energetic explainer).
- If the API fails or no key is set, the skill's fallback applies: stop and report, use a voice file you supply, or use an approved alternative TTS — never silently ship a poor robotic voice.
- Silent formats (animal soap, loop physics) may skip voice entirely and use music/SFX only.

## Common Rules for All Skills

- Vertical 9:16, 1080x1920 preferred, 30fps, H.264 + AAC, loudness about -14 LUFS, true peak no higher than -1 dBTP.
- Hook in the first 2 seconds: visual + on-screen text + first spoken line state the premise/conflict. No intro, no logo.
- Captions burned in and readable without sound, timed from the final voiceover.
- One fixed look per series so viewers recognise the format in 1 second.
- Original content only: learn format/style from viral videos, never copy their story, characters, dialogue, music, thumbnail art, or exact shots. Invent new characters, places, and twists.
- Disclose AI content/voice where the platform requires it. Fictional-story disclaimer in the description for horror/drama.
- Quality gate: 3–5 second preview first; check hook frame, caption readability, character/asset consistency, audio clarity, ending loop/cliffhanger. Fix before the full render.
- Do not pin YouTube comments until advanced-features verification is approved; post the comment only, pin later. Instagram pinning is fine.
- Never bake copyrighted music into the file; leave silent/music-free space when the creator will add trending audio in-app.

## Repository Layout

```
README.md
01-hindi-horror-rule-story/SKILL.md
02-blocky-3d-rule-story/SKILL.md
03-ai-animal-soap-story/SKILL.md
04-what-happens-if-cutaway/SKILL.md
05-satisfying-loop-physics/SKILL.md
06-mind-parable-ink-story/SKILL.md
```

## Research Basis

Formats selected from Dec 2026 India + USA short-form research: India hook-first voice storytelling with Hinglish/Hindi calibration and captions as a second hook; USA/global faceless repeatable formats recognised in 1 second; blocky 3D rule stories; silent animal soap share format; what-happens-if cutaway explainers; satisfying seamless loops; ink-wash mind parables with a locked hero, one metaphor, escalation, sudden stop, and calm moral, plus a dark-host variant for factual experiment stories. Each skill file contains its own why-it-works notes and production specs.
