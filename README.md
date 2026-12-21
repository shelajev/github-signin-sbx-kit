# Sign in with GitHub in Docker Sandboxes

Docker Sandboxes restricts outgoing connections by default. An app kit can allow the app itself while leaving its sign-in provider blocked. If the app offers **Continue with GitHub**, include `--kit docker.io/olegselajev241/sbx-github-signin:0.1.0` alongside the browser and app kits.

## Try it with DEV Community

You'll need the [Docker Sandboxes CLI](https://docs.docker.com/ai/sandboxes/) (`sbx`) with Display support, a [Codex login](https://developers.openai.com/codex/auth/) and a personal GitHub account. The command opens a separate Chromium window and starts Codex in your terminal without mounting your current folder.

Codex can access files in the sandbox, including the browser profile. Your GitHub session can stay active after you return to DEV. Only sign in if you trust Codex and the community kits from `olegselajev241` with that session.

```sh
sbx create codex --name devto-github --display --skills off --kit-arg automation=off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.6 --kit docker.io/olegselajev241/sbx-github-signin:0.1.0 \
  --kit docker.io/olegselajev241/sbx-devto:0.1.2 && sbx run --name devto-github
```

This walkthrough leaves out shared agent skills (`--skills off`) and turns off Chromium's browser tools (`--kit-arg automation=off`) so you can try sign-in on your own. GitHub requires neither flag. If Codex asks you to sign in, follow the instructions in the terminal.

Open [dev.to/enter](https://dev.to/enter) in the sandbox browser. Choose **Continue with GitHub**, complete verification and review any permissions there. Keep passwords and verification codes out of chat. If you expected your drafts and see "Build your profile," check which sign-in method you normally use before continuing.

Once you see your DEV dashboard, open a draft yourself and paste a paragraph into Codex for feedback. To reopen the sandbox, run `sbx run --name devto-github`. See the [DEV kit](https://github.com/shelajev/devto-sbx-kit) for a draft review example.

## Network access

The GitHub sign-in kit adds `github.com:443` and `github.githubassets.com:443` for every process in the sandbox. This includes repository pages on github.com. Other sandbox rules still apply. This example covers personal GitHub accounts. If your organization redirects you to a separate sign-in service, this kit doesn't add access to that service.
