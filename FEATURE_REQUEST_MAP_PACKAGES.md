# Feature request: Workshop support for map packages

Hi Divity — feature request for the Workshop, from the Blackwing Station side.

Right now a Workshop entry can only carry script-mod files (`mod.json`, `scripts/*.gsc`, `lua/*.lua`, `images/*.png`), which works great for mods. Our maps are a different shape: a map is a set of zone packages — several mod folders, each with its own `mod.ff`, plus a `mod.json` — that load through Stock Mod Zones. There's currently no way to attach that kind of package to a Workshop entry, so maps can only be listed as Coming Soon while the package itself travels by hand.

Would you consider a map-package entry type for the Workshop? What it would need, from how our maps install today:

- **Files:** whole mod folders (each with `mod.ff` + `mod.json`), not just the script-mod file types — one map is several folders installed side by side into `kronos\mods`.
- **Install step:** after download, the folders need their Stock Mod Zones registration and the `mods.json` switches set (our installer also turns off maps that would clash with the picked one). Happy to share exactly what our one-click installer does so the Workshop install can match it.
- **Size:** map packages are big — a full map runs into the hundreds of MB across its folders, so the current per-file hosting expectations may not fit; release-asset hosting on the author's own repo (the pattern script mods already use) would work for us.
- **Hashing:** the same review flow you use now — author leaves hashes blank, you fill and lock them at acceptance — works for us unchanged.

No rush and no expectation — the Coming Soon listings cover us for now. If it's something you'd entertain, we can provide a small test map package and help test the install path end to end. If it's out of scope for the Workshop, we understand; the listings plus our own installer will stay the route.

Thanks for the Workshop as it stands — the Station submission (PR #86) went through it smoothly.

— Matthew (Blackwing Station)
