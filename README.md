# Chromemate AI

Backend 1.13.1; credential-free source is in hey-chrome-source.tar.gz. The archive contains server, extension, tests, package-lock and hosting documentation.

## Render build

Use Node.js 24 and build command:

```sh
tar -xzf hey-chrome-source.tar.gz --strip-components=1 && npm ci --ignore-scripts && npm run check && npm test
```

Start: node server/index.mjs. Health check: /readyz. Update the service's actual build setting when deploying; changing a blueprint does not necessarily change an existing manually configured service.

Provider credentials, owner code and tester registry belong in Render Environment and are excluded from this repository. Preserve ACCESS_MEMBERS_JSON; never replace it with an empty list during an upgrade.

## Release status

The release-1.12-acceptance branch is an isolated candidate. Publishing code there does not deploy main. Actual ChatGPT sign-in remains unavailable until OpenAI enables an approved hosted OAuth client and real consent/inference tests pass. Normal ChatGPT credentials are never collected.

Render Free is a testing preview with cold starts and temporary files. The encrypted OAuth file vault requires persistent private storage before production account sessions are enabled. No paid resources are created by these files. See the source archive's HOSTING.md, CHATGPT-INTEGRATION.md and RELEASE-CHECKLIST.md.
