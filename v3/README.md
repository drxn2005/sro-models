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
