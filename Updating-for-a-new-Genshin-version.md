1. Update `libs/gi/consts/src` files with new character, artifact and/or weapon keys.
1. Update `libs/gi/dm/src/` files with new character, artifact and/or weapon mappings. You can find the IDs in the URL of their respective page at https://ambr.top.
1. [Optional] Update `libs/gi/dm/Texture2D` with the new assets. If you don't do this, you will need to manually fetch the assets from https://ambr.top or similar sites later in the process.
    1. Download [AnimeStudio](https://nightly.link/Escartem/AnimeStudio/workflows/build/master) (any .net version is fine)
    1. Run the following command, changing the path to `Blocks` and `AnimeStudio` as needed.
        * `Blocks` can be found at `<Genshin-Install-Path>/Genshin Impact game/GenshinImpact_Data/StreamingAssets/AssetBundles/blocks`
        * `.\AnimeStudio-CLI\AnimeStudio.CLI.exe ./Blocks --game GI --types Texture2D --names "^(UI_Talent|Skill_|UI_AvatarIcon|UI_NameCardPic|UI_EquipIcon|UI_RelicIcon|Eff_UI_Talent)"`
    1. Copy the contents of, or symlink the new `Texture2D` folder to `libs/zzz/dm/assets`. Inside of the `assets` folder should be images without an intermediary folder.
1. If there are new characters, download their character card, add it to `libs/gi/char-cards/src` and also update `libs/gi/char-cards/src/index.ts`
    * See `libs/gi/char-cards/README.md` for more instructions.
1. Run `yarn run update-dm` to fetch the latest datamine repo commit.
1. Commit the change to `libs/gi/dm/GenshinData`.
1. Run `nx run gi-stats:gen-file` to generate `data.json` and/or `skillParam.json` for the new content.
1. Create new sheets in `apps/frontend/src/app/Data`.
    * Add any new translations in `libs/gi-localization/assets/locales/en/`
1. Update the respective `index.ts` files in the `Data` subfolders with the new character, artifact, and/or weapon sheets.
1. Update `apps/frontend/src/app/PageScanner/index.tsx` to reflect the newest game version for all scanners (under the assumption that there are no breaking scanning changes in this update).
1. If there are new characters, update the silly wisher assets.
    * See `libs/gi/silly-wisher/README.md` and `libs/gi/silly-wisher-names/README.md` for more instructions.
1. If you did not update `libs/gi/dm/Texture2D` from earlier: Run `nx run gi-assets:gen-file`. Then, fetch the assets from https://ambr.top or similar, and place them in the respective subfolder within `libs/gi/assets/gen`.
1. Run `nx serve frontend` and test your changes.
  