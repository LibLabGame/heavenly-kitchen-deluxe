# Base content

The official Heavenly Kitchen content as YAML: every dish, appliance, card, quest, room and translation, the
economy values and the asset paths. Use it to find the ids and fields a mod can patch (see
[docs/modding](../docs/modding/README.md)). The 3D models, icons, textures, music and sounds are not here.

`reference.json` lists everything a mod can name as `base:<id>`: the ids of each registry (with each appliance's
behaviour), every path in the economy (`content/economy.yml`), every text key and every asset path. `schemas/` says
which fields and values each file takes.

Generated from base **1.0.0** (mod format 1) by the release pipeline; do not edit it here, changes
are overwritten by the next release. The compiled file, `base.hkmod`, comes with the game.
