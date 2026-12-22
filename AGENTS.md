# Agents: read this first

This is a TypeTorch game (roblox-ts, hot-swapped on live servers). The full playbook is
https://www.typetorch.dev/agents/AGENTS (rules, migration, fresh setup, "What you need to do"). These are the
must-haves.

## Starting a game

- A new game starts with `bunx @typetorch/cli init` in an empty folder. The user runs it: it asks for the Open Cloud
  key, makes the signing keys, publishes the kernel place and deploys. It clones this template and sets up the
  experience's ids, the keys and the kernel. If the user can't run it yet, the playbook's "Fresh setup path" lists
  the local steps.
- Never start a game by copying this template by hand (`cp`, `rsync`, a zip of another folder). Without `init` the
  toolchain and the game's ids and keys are only half set up. A `git clone` without `init` only when the user asks
  for it (the playbook's "Fresh setup path").

## Must-haves

1. **The kernel is in the place.** `ServerScriptService.TypeTorchKernel`, `ReplicatedStorage.TypeTorchKernelShared`
   and `ReplicatedFirst.TypeTorchKernelClient`, from `node_modules/@typetorch/kernel` (`place.project.json`). It loads
   the game; nothing else does.
2. **The framework boots the game.** `src/server/boot.ts` and `src/client/boot.ts` call `startServer` / `startClient`
   from `@typetorch/framework`. Game code lives in modules under `services/` and `controllers/`, never in a `Script`
   or `LocalScript` of its own.
3. **Logs use the debug macros with an area tag:** `$print("[Shop] bought", item)`, `$warn("[Round] ...")` from
   `@typetorch/transformer/macros` (this template's older code imports them from `rbxts-transform-debug`; transformer
   0.3+ takes both). The macros add the `[src/file.ts:line]` prefix; the `[Area]` tag is yours to write, in every new
   line. Not bare `print` / `warn`.
4. **The DEV button** (the framework's dev menu) shows for the experience owner and the game's devs.

**Missing keys are never a reason to drop the kernel.** Keys, deploys and publishing are the user's steps. Without
keys, the kernel still runs a build baked into the place as `ServerStorage.TypeTorchBackup`
(https://www.typetorch.dev/getting-started/fresh-setup#publish-before-you-have-keys). Never replace the kernel and
framework with a start script of your own. If the game really can't run on the kernel, stop and tell the user what is
missing.

## Before you say "published" or "done"

Join the place (a real server, or Studio for local work) and check:

- [ ] The **DEV** button is visible (you are the owner or a dev).
- [ ] F9 > Server shows `[TypeTorch] kernel <version> (API <n>) on a ... server, branch <b>, ...`.
- [ ] On a dev build (Studio, a dev branch), the game's lines start with `[src/<file>.ts:<line>]` (and new lines
      carry an `[Area]` tag). Prod builds compile `$print` / `$warn` to nothing, so there only the kernel's and the
      framework's lines show.
- [ ] After a deploy: `/tt status` or the dev menu shows the artifact and `#seq` you just deployed.

If one of these fails, it isn't done: say which one, and why. If you can't join or see the place yourself, give the
user this list to check and say plainly that it isn't verified yet.
