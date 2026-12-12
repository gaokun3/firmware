# Firmware snapshots

- Preserve the firmware/ and companion/ layout, file bytes, symlinks, upstream notices and source records. Keep Android-only userspace files and board sensor configuration out of this tree.
- Review redistribution terms before adding new binaries. This repository does not grant new rights to vendor files.
- For payload changes, update VERSION and the corresponding SHA256SUMS. Verify both lists from their own directories and check symlink targets.
- Keep package recipes, source pins and release workflows in gaokun3/packages. Keep the English and Simplified Chinese READMEs aligned.
