# VaultMerge Updates

Download [VaultMerge.vmu](./VaultMerge.vmu) to update a compatible installation of VaultMerge on Windows. On the GitHub file page, choose **Download raw file** and keep the `.vmu` extension.

**You need an existing installation.** The package contains an update for a specific starting executable. For a first installation, obtain a complete VaultMerge release from a trusted source.

## Apply the update offline

1. Save the package in a private local folder. Keep the original executable until you have confirmed the update works.
2. In VaultMerge, open **Settings → Offline update**. Use **Choose update file** or drop the `.vmu` onto the update panel.
3. Select **Update**. VaultMerge checks the signature, the installed executable and the target version before installing.
4. Note the filename VaultMerge displays. Finish your session, close the app and open that executable. Check the version in the window title.

If you use the `Updates` folder beside the executable instead of selecting a file, leave exactly one `.vmu` in that folder.

## If the update fails

A newer version number alone does not establish compatibility. Even builds with the same displayed version can differ. If verification fails, keep your current installation and obtain a package for that exact build or a trusted full release. A GitHub source ZIP cannot be used as an update.

Never upload vault exports, passwords or recovery codes when reporting a problem.
