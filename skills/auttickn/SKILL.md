---
name: auttickn
description: Turn a feature of a web app into a narrated tutorial video and a help article with auttickn, from the app's own code. Use when the user wants a tutorial, demo or help-center video, or a help article, of a flow in an app whose repository you can read, or mentions auttickn. Covers onboarding the app (app conventions), declaring the path from the code, the validation loop, the script and the recording, through the auttickn MCP.
---

# auttickn: tutorial videos from the code

You read the app's repository and declare the exact path a viewer should see
(the **path**). auttickn does not decide anything: it replays your path
on the published app (the **environment**), tells you the **first** target that
failed, and, once it passes, records the video and narrates it.

You need the auttickn MCP connected (`/mcp`, with OAuth or an organization API
key). OAuth works on every plan, the free evaluation included; an organization
API key needs Pro.

## 0. Account and connection

If the MCP tools (`list_environments`, `validate_path`, …) are not
available, stop and tell the user:

1. They need an auttickn account. It is free: the free evaluation covers 2
   tutorials, no card. Create it at https://app.auttickn.com/register.
2. Then connect the auttickn MCP with OAuth, requesting the scopes
   `auttickn:mcp offline_access` (in Kiro CLI, set `"oauthScopes"` to those
   two; otherwise it adds `stub` and the server answers `invalid_scope`).

Continue once they say it is connected and the tools show up.

## Rules

- Never ask for, read, print or send app credentials. The login is stored in the
  environment by a person in the auttickn web app (Settings → Environments, or the
  `credentialsUrl` link); you only describe the login form.
- Declare from the code. Do not guess from screenshots of other apps.
- Mark `commits: true` on the click that saves, sends, pays, publishes or
  deletes. It is not executed in a validation, only once in the recording.
- Validations cost: 3 free per tutorial, the 4th reserves the tutorial's credit,
  10 is the hard limit. Fix the path from the report before sending again.
  The credit comes from the account: the free evaluation (2 tutorials, once), a
  pack or Pro. The 3rd `propose_script` and `record_tutorial` use the same one.
- When a tool answers `reason: purchase_required`, the account has no credits
  left: give the user the `purchaseUrl` and stop. Do not retry until they say
  they bought a pack or Pro.
- When a tool answers `reason: email_unverified`, the user must verify their
  email (the link is in their inbox) before a 2nd tutorial or before getting
  the files: tell them, wait for them to confirm, then call the tool again.

## 1. Onboarding the app (once per app)

1. `list_environments`. Pick the environment for the app (production, staging or a
   preview, published and public; no localhost, no VPN). It needs a `projectId`
   to keep app conventions. Create one only when none fits; calling
   `create_environment` again makes another project.
   If the list is empty or none fits:
   - read in the repository the published URL of the app (deploy config, env
     files, README) and, if it has a login, the login page;
   - **confirm the URL with the user before creating**: the URL in the code may
     be a dev one;
   - `create_environment` with `url`, `loginUrl` when there is a login, and
     `projectName` (the app name). Leave `disposable` out unless the user says
     the environment is disposable: with it, the validation also runs the
     actions that save data. Never send a username or password.
   If the app has a login and `hasCredentials` is false, give the user the
   `credentialsUrl` from `create_environment` (or Settings → Environments in
   the auttickn web app for an existing environment), ask them to save the login
   there, and wait for them to confirm before the first validation.
   If `credentialsRefused` is true, the site refused the stored login at the
   last attempt: validations and the recording are blocked (409) until the user
   updates it there (the list shows "Login refused, update it").
