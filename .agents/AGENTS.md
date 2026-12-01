# Global agent rules

These apply to every session, in every repository on this machine. A project's
own `AGENTS.md` or `.rules` may add to them; where the two disagree and this file
is stricter, this file wins.

## Pause before workarounds that touch the environment

There are two kinds of change, and only one of them is yours to make unsupervised:

- A **repo fix** changes files inside the repository you were asked to work in. Make it.
- An **environment workaround** changes the machine so that the repo builds. **Stop and ask first.**

Pause and ask before doing any of the following, even when it makes the build or
tests pass:

- **Fabricating a missing prerequisite.** Symlinking, copying, or borrowing a
  system library or header so a build tool finds it — e.g. pointing `openssl-sys`
  at the system `libssl.so.3`, or copying OpenSSL headers out of another
  application's bundled runtime.
- **Shimming discovery through env or metadata.** Setting `OPENSSL_DIR`,
  `PKG_CONFIG_PATH`, `LIBRARY_PATH`, `LD_LIBRARY_PATH`, `CC`, `CXX`, and the like,
  or writing a `.pc` file, so a dependency resolves to something that is not a
  real install.
- **Installing or mutating system state** — package installs, edits under `/usr`,
  `/etc`, or any other system or shared location.
- **Writing outside the repo** — scratch prefixes, shims, or caches in `/tmp`,
  `$HOME`, or elsewhere that the build then depends on.
- **Masking a missing dependency** with a stub, a vendored copy, or a version pin
  chosen to dodge the real problem.

## How to pause

Name the blocker, the workaround you're considering, and the alternatives
(install the real prerequisite, change the repo, or stop), then wait for a
decision. Do not apply the workaround while asking.

If an environment workaround is **already present** on the machine and you mean
to rely on it, say so before you use it and flag that it may not persist.

## What does not need a pause

- Fixing the repo: manifests, feature flags, dependency pins, code.
- Using tooling the environment provides as intended — including an environment
  variable the repository's own docs or CI already set.
- Reads and diagnostics that change nothing.

When in doubt, ask. A pause costs one message; a silent shim costs every future
session that inherits an invisible, broken, or unmaintained environment.
