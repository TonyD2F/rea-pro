# rea-pro prompt packs

Synthesized 2026-12-08 from JoasASantos/REA-Prompts (MIT) and the awesome-REA lists (see ../SOURCE.md). One feature per prompt; fill <angle brackets>; static first; evidence per conclusion.

- **Install & verify:** "Check which RE tools are installed (<list>), report versions, and verify each runs. Do not install anything without asking."
- **Explain a feature:** "Explain how <FEATURE> works in <PATH>. Trace from the boundary inward. Tag claims seen/inferred/unknown with locators. End with a behavioral spec and tests."
- **Electron/JS:** "In <app.asar>, trace <FEATURE> from renderer through preload/IPC to main. List channels, webPreferences, and native addons involved."
- **APK:** "In <APK>, find where <FEATURE> is implemented. Manifest/permissions first, then classes. Note Flutter/RN/Unity markers. Static only."
- **Native:** "In <BINARY>, recover <FUNCTION>: inputs, constants, callers. Verify the recovered logic against <N> input cases if a harness exists; state what that does and does not prove."
- **Compare builds:** "Compare <OLD> and <NEW>: inventories first (modules, imports, hashes, versions), then code diffs that matter. Cite evidence IDs."
- **Unknown format:** "Given samples <FILES>, infer the layout: header, fields, records, checksums, each with evidence. Draft a Kaitai Struct. Tag single-sample guesses inferred."
- **Game/port:** "Identify engine+version of <BUILD>, inventory scenes/scripts/assets, then write a unit-by-unit port plan to <TARGET> with a parity check per unit."
- **Protocol/traffic:** "From <pcap/HAR>, map hosts, framing, auth and error paths for <FEATURE>. Defang IOCs; no live contact."
- **Rebuild loop:** "Turn the inventory of <PRODUCT> into a parity checklist (input, expected, check, must-have). Build in an isolated copy, review against the checklist with evidence, fix gaps until must-haves pass twice."
- **Case check:** "Did <PROJECT> really use REA? Check its own repo/docs first, then author posts; label verified / claimed / unverified. Popularity is not evidence."

## Case-study sources (checked lists, not proof)
- awesomerea/awesome-rea — guides/showcases/docs index; official-source warning.
- AIshihzong/awesome-reverse-engineer-anything (CC0) — cases with did-it-really-use-REA checks.
- maluramichael/awesome-reverse-engineer-anything (CC-BY-4.0) — trending RE projects by category.
Use these to find prior art and expected behavior; verify every claim in the primary repo before citing it.
