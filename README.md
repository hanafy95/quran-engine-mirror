# Quran Engine release, byte-for-byte mirror

Copied from https://cdn.quran.ws/qvp/v0.7.0/ and https://cdn.quran.ws/engine/wasm/v0.11.0/ on 2026-11-28; every file checked against
the SHA-256 in the release's VERSION.json (sha256 3c15632c4fa62f7f8d480fa9f3dacdc213e900727c3f0aa08187d83a3fbc2748); the wasm against the hash pinned in the lab.
Never edit a file here. Never mix it with another release.

Credit:
- Quran.ws page data, CC BY 4.0;
- King Fahd Glorious Qur'an Printing Complex, Madinah Mushaf, Hafs;
- Letter division by DigitalKhatt medinamushafanalyzer (commit 056191f), MIT licence;
- the ornaments' origin (traced from KFGQPC mushafs; OFL fonts for font markers);
- Quran Foundation for recitation.

Code: @quran.ws/engine 0.11.0, MIT.

## What this is

An emergency fallback copy of the pinned Quran.ws Quran Engine page data (release qvp v0.7.0, engine wasm v0.11.0) for arabicmentors.com. The site always uses https://cdn.quran.ws first and reads this mirror only if cdn.quran.ws fails.

- Upstream: https://cdn.quran.ws/qvp/v0.7.0/ and https://cdn.quran.ws/engine/wasm/v0.11.0/
- The files are unmodified. Each one was verified by SHA-256 against the release's VERSION.json (the wasm against the hash pinned in the site's code). `.gitattributes` stops git from converting any bytes.
- Served by GitHub Pages at https://hanafy95.github.io/quran-engine-mirror/