2. `get_conventions` for that project. If they exist, read them and skip to 2.
3. Otherwise discover them in the repository, and confirm with the user (the PM
   or the dev) what you could not see in the code:
   - **routes**: where the routes are defined and the URL of each screen.
   - **testAttribute**: the attribute the app uses for tests (`data-testid`,
     `data-test`, `data-cy`, stable `id`s, `name` on inputs). If none, say so:
     you will rely on `href`, `id`, `name`, placeholders and accessible names.
   - **widgets**: chat bubbles, tours, cookie banners, toasts that cover the
     screen, and how to turn them off for a recording (query param, flag).
   - **loginForm**: the login URL and how the form looks (fields, submit). Never
     the values.
   - **demoData**: what has to exist in the account for the flows to make sense,
     and what may be created by the video.
   - **notes**: anything that changes the accessible names (counters in menu
     items, translated labels), lists whose order changes, modals and drawers.
4. `save_conventions`. Each save is a new version; keep them short and factual.

## 2. Declaring a tutorial

1. Agree with the user on the **steps**: what the video shows, in order, in the
   user's words (one action or one screen per step).
2. `create_tutorial` with `featureName`, `environmentId` and `steps`.
3. Write the path from the code, one action per interaction, in order:

```json
{ "op": "click", "stepIndex": 0,
  "pageUrl": "https://app.example.com/overview", "pageUrlAfter": "https://app.example.com/features",
  "fingerprint": { "role": "link", "name": "Features", "nth": 0, "selectors": ["a[href=\"/features\"]"] } }
```

- `op`: `click | type | select | hover | press | scroll`; `value` for `type`
  and `select` (realistic demo data, short).
- `stepIndex`: the step this action belongs to.
- `pageUrl`: the screen where it happens; `pageUrlAfter` when it navigates.
  Same base domain as the environment. Getting these right matters: auttickn opens
  `pageUrl` when the screen it is on differs.
- `fingerprint.selectors`: the strongest selectors you found in the code, best
  first (test attribute, `id`, `name`, `href`). They are tried **before** the
  accessible name. Playwright selectors work (`button:has-text("Next")`,
  `>> nth=1`).
- `fingerprint.role` / `name`: the ARIA role and the accessible name a person
  sees (label, button text, `aria-label`, placeholder). `nth` only when the
  same role+name repeats on the screen.
- Never send `origin` or `effect`.

## 3. The validation loop

1. `validate_path` with `tutorialId`, `commit` (the commit you read) and
   `path`. Then `get_validation` with `waitSeconds: 60` until `done`.
2. `ok` or `stopped_before_commit`: it passed; go to 4.
3. Otherwise read the report and fix **only** the action at `ref` (`p{n}` is the
   index in your `path`):
   - `not_found`: the target is not on that screen. Read `compact` (the screen
     as auttickn perceives it: roles, names, indexes) and the screenshot. Check
     `pageUrl` of this and the previous action, the selector, the name.
   - `covered`: it exists but something is on top (a menu, a modal, a toast).
     Close it in the path or use the app conventions to turn the widget off.
   - `action_failed`: found, but typing/selecting failed (wrong element kind,
     option not offered).
   - `navigation_failed`: the URL did not load (wrong route, blocked).
   - `login_failed`: the stored login did not work; tell the user, it does not
     count against the tutorial.
   - `lost` (status) or `timeout`: send the same path again.
   If the cause was something the app conventions should have told you, update them
   with `save_conventions`.

## 4. Script and recording

1. Optional but recommended: `propose_script` with a one-paragraph `summary` and
   the `intents` of each step (why it matters, from the code), the tone and the
   language. Review it with the user, `edit_script` (one line per step),
   `approve_script`. Approved means frozen.
2. `record_tutorial` with the same `commit` as the last passing validation. The
   commits run now, once. Follow `get_job` until `completed`; give the user
   `pageUrl` (the tutorial page in the auttickn app) together with
   `outputs.video`, `outputs.article` and `outputs.screenshots` (one per step,
   in order). Video and article links expire in 7 days; `get_job` again mints
   new ones. If `completed` comes with `reason: email_unverified` and no
   `outputs`, give the user `pageUrl` to watch it, ask them to verify their
   email, and call `get_job` again once they confirm. If `failed`, follow its
   `error` (the credit was returned).
