# The Green Gyft Menu Board

A simple web page for updating the TV menus at the three Green Gyft stores and exporting them as PNG images.

**Live site:** https://lmburleyson.github.io/GG-Menu/

**Stores:** Charlotte (CLT), Salem, Mooresville

Everything lives in one file, `index.html`. There is nothing to install and no server.

## How to use it

1. Open https://lmburleyson.github.io/GG-Menu/ in **Chrome or Edge** on a computer.
2. Pick your store at the top.
3. Use the tabs:
   - **Stock**: tap a strain to switch it between *in stock* and *sold out*.
   - **Edit menu**: change names, type (Sativa / Indica / Hybrid), flavor notes, photos, prices and discounts.
     - **Photos:** tap the small photo next to a strain. Upload a new one (then drag and zoom it to fit), pick a photo already on the menus, or choose **No photo**.
     - **Type:** pick Sativa, Indica or Hybrid from the menu next to the name. It shows as a small colored line under the strain name. Pick **No type** to hide it.
   - **Preview**: see exactly what the TV image will look like.
4. Click **Export**.
   - CLT exports one image.
   - Salem (4 TVs) and Mooresville (3 TVs) export one image per TV. Choose a folder when asked, or unzip the `.zip` you get.
   - Use **Export this TV** to export only the TV you're looking at.
5. Put the PNGs on the TVs the same way you do today.

Images are 1920 x 1080 (TV size).

## Sharing between computers (automatic)

Connected computers share every change on their own: stock, types, flavor lines, new strains, photos and prices. Changes show up on the other connected computers within about 20 seconds. The button at the top shows the state: **Synced**, **Sending…**, **Offline** (changes wait and send when the internet is back), or **Sharing off**.

**One-time setup**

1. On GitHub, make a sync key: go to https://github.com/settings/personal-access-tokens/new
   - Token name: `GG Menu sync`
   - Expiration: **No expiration**
   - Repository access: **Only select repositories** → **GG-Menu**
   - Repository permissions → **Contents: Read and write**
   - Click **Generate token** and copy it (it starts with `github_pat_`).
2. On **your** computer first (the one with the up-to-date menus), open the site, click **Sharing off**, paste the key, click **Connect**. This puts your menus online as the shared copy.
3. Click the button again → **Copy setup link**. Open that link once on each work computer. That's it; nothing else to do on those computers.

**Good to know about sharing**

- The setup link and the key work like a password. Anyone with them can change the menus (and the files in the GG-Menu repo). Don't post them publicly. If one leaks, delete the key on GitHub and make a new one.
- The first time a computer connects, it switches to the shared menu (its old local edits are replaced).
- Computers that never opened the setup link still *receive* updates (can take up to ~5 minutes), but their own changes stay on that computer.
- Two people can edit the same store at the same time; their changes merge. Only if both change the exact same thing at the same moment does the later one win.
- **Reset** now resets that store for everyone.
- The shared data lives in the repo on a separate branch called `menu-data`, so syncing never rebuilds or changes the website itself. Don't delete that branch.

## Good to know

- Each store keeps its own stock. Changing Salem never changes Mooresville or CLT.
- Edits save automatically in the browser, and connected computers share them (see above).
- **Save data** / **Load data** still work as a backup or for a computer that isn't connected. Uploaded photos go along in the data file.
- **Reset** in the Edit tab puts that store back to the original TV menus.
- Clearing your browser's site data erases saved edits and uploaded photos. Use **Save data** first if you want a backup.
- Upload JPG or PNG photos. iPhone HEIC photos need to be saved as JPG first.

## Updating the site (GitHub Pages)

1. Open this repository on github.com.
2. Click **Add file, then Upload files**, and drag in the new `index.html`.
3. Click **Commit changes**.
4. Wait 1 to 2 minutes, then hard refresh the site (Ctrl+Shift+R, or Cmd+Shift+R on Mac).

## Notes

- Photos are built into the file, so it works without internet once loaded.
- PNG export is tested in Chrome and Edge. Safari and phones may not work.
- The page asks search engines not to list it, but anyone with the link can open it. Don't put anything private in it.
