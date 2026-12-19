# Watch Video

Watch a video like a human and turn what it teaches into reusable knowledge.

## Workflow
1. Run `scripts/watch.py <url-or-file> --out <dir> --every <seconds>` (10s default, 3s for reels).
2. Read ALL of the timestamped transcript and look at EVERY contact sheet. Never summarise from the title or description.
3. Extract, each point with its timestamp: core idea, method step by step, rules and why, examples/templates/scripts given, mistakes to avoid, key numbers and tools.
4. Deliver in the user's language and adapt to their business and audience when asked: concrete actions, hook/structure/CTA breakdown for reels, or structured notes for courses.
5. When asked to save the knowledge, write a new skill under `~/workspace/custom-skills/<name>/SKILL.md` as instructions for doing the job, not a summary, with a Sources section carrying the link and timestamps used. Ask before overwriting an existing skill.

## Rules
- Timestamps on every claim; separate what the video says from your inference.
- Arabic and Syrian dialect supported; note transcription uncertainty where audio is unclear.
- Respect access controls: only videos the user can legitimately open.

## Creative modes
- Reel autopsy: exact hook, first 3 seconds frame by frame, structure with timestamps, CTA, why it worked, then a version for the user's niche.
- Course distillation: core idea in 2 lines, numbered method, key numbers/tools/examples, mistakes to avoid.
- Podcast mining: 10 most useful ideas with minute marks, top 3 for the user's business.
- Skill forge: turn the video into a new reusable skill adapted to the user's business, sources with timestamps.
- Action sprint: 5 concrete actions for this week, each tied to its timestamp.

## Quality gates
- Verify transcript against frames before quoting; flag unclear audio instead of guessing.
- Dedupe repeated points; keep the earliest timestamp.
- No claim without a timestamp or a visible frame.
