# Alter Ego skill

Alter Ego is a **Codex skill for real tattoo and piercing artist tasks**. Give Codex a project goal and any available photos, video, notes, or style preferences. Codex uses the skill's instructions to produce an Artist Action Report, content draft, portfolio plan, artist-profile copy, or merchandise concept that fits the supplied evidence.

## Use it in Codex

Attach the actual media or provide paths Codex can access, then start with a request such as:

> Use $alter-ego-skill to prepare a Xiaohongshu photo post from these tattoo photos. Keep the original images unchanged. My goal is to show the work and make the inquiry path clear. Separate confirmed facts from anything I still need to verify.

For video, provide the source clips if you want clip-specific observations. Without readable video, the skill can provide a conditional editing plan and a complete handoff prompt, but it cannot honestly report source timecodes or footage findings.

The report normally presents **Recommendation → Next Actions → Ready to Use**, followed by supporting analysis and a single list of items to confirm. The skill does not assume client permission, execute a prompt in another editing app, publish a post, or predict results.

## What is in this repository

- `SKILL.md`: the executable instructions Codex reads when the skill is used.
- `references/`: task-specific guidance for project, media, content, report, and visual output.
- `assets/style-references/`: visual layout references, not source artwork for a client task.
- `agents/openai.yaml`: the display name and default invocation text.

The earlier interactive AE HTML is a **separate UI prototype**. Selecting a file in that page only previews it in the browser session and places its filename in a draft prompt. The HTML is not the Codex skill, an AI media-analysis service, a video editor, or an upload backend. Run the skill in Codex with real media for actual analysis and deliverables.
