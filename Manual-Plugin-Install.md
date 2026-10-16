# Manual Plugin Install: CARL.dll Not Copied Automatically

Normally the CARL2 Launcher copies the **CARL** plugin into your BakkesMod plugins folder for you. Sometimes Windows or an antivirus blocks that copy. Follow the steps below, in order, to fix it by hand.

---

## Step 1: Check if the plugin is already installed but disabled

1. Start **BakkesMod** and **Rocket League**. Wait until BakkesMod has injected into the game.
2. In game, press **F2** to open the BakkesMod menu.
3. Go to the **Plugins** tab.
4. Click **Plugin Manager**.
5. Search for **CARL**.
6. Look at the checkbox next to it:
   - **Unchecked:** tick the checkbox. This is the fix, you're done.
   - **Checked:** the plugin is loaded, so this isn't your problem. Continue with the rest of this guide if CARL2 still can't connect.
   - **CARL is not in the list at all:** the file is missing. Go to Step 2.

---

## Step 2: Download CARL.dll

1. Go to the [CARL2 releases page](https://github.com/LNDRLNDR/CARL2_App/releases).
2. Under **Assets** of the latest release, download **CARL.dll**.

> **Browser or antivirus warning?** Plugins are `.dll` files, so browsers and antivirus tools sometimes flag them. If the download is blocked or deleted, allow it (or add an exclusion for your Downloads folder and the BakkesMod folder in Windows Security), then download it again.

---

## Step 3: Put it in the BakkesMod plugins folder

1. Close **Rocket League** and **BakkesMod**.
2. Press **Windows + R**, paste the following, and press **Enter**:

   ```
   %APPDATA%\bakkesmod\bakkesmod\plugins
   ```

   It usually resolves to:

   ```
   C:\Users\<YourName>\AppData\Roaming\bakkesmod\bakkesmod\plugins
   ```

   > Note the folder name appears twice: `bakkesmod\bakkesmod`.
3. Copy **CARL.dll** into this folder. If a `CARL.dll` is already there, replace it.
4. If Windows says the file is blocked: right-click **CARL.dll**, choose **Properties**, tick **Unblock** at the bottom of the General tab, and click **OK**.

---

## Step 4: Make sure the plugin loads

1. Start **BakkesMod** and **Rocket League**.
2. Press **F2**, open **Plugins**, then **Plugin Manager**, and search for **CARL**.
3. Make sure the checkbox is **ticked**.

If CARL is listed and enabled, start **CARL2**. It should now connect.

---

## Still not working?

- Check that your antivirus hasn't quarantined `CARL.dll` again (look in its quarantine or protection history and restore the file).
- Make sure BakkesMod is fully installed and has run at least once (see [Error 1](https://github.com/LNDRLNDR/CARL2_App/wiki/Error-1)).
- Contact support in the [Discord](https://discord.gg/y4xwPpCyWn).
