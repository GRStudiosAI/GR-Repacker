# Goes In Repack

This directory contains supporting files and utilities for repacks created with **GR Repacker v2.1**.

## Contents

- **MD5:** Contains the QuickSFV checksum verification utility and its configuration.
- **Verify BIN files before installation.bat:** Launcher used to verify repack files before installation.
- **_Redist:** Contains supporting redistributable files.

## Setup Instructions

Before distributing your repack, customize the verification files to match your repack's filenames and directory structure.

### Step 1 — Edit the BAT File

Open:

`Verify BIN files before installation.bat`

Edit the filenames and directory paths inside the BAT file to match the files and folders used in your repack.

Make sure the references point to the correct locations.

### Step 2 — Edit QuickSFV.ini

Open:

`MD5\QuickSFV.ini`

You only need to change the MD5 checksum filename referenced in this INI file.

Set it to the actual name of the checksum file you intend to distribute.

Do not change unrelated configuration settings.

### Step 3 — Generate MD5 Checksums

1. Open the MD5 folder.
2. Run the included checksum scanner.
3. Scan the files inside the Goes In Repack directory.
4. Generate the MD5 checksum file.

### Step 4 — Clean Up the MD5 File

1. Open the generated checksum file in Notepad++.
2. Delete unnecessary introductory text, titles, comments, and header information at the top.
3. Keep only the actual MD5 checksum entries.

**Important:** Do not delete the hashes, file markers, or filenames.

### Step 5 — Update the File Paths

Because the checksum file is stored inside the MD5 folder while the files being checked are in the parent directory, update the paths.

1. In Notepad++, press `Ctrl + H`.
2. In **Find what**, enter:

   `* `

3. In **Replace with**, enter:

   `*../`

4. Select **Replace All**.
5. Save the checksum file.

Example:

Before:

`c32b62399772c307c7928ab79bf9e856 * LICENSE`

After:

`c32b62399772c307c7928ab79bf9e856 *../LICENSE`

The `../` prefix tells the checker to look one directory level above the MD5 folder.

### Step 6 — Test Your Verification

Before distributing your repack:

1. Confirm the BAT file references the correct files and folders.
2. Confirm QuickSFV.ini references the correct checksum filename.
3. Confirm the checksum file contains only valid MD5 entries.
4. Run the BAT file.
5. Verify that the checker finds and successfully verifies the files.

## Important Reminders

- Update the BAT file for every repack with different filenames or directory structures.
- Update the checksum filename in QuickSFV.ini.
- Generate new MD5 hashes whenever repack files change.
- Remove unnecessary header information from the checksum file.
- Apply the required `../` path adjustment.
- Always test verification before distributing your repack.

## Credits

Developed for **GR Repacker v2.1**.

**GR Studios AI LLC**

*Where Imagination Meets Intelligence.*
