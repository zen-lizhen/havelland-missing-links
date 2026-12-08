# Havelland Missing Links

**Live page:** https://zen-lizhen.github.io/havelland-missing-links/

An early prototype of a community observatory west of Berlin. It is a night map with two ways in:

- **I live near a data center.** Pick a site in Wustermark, Nauen or Berlin. Lines of light leave it and fade into fog, because who it powers is not public.
- **I use AI and the cloud.** Pick a service. Lines reach you out of fog, because which building and which town serve you is not public.

Beside the map, a six-step trail shows each link's evidence: record, claim, residents, inference or speculation. It also names who holds each missing piece, and links every fact to its source.

Facts are as of 7 December 2026. Positions are approximate and line weights are illustrative, because usage is not published. Not affiliated with any company or organization named.

## How it is built

One static `index.html` with no build step. It loads Inter fonts from Google Fonts and the world outline from the Apache ECharts 4.9.0 map data on jsDelivr. Notes that visitors add stay in their own browser.
