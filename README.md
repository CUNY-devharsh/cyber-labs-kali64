# cyber-labs-kali64

This repository publishes one thing: the 64-bit machine of Cyber Labs, the lab site for MAC courses at LaGuardia Community College.

Machine: https://cuny-devharsh.github.io/cyber-labs-kali64/

Main site: https://cuny-devharsh.github.io/cyber-labs/

## Why it has its own repository

A GitHub Pages site may hold 1 GB. The two machines that run inside a browser tab need more than that together, so the 64-bit machine has a site of its own.

## Where the source is

There is no source here. The page is in `docs/kali-browser64/` and the build files are in `browser-vm64/` of the main repository, https://github.com/CUNY-devharsh/cyber-labs. Its README explains how the machine works.

The workflow in `.github/workflows/pages.yml` checks the main repository out, builds the machine and publishes it here.

## After a change in the main repository

Open the Actions page of this repository, pick Publish the 64-bit machine, and press Run workflow. The workflow also runs by itself four times a day and publishes only when the files have changed.

## One-time setup

Settings, then Pages, then set Source to GitHub Actions.

This project is a course resource. It is not an official website of LaGuardia Community College or CUNY. Kali Linux is a trademark of OffSec.

## License

Copyright (C) 2026 Devharsh Trivedi

This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 2 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

The full text is in [LICENSE](LICENSE). The short name of this license is `GPL-2.0-or-later`.

This license covers the files written for this project. The machines and the published site also contain software by other people, under their own licenses. [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) lists it.

## How to cite

Press Cite this repository on the GitHub page of this repository. GitHub builds the citation from [CITATION.cff](CITATION.cff). That file also lists the work this project builds on.

In plain text:

Devharsh Trivedi. Cyber Labs: Kali in this tab, 64-bit. 2026. https://github.com/CUNY-devharsh/cyber-labs-kali64
