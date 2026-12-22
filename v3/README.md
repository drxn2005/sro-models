# Validated character catalogue v3

Source: server owner's authorized Data.pk2 resource set, converted offline.
10,043 complete models passed Khronos glTF validation and Silkryx runtime validation.
Baseline characters, armor, avatars, weapons, pets and monsters use their native resource paths.
Textures and skeletons are embedded. Equipment opacity follows the original material convention.

manifest.json maps original res/...bsr paths to immutable GLB SHA-256, byte count and rig flags.
Only entries with complete=true are published. Rejected/incomplete entries remain listed for diagnosis;
their GLB paths are deliberately absent. Clients must fall back to available armor or a 2D portrait.
Native particles and unsupported custom sockets are not a claim of full game-engine emulation.

This catalogue lives alongside the original v2 assets. No v2 path or tag was changed.
Use an immutable release commit or tag, not a mutable branch URL, in applications.
City inspection update: 41 Chinese character bodies include inspection:spear, converted
from the native male/female spear_stand_city02.ban idle. Existing combat clips remain.
All 41 updated models passed Khronos and Silkryx validation. No geometry was scaled.

Inventory standing update: 99 bodies carry a single sampled frame per native
standing pose, resolved from BSR group states 0/6/61 with default inheritance.
Scene extras map weapon groups to shared poses; poseSources records native BANs.
The renderer assembles a rigid static outfit and does not run an animation clock.
All 99 updates passed Khronos and runtime validation and byte-identical re-export.
One malformed custom BSR (chinaman_necromancer) retains its previous asset.

Item effects and motions (22 December 2026): effects/ holds the shared item glow textures and
particle effects converted to plain JSON/PNG; motions/ holds animation-only GLBs (walk, run, battle,
attack, sit, greet) per body and weapon family. Every file is named by its own SHA-256.
