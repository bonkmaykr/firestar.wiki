**These instructions are only for PSVita and PSTV users. Vita3K users should read [Installing Mods to Decrypted Game Folder](Installing-Mods-to-Decrypted-Game-Folder) instead.**  
  
1. Download the latest Repatch_ex kernel module from [Github](https://github.com/SonicMastr/rePatch-reLoaded/releases/).
2. Using VitaShell, install the module into your main /tai/ folder
    - Some users will have this on ur0: and others will have it on ux0:, depending on how you configured your Vita when you set up Henkaku.
3. Open config.txt and add the following to the end (replacing ur0: with ux0: if you keep your tai plugins on the memory card):  
    ```
    *KERNEL
    ur0:/tai/repatch_ex.skprx
    ```
4. Save the file, then reboot your Playstation Vita or Playstation TV.
5. Find your game's Title ID.
    - The Title ID is the unique product SKU for your game. It varies depending on how you bought the game (digital download or cartridge) and what country you purchased it in. For cartridges, you can find the Title ID written at the bottom of the spine on the protective cover the game arrived in. Here is a reference if you need help: https://gamefaqs.gamespot.com/vita/620281-wipeout-2048/data
        - United States & Canada, Digital: **PCSA00015**
        - United States & Canada, Physical: **PCSA22003**
        - Europe & Oceania, All Versions: **PCSF00007**
        - Japan, Digital: **PCSC00006**
        - Japan, Physical: **VCJS10002**
        - South Korea, Digital: **PCSD00005**
        - Asia, Physical: **VCAS32009**
6. Open VitaShell again and go to ux0:
7. Create these folders:
    - /repatch/(your Title ID)/PSP2/
    - /readdcont/(your Title ID)/DLC1W2048PACKAGE/PSP2/
    - /readdcont/(your Title ID)/DLC2W2048PACKAGE/PSP2/  

You're done!