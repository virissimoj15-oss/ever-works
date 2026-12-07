# Third-party skills

Skills in this folder copied from public repositories. Each folder keeps its upstream `LICENSE`.

| Skills | Source | License |
| --- | --- | --- |
| figma, hyperframes, hyperframes-cli, hyperframes-registry, media-use, remotion-to-hyperframes, reverse-any-video, slideshow, style-sampling | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Apache-2.0 |
| motion-design, review-loop, sound-design, web-sims | [whaleyxbt/claude-motion](https://github.com/whaleyxbt/claude-motion) | MIT |
| cut-mistakes, cut-silences, edit-video, gsap, hyperframes-video-beats, make-a-video, motion-showreel, short-form-edit, short-form-video, style-library, video-storytelling, website-to-hyperframes | [nateherkai/herk-edit-kit](https://github.com/nateherkai/herk-edit-kit) | MIT |
| reverse-engineer-video | [dotslashsimran/simcraft](https://github.com/dotslashsimran/simcraft) | MIT |
| unslop | [heydamir/unslop](https://github.com/heydamir/unslop) | CC BY 4.0 |
| floorplan | [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | MIT |
| teardown | [elvarofficial/teardown](https://github.com/elvarofficial/teardown) (demo GIFs removed) | MIT |
| pixelfx | [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) | MIT |
| brainstorming, diagnosing-superpowers, dispatching-parallel-agents, executing-plans, finishing-a-development-branch, receiving-code-review, requesting-code-review, subagent-driven-development, systematic-debugging, test-driven-development, using-git-worktrees, using-superpowers, verification-before-completion, writing-plans, writing-skills | [obra/superpowers](https://github.com/obra/superpowers) (skills only, no SessionStart hook) | MIT |
| watch | [bradautomates/claude-video](https://github.com/bradautomates/claude-video) | MIT |
| banca-5-claudes | Prompt technique — reel do Visionário (@visionarionomade). No upstream repo. | Public domain |
| motion-code | Prompt technique — reel do Rafael Franco (@rafaelfranco.ia). No upstream repo. | Public domain |

## Not vendored

The official Remotion skills ([remotion-dev/skills](https://github.com/remotion-dev/skills)) publish no license, so they are not copied here. Install them per machine:

```bash
npx skills add remotion-dev/skills
```

The reanimate skill ([NiazMorshed2007/reanimate](https://github.com/NiazMorshed2007/reanimate), MIT) reverse-engineers web animations and rebuilds them in your project with frame-by-frame verification. Requires Bun 1.1+ on macOS/Linux. Install per machine:

```bash
npx skills add NiazMorshed2007/reanimate -g -a claude-code
```

The open-higgsfield-skills ([mojomast/open-higgsfield-skills](https://github.com/mojomast/open-higgsfield-skills)) package 37 video-director agent skills for ComfyUI. Requires a running ComfyUI server with a capable GPU. No license detected — do not use commercially until confirmed. Install per machine when ComfyUI is available:

```bash
git clone https://github.com/mojomast/open-higgsfield-skills
cp -r open-higgsfield-skills/skills/* ~/.claude/skills/
```

The awesome-opus5-5-videos collection ([yihui-dev/awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos), MIT) is a library of 500+ motion-graphics prompts with their rendered outputs. Not a skill — use the prompts directly in Claude Opus 5.5. No install needed.

## MCP servers (not skills)

**gemini-mcp** ([RLabs-Inc/gemini-mcp](https://github.com/RLabs-Inc/gemini-mcp), MIT) connects Claude Code to Gemini 3 models — image generation (Nano Banana), YouTube analysis, TTS in 30 voices, Veo video, and more. Requires a Gemini API key (Google AI Studio, free tier). Add per machine:

```bash
claude mcp add gemini -s user -- env GEMINI_API_KEY=YOUR_KEY npx -y @rlabs-inc/gemini-mcp
```

## Runtime notes

- `media-use` sends PostHog telemetry; set `CI=1` to opt out.
- `floorplan` may show a waitlist prompt; `FLOORPLAN_NO_PROMPTS=1` disables it.
- `watch` needs `yt-dlp` and `ffmpeg` on `PATH` (see `tools/media/`).
- `reverse-engineer-video` needs `python3` + `numpy`; `tesseract` enables on-screen text.
- `teardown` needs `npm install` inside its folder before building.
