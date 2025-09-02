1. Run `nx run zzz-dm:get-hakushin`.
1. Run
    ```
    cd libs/zzz/dm/HakushinData
    git add .
    git commit -m "<Version #>"
    git push origin HEAD:master
    ```
1. Run `nx run-many -t gen-file --projects=zzz-* --skip-nx-cache --verbose`
1. Update `libs/zzz/consts/src` files with new character, faction, disc and/or w-engine keys. You can use the newly updated JSON files in `libs/zzz/dm/src/dm` to fill out the values, making sure to remove any beta characters.
1. Update `libs/zzz/dm/src/` files with new character, faction and/or w-engine mappings. You can use the newly updated JSON files in `libs/zzz/dm/src/dm` to fill out the values, making sure to remove any beta characters.
1. Download the hdiff file from [here](https://sg-hyp-api.hoyoverse.com/hyp/hyp-connect/api/getGamePackages?game_ids[]=U5hbdsT9W7&launcher_id=VYTpXlbWo8).
    * Example hdiff file URL: https://autopatchos.zenlesszonezero.com/pclauncher/nap_global/game_2.1.0_2.2.0_hdiff_drkFctNrNhHuBmBT.zip
1. Open the zip, extract the folder `ZenlessZoneZero_Data\StreamingAssets\Blocks` somewhere.
1. Download [AnimeStudio](https://nightly.link/Escartem/AnimeStudio/workflows/build/master) (any .net version is fine)
1. Run the following command, changing the path to `Blocks` and `AnimeStudio` as needed.
    * `.\AnimeStudio-CLI\AnimeStudio.CLI.exe ./Blocks ZZZ --game ZZZ --types Texture2D --names "^(Suit|ItemSuit|IconRole|IconCamp|IconInterKnot|Weapon_|Icon)"`
1. Copy the contents of, or symlink the new `Texture2D` folder to `libs/zzz/dm/assets`. Inside of the `assets` folder should be images without an intermediary folder.
1. Run
    ```
    nx run-many -t gen-file --projects=zzz-* --skip-nx-cache --verbose
    nx generate @genshin-optimizer/zzz/formula:gen-all-sheets --verbose
    nx generate @genshin-optimizer/zzz/formula-ui:gen-all-sheets --verbose
    nx generate @genshin-optimizer/zzz/stats:gen-all-maps --verbose
    ```
1. Update the template files as needed.
1. Run `nx serve frontend` and test your changes.

See [this PR](https://github.com/frzyc/genshin-optimizer/pull/3032) for an example.