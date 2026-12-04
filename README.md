# pw_halfpedmenu_assets

Ready-made body skins and head slots for **pw_halfpedmenu**.

- Download page: https://github.com/peweko/pw_halfpedmenu_assets
- Direct download (ZIP): https://github.com/peweko/pw_halfpedmenu_assets/archive/refs/heads/main.zip
- Full guide: https://docs.pewestudios.com

- `stream/[skins]`: body skins for men and women, matched to the 12 skin tones of the menu. Do not edit them.
- `stream/[male]` and `stream/[female]`: put your heads here. Up to 128 heads per gender, no ymt or meta editing. Slot `000` holds an example head for each gender (skin tone 7).
- An example hair for each gender (`hair_000`, several colours), to use as `hair` of a head.

Made for game build 3258 (`sv_enforceGameBuild 3258`). A higher build still works, but clothing added after 3258 keeps the default game skin.

## Install

1. On the [GitHub page](https://github.com/peweko/pw_halfpedmenu_assets) click **Code > Download ZIP** (or use the [direct download](https://github.com/peweko/pw_halfpedmenu_assets/archive/refs/heads/main.zip)), extract it and rename the folder to `pw_halfpedmenu_assets`.
2. Put it in `resources` and add to `server.cfg`:
   ```cfg
   ensure pw_halfpedmenu
   ensure pw_halfpedmenu_assets
   ```
3. Restart the server and rejoin.

## Add a head

**The head must be rigged to the freemode skeleton** (the bones of `mp_m_freemode_01.yft` or `mp_f_freemode_01.yft`). Heads with custom skeleton bones do not work: only the head model is replaced, the ped keeps its own `.yft`.

1. Drop the model (`.ydd`) and the texture (`.ytd`) into `stream/[male]` or `stream/[female]`.
2. Rename both with the next free number and do not skip numbers. Replace the example in `000`, or start at `001`.

   | | Male | Female |
   |---|---|---|
   | Model | `mp_m_freemode_01_halfpedmenu^head_000_u.ydd` | `mp_f_freemode_01_halfpedmenu^head_000_u.ydd` |
   | Texture | `mp_m_freemode_01_halfpedmenu^head_diff_000_a_uni.ytd` | `mp_f_freemode_01_halfpedmenu^head_diff_000_a_uni.ytd` |

   The next head is `001`, then `002`, up to `127`. Always use `_u` for the model and `_uni` for the texture, also when the original file ends in `_r`, `_whi` or `_bla`.
3. Each slot has one texture. Another colour is a new head: copy the model to the next number and give it its own texture. A head with several textures (`_a`, `_b`, ...) goes in your own clothing pack.
4. Paint the neck in the plain hex of one of the skin tones.
5. Add the head to `Config.Heads` in `pw_halfpedmenu/config.lua`. `drawable` is the number in the file name:
   ```lua
   ['my_head'] = {
       label      = 'My Head',
       owner      = 'ABC12345',
       model      = 'mp_m_freemode_01',
       collection = 'halfpedmenu',
       drawable   = 0,
       hair       = { collection = 'halfpedmenu', drawable = 0 },   -- the example hair; leave out for bald
   },
   ```
6. Restart the server and rejoin.

Slots without files are empty. Only list heads in `config.lua` that have files.

## Hair

The hair in this pack is an example. Put your own hair in your own clothing pack (any pack works, with as many textures as you like) and list it in `hair` of the head with that pack's `<dlcName>` as `collection`. A head can have several hairs; see the `pw_halfpedmenu` README.
