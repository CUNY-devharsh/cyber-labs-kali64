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
