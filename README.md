# WindowsPS_FolderRedirectionMigration

Two scripts that move users from Omnissa DEM folder redirection to folder redirection by GPO, one user at a time.

## What the scripts do

**`step1.ps1`**
1. Asks for an AD username.
2. Adds the user to the `FolderRedirectionUsers` group and removes them from the legacy DEM groups.
3. Clears the user's AD home directory.
4. Finds the workstations where the user has open sessions on this server and offers to reboot them, so the new folder redirection GPO applies at their next sign-in.

**`step2.ps1`** (after the user has signed back in)
1. Asks for the same username.
2. Copies Desktop, Documents and Downloads from the old location to the new one with Robocopy, keeping timestamps and permissions.
3. Copies everything else from the old home folder into the new Documents folder.

Both scripts loop, so you can work through several users. Type `exit` to stop.

## Setup

- Run both scripts on the file server that holds the users' current data, with the ActiveDirectory PowerShell module installed.
- In `step1.ps1`, set `$legacyGroups` to your DEM group names. If you don't use DEM conditions, comment out `$legacyGroups` and the loops under `# Check legacy DEM groups`. In that case, add a condition to your DEM policies so they skip members of `FolderRedirectionUsers`.
- In `step2.ps1`, set `$sourcePath` (old home folders) and `$destPath` (new redirected folders).

## License

Copyright (C) 2025 [Richamillion](https://github.com/Richamillion). Licensed under the [GNU General Public License v3.0](LICENSE): you can use, share and change it, as long as you keep this credit and share your changes under the same license.
