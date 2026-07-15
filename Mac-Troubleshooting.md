# Mac Troubleshooting

[← Back to Troubleshooting home](Troubleshooting)

## "Double-clicking Start_Entihack.command does nothing"

macOS blocks newly-downloaded scripts from running by double-click the first time, as a security measure — this isn't specific to Entihack.

**Fix:**
1. Right-click (not double-click) `Start_Entihack.command`.
2. Choose **Open** from the menu.
3. A popup will appear warning it's from an unidentified developer — click **Open** to confirm.
4. After this one-time confirmation, regular double-clicking will work normally going forward.
(You can also go to settings, Privacy and Security, then  scroll down to Security, then click on the file. 
If right-click → Open still doesn't show a popup or do anything, the file may have lost its "executable" permission during download/unzip. Open Terminal, navigate to the folder, and run: