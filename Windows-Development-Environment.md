You should follow the steps from Chromium's [Checking out and Building Chromium for Windows guide](https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md) stopping before the `Get the code` step

Before you begin, make sure your system satisfies the [system requirements](https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md#system-requirements).

## Developer Mode

Enable [Developer Mode](https://learn.microsoft.com/en-us/windows/advanced-settings/developer-mode#enable-developer-mode) on machine.

## Antivirus

[Exclusions should be added](https://support.microsoft.com/en-us/windows/add-an-exclusion-to-windows-security-811816c0-4dfd-af4a-47e4-c301afe13b26) for working directories in any active antivirus software ([Defender Antivirus](https://en.wikipedia.org/wiki/Microsoft_Defender_Antivirus) is enabled by default).

## Visual Studio

Install [Visual Studio Community 2022](https://visualstudio.microsoft.com/downloads/) Update 17.8.3, following the instructions in the ["Visual Studio" section](https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md#visual-studio) of the Chromium Windows build instructions. Later versions will probably work, too. The Windows 11 SDK mentioned in Chromium's documentation also works on Windows 10.

For Visual Studio and Windows SDK versions also see https://github.com/google/omaha/blob/main/doc/DeveloperSetupGuide.md#currently-the-supported-toolchain-is-visual-studio-2019-update-161110-and-windows-sdk-100220000.

## Git

If you need to clone `brave-core` or another repo on Windows, install Git (version 2.41 or higher) from https://git-scm.com/downloads. Do not use the version of Git included in `depot_tools`, since it's incompatible with Brave's patching system.

After installing Git, configure it according to the ["Get the Code" section](https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md#get-the-code) of the Chromium Windows build instructions, paying specific attention to the `git config --global` commands.

## Node.js

Install Node.js v24+ from https://nodejs.org/.

## PNPM

Install pnpm v11+ via `npm install -g pnpm@latest` or other methods listed on https://pnpm.io/installation.

## Python

Install Python v3 from https://www.python.org/downloads/windows/. When building, the system uses the `depot_tools` version of Python. Some legacy scripts require Python 2.7.

Python is included in `depot_tools`. At the moment, there are known issues calling out to Python if your system has the version from `depot_tools` PATH'ed.

## Done!

Now you are ready to follow the next step of the build instructions in the [[wiki|Home]].

## Build Acceleration

Developers who work at Brave can find more information on remote build execution [here](https://github.com/brave/devops/wiki/Remote-Build-Execution)

## Build Configuration

Please refer to [this document](https://github.com/brave/brave-browser/wiki/Build-configuration) for information about configuring your `.env` for building Brave.

# Running Brave

It's always best to run Brave from a standard `cmd.exe` shell or via Windows Explorer. There are instances where debug builds of Brave attempt to log to stderr, which will fail and potentially result in unexpected crashes in non-standard shells (e.g., Cygwin, Git for Windows, etc.)

# Troubleshooting

The upstream documentation for [Checking out and Building Chromium on Windows](https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md) has a lot of useful information on configuring Windows, resolving common problems, speeding up builds, etc.

## Clone the Brave repository to `C:\`

We recommend cloning the `brave-browser` Git repository to the top level of your `C:\` drive because:

- Some developers have encountered problems with paths exceeding 256 chars when cloning the repository to a subdirectory.
- Some developers have encountered problems with paths that contain spaces (e.g., the path to your home directory, if your username contains spaces, etc.) and some of Chromium's build tools.

One important caveat to note is that you cannot build Brave from a drive or partition that is mounted within a folder on a different one. You need to ensure the drive/partition with the repository has its own unique drive letter and that you are building from there. Otherwise, you will likely encounter an error when executing `pnpm run init` consisting of `src/testing/generate_location_tags.py` generating an error with `The system cannot find the path specified.`

## Why is my build slow?

https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md#why-is-my-build-slow