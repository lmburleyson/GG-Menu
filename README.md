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

## What's out (for managers)

Open **https://lmburleyson.github.io/GG-Menu/#order** on any computer or phone. No key or setup needed, and nothing on it can be changed.

- One card per store with how many strains are sold out and when that store's menu last changed.
- A table of every sold-out strain, grouped by Hash holes, Pre-rolls, Gold label, Flower (3.5g) and 1 gram bags, with **Out / In** for each store (– means that store doesn't carry it). **Show every strain** lists in-stock ones too.
- **Copy list** copies a plain-text sold-out list per store to paste into a text or email. **Print** gives a clean white page.
- It refreshes on its own every 2 minutes, or tap **Refresh**.
- It's only as current as the store computers: stock shows up here after someone taps **Sold out** on a connected store computer.

The same view is the **What's out** tab in the editor, with a **Copy manager link** button.

## Syncing between store computers

Syncing computers share every change on their own: stock, types, flavor lines, new strains, photos and prices, within about 20 seconds. The button at the top shows **Synced**, **Sending…**, **Offline**, **Updates only** or **Not syncing**.

**Store computers: type the store password once.** When the site opens on a computer that isn't syncing, it asks for the store password. Type it and tap **Start syncing**. That computer syncs from then on, and won't ask again.
- Capital letters and extra spaces don't matter.
- Tap **Not now** to skip. The computer still gets menu updates, but changes made on it stay on that computer. It asks again the next time the browser is opened, or tap **Not syncing** / **Updates only** at the top any time.

**Setting or changing the store password** (from a computer that's already syncing): tap **Synced** at the top → **Store password** → type it → **Set password** / **Change password**. Use at least 8 characters and something hard to guess, like three words. Changing it doesn't stop computers that already sync; it only changes what new computers type.

**Good to know about syncing**

- Anyone who knows the store password can change the menus, so share it only with staff.
- The password locks the sync key, and the locked copy is kept in the repo. Without the password the key can't be read, which is why a hard-to-guess password matters.
- If the GitHub key is ever deleted or replaced, syncing computers stop and ask for the password again. Connect one computer with the new key (**Not syncing** → *Use a sync key instead*), then set the store password again from it.
- The first time a brand-new computer syncs, it switches to the shared menu.
- Two people can edit the same store at once; their changes merge. Only if both change the exact same thing at the same moment does the later one win.
- **Reset** resets that store for every computer.
- The shared data lives on a separate branch of the repo called `menu-data`, so syncing never rebuilds the website. Don't delete that branch.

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
