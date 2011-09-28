This page describes the four elements of the release process.

# Version suffix
A version suffix is part of the installer download, e.g. “BUSMASTER Installer V1.0.1.exe”.
This has the advantage that the download statistics clearly reflect which versions have been downloaded.
Always the former two versions of the BUSMASTER installer along with its current version will be maintained in the repository for download.

# Tags
“git tag” will be executed every time a new BUSMASTER version is released.
This way an older version can easily be retrieved, whenever technical questions on it evolve.

# Changelogs
A changelog.txt file will be installed together with the application. This is based on the output of “git log”.
It will clearly show which changes have been made since the former version.

# Issue tracker
Anytime an issue is fixed, references to the related commits will be posted to the Issue Tracker.
After the new BUSMASTER version containing the fix is released, this download will also be referenced in the Issue Tracker, before it is finally closed.
