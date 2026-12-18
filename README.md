# Sign in with GitHub in Docker Sandboxes

A sandbox can load an app but block its sign-in page or stylesheets. When an app offers **Continue with GitHub**, add `--kit docker.io/olegselajev241/sbx-github-signin:0.1.0` alongside a browser kit and the kit for your app, as in the DEV example below. You sign in yourself and decide which permissions to grant.

## Try it with DEV Community

You'll need [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) with Display support and a [Codex login](https://developers.openai.com/codex/auth/). The command below opens Chromium with a separate profile and starts Codex in your terminal. It doesn't mount your current folder. If Codex asks you to sign in, follow the instructions in the terminal.

The command below uses community kits from `olegselajev241` on Docker Hub. The DEV kit allows access to dev.to and its assets. For this manual walkthrough, `--skills off` leaves out your shared agent skills and `--kit-arg automation=off` turns off the Chromium kit's browser tools. Neither flag is required for GitHub sign-in.

Codex can still access files in the sandbox, including the browser profile. Your GitHub session can stay active after you return to DEV. Only sign in if you trust the agent and the kits with that session.

```sh
sbx create codex --name devto-github --display --skills off --kit-arg automation=off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.5 --kit docker.io/olegselajev241/sbx-github-signin:0.1.0 \
  --kit docker.io/olegselajev241/sbx-devto:0.1.0 && sbx run --name devto-github
```

Open [dev.to/enter](https://dev.to/enter) in the sandbox browser. Choose **Continue with GitHub**, complete verification and review any permissions there. Keep passwords and verification codes out of chat. If you expected your drafts and see "Build your profile," check which sign-in method you normally use before continuing.

Once you see your DEV dashboard, open a draft yourself and paste a paragraph into Codex for feedback. To reopen the sandbox, run `sbx run --name devto-github`. See the [DEV kit](https://github.com/shelajev/devto-sbx-kit) for a draft review example.

## Network access

The GitHub sign-in kit adds `github.com:443` and `github.githubassets.com:443` for every process in the sandbox. This includes repository pages on github.com. Other sandbox rules still apply. This example covers personal GitHub accounts. If your organization redirects you to a separate sign-in service, this kit doesn't add access to that service.
