# Atom Clicker build workflow

This workflow checks out the original public `Ayfri/Atom-Clicker` source and runs its pinned Bun install/build using GitHub Actions.

It is an initial CI/build verification only. The original project currently uses SvelteKit's Cloudflare adapter; this does **not** yet produce an offline Android WebView package. A separate static/offline packaging pass is required before embedding it in TimeKiller.

The original project is GPL-3.0; retain its license and notices in any derivative distribution.
