# Sign in with GitHub in Docker Sandboxes

Use this provider kit when a web app offers **Continue with GitHub**. You choose the account and review the permissions the app requests.

## Check the sign-in page

This test environment starts Codex as the sandbox agent and opens a separate Chromium window for you. You'll need Docker Sandboxes with Display support and access to Codex. Run `sbx env run .` from this directory. Open [GitHub sign-in](https://github.com/login) in the sandbox browser. You can check that the form loads without entering a password.

This local test uses Chromium Display 2.2.3 with browser tools off. To test a full sign-in, combine the provider with an application kit that supports GitHub. Start on the application's own login page and check that you return to that app after signing in.

## Add the provider to an application

From a workspace containing this repository and an application environment, run the following command. Replace `./my-app` with the directory containing the application's `sbxenv.yaml`. The app environment must include Chromium and Display support. The second file adds the provider to the app's kit list. Use a fresh sandbox name.

```sh
sbx env run --name my-app-github ./my-app ./github-signin-sbx-kit/provider.yaml
```

Complete sign-in, verification and consent in the sandbox browser. Keep passwords and verification codes out of chat. Your GitHub session may remain active after you return to the app.

## Network access

The kit allows `github.com:443` and `github.githubassets.com:443` for all processes in the sandbox. This includes repository pages on github.com. Other sandbox policies can already allow GitHub or its API. Review the permissions before signing in with an account that can access private repositories.
