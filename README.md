<img src="docs/readme/icon.svg" width="96" height="96" alt="">

# Stillo

Every public [Stillo](https://stillo.org/) repository in one clone, and the place for [discussions](https://github.com/0xhashit/stillo/discussions) about Stillo.

## Clone everything

    git clone --recurse-submodules https://github.com/0xhashit/stillo.git

The repositories are git submodules, so `--recurse-submodules` is what fetches them. After a plain `git clone`, run this inside the folder:

    git submodule update --init

## What you get

| Folder | What it is |
| --- | --- |
| [stillo-desktop](https://github.com/0xhashit/stillo-desktop) | The desktop: Wayland compositor, shell, Settings, Notes, Calendar and Software Update |
| [stillo-linux](https://github.com/0xhashit/stillo-linux) | The Stillo Linux installation image and the release workflows |
| [stillo-files](https://github.com/0xhashit/stillo-files) | File manager |
| [stillo-terminal](https://github.com/0xhashit/stillo-terminal) | Terminal |
| [stillo-mail](https://github.com/0xhashit/stillo-mail) | Email client |
| [stillo-monitor](https://github.com/0xhashit/stillo-monitor) | System Monitor |
| [stillo-backup](https://github.com/0xhashit/stillo-backup) | File backups and restore points |
| [stillo-drivers](https://github.com/0xhashit/stillo-drivers) | Hardware detection and drivers |
| [stillo-agent](https://github.com/0xhashit/stillo-agent) | AI agent overlay |

To install Stillo instead of reading its source, start at [stillo.org](https://stillo.org/download.html).

## Stay up to date

This repository records one commit of each Stillo repository and moves to the newest ones once a day. To get them yourself at any time:

    git pull
    git submodule update --init --remote

## Work on the code

A submodule starts out on a fixed commit, not on a branch. Switch to `main` in the one you want to change:

    cd stillo-files
    git switch main

Commits and pull requests go to that repository, not to this one. Each folder's README says how to build it. To build all packages or the installation image, [stillo-linux](https://github.com/0xhashit/stillo-linux#building) puts the sources together in one tree.

## Questions, ideas and bugs

Ask questions and share ideas in [Discussions](https://github.com/0xhashit/stillo/discussions). Report a bug in the repository of the app it is about, or in [stillo-desktop](https://github.com/0xhashit/stillo-desktop/issues) when you are not sure.

## License

Apache-2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). Each submodule has its own LICENSE and NOTICE.
