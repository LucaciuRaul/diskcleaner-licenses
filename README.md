# DiskCleaner licenses

The license list that DiskCleaner test builds check when they start. DiskCleaner is a Windows disk cleanup tool by
Raul Lucaciu (Colibri Apps SRL), shared with a few people for testing; its source is private.

`licenses.json` holds only SHA-256 hashes and dates:

- `builds`: the hash of each build key that may run. A build whose key is not listed does not open.
- `pcs`: the hash of each approved PC code. DiskCleaner shows its PC code on a new PC; it opens only once the code is
  approved here.

There are no names, no PC codes and no personal data in this repository. Removing an entry stops that build or PC on its
next start; deleting the repository stops every copy.

The file is maintained by a script in the private DiskCleaner repository; do not edit it by hand.
