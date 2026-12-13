# KF HQ — free 3D assets

The free, openly licensed files that KF HQ, the 3D office of KF Agency's internship platform, loads in the browser.
They are served from here through jsDelivr (pinned to a tag), so the platform's own server doesn't have to send them.
Everything here is third-party, under a public-domain or permissive licence. Nothing in this repo is private, and it
contains no KF artwork and no code from the platform.

| Folder | What | Source | Licence |
|---|---|---|---|
| `models/kenney-furniture/` | Furniture Kit 2.0 (office furniture, 33 GLBs) | Kenney, https://kenney.nl/assets/furniture-kit | CC0 1.0 (`LICENSE-kenney-furniture-kit.txt`) |
| `models/kenney-mini/` | Mini Characters 1.0 (10 GLBs + palette texture) | Kenney, https://kenney.nl/assets/mini-characters | CC0 1.0 (`LICENSE-kenney-mini-characters.txt`) |
| `models/pets/` | ShibaInu and Fox from the Ultimate Animated Animal Pack | Quaternius, https://quaternius.com | CC0 1.0 (`LICENSE-quaternius-animals.txt`) |
| `vendor/three-0.187.0/` | three.js r187 (`three.module.js`, `three.core.js`, GLTFLoader, SkeletonUtils) | https://github.com/mrdoob/three.js | MIT (`LICENSE`) |

The GLBs were made smaller for the web: unused animations and nodes were removed. The models themselves are unchanged.

Usage: `https://cdn.jsdelivr.net/gh/kfagenyai/kf-hq-assets@<tag>/<path>`. Tags never change once published. A changed
file gets a new tag.
