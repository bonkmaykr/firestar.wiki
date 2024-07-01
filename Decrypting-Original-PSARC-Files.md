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
Decrypting DLC already installed on a Vita can be a real pain in the ass, so the best method is to install it to an emulator where F00D won't get in our way.
1. Install the Vita3K emulator on your PC if you do not have it already.
2. Open an FTP connection to VitaShell and copy over all of the licenses in ux0:/nonpdrm/license/addcont/(your Title ID)
3. Download the DLC PKGs appropriate for your region [here](https://nopaystation.com/search?query=wipeout&platform=psv&category=dlc&limit=10&orderBy=completionDate&sort=DESC&missing=Show).  
You need to look for DLC1W2048PACKAGE (WipEout HD Add-On Pack) and DLC2W2048PACKAGE (WipEout HD Fury Add-On Pack) .
4. Install the PKG into Vita3K using the corresponding .rif files you extracted from your real PSVita.
5. In Vita3K, right click WipEout, select Open Folder > DLC.
6. Look for dlc1.psarc and dlc2.psarc and copy them to your ~/.firestar/ folder on your PC.