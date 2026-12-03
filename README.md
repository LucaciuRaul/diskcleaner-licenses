# DiskCleaner licenses

The license list that DiskCleaner checks when it starts, and its releases. DiskCleaner is a Windows disk cleanup tool by
Raul Lucaciu; its source is private.

## Download

Each version is a [release](https://github.com/LucaciuRaul/diskcleaner-licenses/releases): download `DiskCleaner.exe`
(and read `README.txt`). It opens only on a PC Raul approved: on a new PC it shows a code to send him. To update, put the
new `DiskCleaner.exe` in place of the old one; your settings, reports and approval stay.

## The license file

`licenses.json` holds only SHA-256 hashes, dates and version numbers:

- `latest`: the newest version, its date and its release page. Older copies (1.1 or later) show "Update available".
- `minimum` (optional): copies below it no longer open and ask for the update.
- `builds`: the hash of each build key that may run. A build whose key is not listed does not open.
- `pcs`: the hash of each approved PC code. DiskCleaner shows its PC code on a new PC; it opens only once the code is
  approved here.

There are no names, no PC codes and no personal data in this repository. Removing an entry stops that build or PC on its
next start; deleting the repository stops every copy.

The file is maintained by a script in the private DiskCleaner repository; do not edit it by hand.
