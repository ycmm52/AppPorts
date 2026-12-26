# app-forge fork notes

This public fork exists for the **mac-app-forge** build pipeline. The
`appforge/local` branch carries the minimal local patches needed by the
app-forge recipe and stays based on the pinned upstream release below.

- Upstream: https://github.com/wzh4869/AppPorts
- Pinned tag: `2.7.1`
- Pinned commit: `d96b5a9e4931032d4026b899b783b9ceaafbaeea`
- Local branch: `appforge/local`

## Builds

Builds are produced by the mac-app-forge repository
(https://github.com/ycmm52/mac-app-forge), which holds the app definitions,
patches and build scripts. Do not build from ad-hoc local changes on this
fork.

## Local changes

- In-app updater download/install disabled.
- Update guardian and update checking disabled.

## Secrets

No credentials, tokens, signing certificates or API keys are stored in this
repository. Never commit secrets here.
