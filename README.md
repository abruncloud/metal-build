# Metal Build

Manual Linux AMD64 builds of [public upstream source](https://github.com/boxd-sh/virtax/tree/8b14ca6b60289398feee5ab58a68d2617f6577f2).
The workflow fetches the pinned public commit without credentials. No private
repository checkout, infrastructure access, deployment or package publishing.

Run **Linux AMD64** from Actions on main. Successful builds retain unsigned
verification artifacts for three days. Check the source commit in inputs.txt
and verify SHA256SUMS inside the version directory. These are development
builds. See the [source license](https://github.com/boxd-sh/virtax/blob/v0.1.27/LICENSE)
and the notices included with the packages.
