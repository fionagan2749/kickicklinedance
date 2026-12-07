# Claude Code skills

Third-party skills vendored from the AaronGPT Claude Code toolkit list.
Claude Code loads them automatically from this folder.

| Source | Commit | License | Skills |
|---|---|---|---|
| github.com/obra/superpowers | 22f0b46 | MIT | brainstorming, writing-plans, systematic-debugging, ... |
| github.com/remotion-dev/skills | 10b5cd0 | see repo (Remotion: free for individuals and companies of up to 3 people) | remotion-* |
| github.com/greensock/gsap-skills | aed9cfd | MIT | gsap-* |
| github.com/heygen-com/hyperframes | 10562aa | Apache-2.0 | hyperframes, hyperframes-cli, slideshow, media-use, ... |
| github.com/AgriciDaniel/claude-seo | v2.7.1 | MIT | seo, seo-* (plus 20 agents in `.claude/agents/`) |
| aarongpt.ai/resources/aaron-claude-code-toolkit (zip) | downloaded 2026-12-02 | free download | aarongpt-remotion-skill |

To update, re-copy the `skills/` folder of each repo.

## claude-seo runtime

claude-seo needs a local Python runtime (about 600 MB, not committed). In a fresh session run:

    .claude/skills/seo/scripts/claude-seo setup

If the Chromium download is blocked, point it at the container's browser:

    cd .claude/skills/seo && mkdir -p ms-playwright \
      && ln -sfn /opt/pw-browsers/chromium-1243 ms-playwright/chromium-1255 \
      && ln -sfn /opt/pw-browsers/chromium_headless_shell-1243 ms-playwright/chromium_headless_shell-1255
