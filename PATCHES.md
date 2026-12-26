# Patches to Frigate

This file lists every change we make to Frigate's own code, so that we can check each one when we upgrade.

**No patches yet; this repo is upstream v0.18.4 plus repo housekeeping only.**

## When to add an entry

Add an entry in the same pull request as the change if it touches Frigate's code or build files, such as `frigate/`, `web/`, `migrations/` or `docker/`. Number entries in order (P001, P002 and so on) and don't reuse numbers.

Repo housekeeping, such as this file and the README, doesn't need an entry.

## Entry format

> **Template, no patches yet.** P001 below is an example, not a real patch.

```
## P001: Replace logo and app icons
Files: web/images/branding/*, web/public/images/*, web/src/components/Logo.tsx
Why: TRADEMARK.md does not allow the Frigate logo in a distributed fork
Added in: v0.18.4   PR: #<number>   Owner: <name>
Can it be dropped? No
How to test: open the login page and check the logo and browser tab icon
```
