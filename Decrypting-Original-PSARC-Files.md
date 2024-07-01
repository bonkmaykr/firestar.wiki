# Vita3K Emulator
Look for the files in /app/, /patch/ and /addcont/. That's it.

# PSVita / PSTV
This guide assumes you are using a genuine copy with Sony's DRM over it, that you already have the NoNpDrm kernel module installed, and that you have launched the game with it at least once to auto-generate fake licenses. If you have not set up NoNpDrm yet for whatever reason, now would be a good time to go do that.

## Game & Updates
1. Open VitaShell on your PSVita
2. Find the Title ID for your version of the game
    - The Title ID is the unique product SKU for your game. It varies depending on how you bought the game (digital download or cartridge) and what country you purchased it in. For cartridges, you can find the Title ID written at the bottom of the spine on the protective cover the game arrived in. Here is a reference if you need help: https://gamefaqs.gamespot.com/vita/620281-wipeout-2048/data
        - United States & Canada, Digital: **PCSA00015**
        - United States & Canada, Physical: **PCSA22003**
        - Europe & Oceania, All Versions: **PCSF00007**
        - Japan, Digital: **PCSC00006**
        - Japan, Physical: **VCJS10002**
        - South Korea, Digital: **PCSD00005**
        - Asia, Physical: **VCAS32009**
3. Open the encrypted PFS
    - **Digital**: Go to ux0:/app/, look for your Title ID and then press the Triangle button. Select "Open Decrypted" to continue.
    - **Physical**: With the game cartridge inserted, go to gro0:/app/, look for your Title ID and then press the Triangle button. Select "Open Decrypted" to continue.
4. Open the "PSP2" folder, select data.psarc with the marker (Square button). Then press the triangle button, choose Copy.
5. Exit to ux0:/, press Triangle, and create a new folder with the name of your choosing. Open that folder
6. Press Triangle and choose Paste to decrypt the PSARC to the new folder.
7. Open a connection from your computer over FTP or USB, and then copy the decrypted file to your ~/.firestar/ folder on your PC.
8. On your Vita, open ux0:/patch/ and repeat steps 3 to 7 to decrypt the game updates.
    - Also double-check grw0:/ for cartridges if the partition exists.

## HD Fury DLC
***WIP***
1. Download pkg_dec: Windows | [Linux](https://files.worlio.com/users/bonkmaykr/http/firestar/pkg_dec)
2. Open an FTP connection to VitaShell and copy over all of the licenses in ux0:/nonpdrm/license/addcont/(your Title ID)
3. Download the DLC PKGs appropriate for your region [here](https://nopaystation.com/search?query=wipeout&platform=psv&category=dlc&limit=10&orderBy=completionDate&sort=DESC&missing=Show).  
You need to look for DLC1W2048PACKAGE (WipEout HD Add-On Pack) and DLC2W2048PACKAGE (WipEout HD Fury Add-On Pack).
4. Use pkg_dec to decrypt each package file with it's corresponding key, for example:
    ```
    ./pkg_dec --make-dirs=id --license=dlc/DLC1W2048PACKAGE/6488b73b912a753a492e2714e9b38bc7.rif dlc1.pkg
    ./pkg_dec --make-dirs=id --license=dlc/DLC2W2048PACKAGE/6488b73b912a753a492e2714e9b38bc7.rif dlc2.pkg 
    ```
5. Copy the decrypted PSARCs to your ~/.firestar/ folder.