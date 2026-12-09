<h3> NTify is in maintenance mode </h3>

> [!NOTE]
> Because of the Spotify DRM change described below, the maintainer has stopped working on new features. The project is in maintenance mode: contributions are still welcome, and every change merged into `developer` still gets a new release. NTify still works for accounts that can obtain audio keys.

> [!WARNING]
> **Spotify account compatibility**
>
> Spotify has changed its audio DRM/key delivery mechanism. Accounts created after an apparent cutoff date can no longer obtain the audio decryption keys required by librespot. This affects all librespot versions, and playback will fail with `audio key error 0 1`. No workaround is currently known.
>
> This is a Spotify-side restriction, not a librespot configuration issue. See [issue #1649](https://github.com/librespot-org/librespot/issues/1649) for details (locked).

<h4>If Spotify completely removes support for the older DRM and no workaround is available, NTify will be archived</h4>

<p align="center">
  <a href="https://github.com/NTifyApp/NTify">
    <img src="https://raw.githubusercontent.com/NTifyApp/NTify/refs/heads/developer/src/main/resources/ntify.png" alt="Logo" width="80" height="80">
  </a>
<h3 align="center">NTify</h3>
 <p align="center">
    A working Spotify Player for Windows XP.
    <br/>
    <br/>
    <a href="https://github.com/NTifyApp/NTify/wiki">NTify Wiki</a>
    .
    <a href="https://github.com/NTifyApp/NTify/issues">Report Issue</a>
    .
  </p>

![Contributors](https://img.shields.io/github/contributors/NTifyApp/NTify?color=dark-green) ![Issues](https://img.shields.io/github/issues/NTifyApp/NTify) ![Downloads](https://img.shields.io/github/downloads/NTifyApp/NTify/total)

<h3>Info: Free accounts are not supported</h3>

## Table Of Contents

* [About the Project](#about-the-project)
* [The NTify Wiki](#the-NTify-wiki)
* [System Requirements](#system-requirements)
* [Translating](#translating)
* [Built With](#built-with)
* [Getting Started](#getting-started)
* [Usage](#usage)
* [New Login Methods](#new-login-methods)
* [Compiling](#compiling)
* [Contributing](#contributing)
* [Licenses](#licenses)
* [Authors](#authors)
* [Special Thanks](#Special-Thanks)
</p>

## About The Project

![Screen Shot](NTifyShowStable.png)

We originally developed NTify for a computer that runs Windows XP.

<h3>Why use NTify:</h3>

On December 2022, Spotify shutdown it's last version for Windows XP, making this application the only way to listen to it.

## The NTify Wiki

The NTify Wiki is available to help when using NTify.
Check existing issues before reporting a new one.
If not existing, we'll resolve it 😊


## System Requirements

<h4>Recommended</h4>

* OS: Windows XP & above
* Processor: Intel Pentium 4
* RAM: 512MB
* Storage (Without cache): 70MB
* Storage (With cache): 700MB

<h4>Minimum</h4>

* OS: Windows 2000
* Processor: Intel Pentium II 366Mhz
* RAM: 192MB
* Storage (Without cache): 70MB
* Storage (With cache): 700MB

## Translating

<p>If you want to translate this project look into src/main/resources/lang/en.yaml</p>
<p>Create a new file named [ISO 639-1 Language Code].yaml under src/main/resources/lang</p>

## Built With

NTify is built with <a href="https://github.com/NTifyApp/NTify/blob/developer/src/main/resources/setup/thirdparty.html">Thirdparty.html</a>

## Getting Started

### Prerequisites:

- <a href="https://www.videolan.org/">VLC</a> Media Player 3
- Java 8 (Build 151 and higher)

### ***!! Important !!***
- Match VLC's architecture (x64 or x86) to your Java version.

### Install instructions

1. Download the latest version under the Actions or Releases tab
   Run NTify.jar, then review the T&Cs.


## Usage

See [New Login Methods](#new-login-methods).

Then, enjoy streaming.

## New login methods
1. Zeroconf: In a modern Spotify client, choose NTify under devices to authenticate.
2. OAuth: Log into Spotify in the auto-opened browser window, confirm NTify connection, then close it. (needs a HTML5 supported browser)

## Compiling

Clone the repo with `--recursive`, run init.py, build.py, find executable at target/NTify.jar.

## Contributing

Just make your desired changes and open a pull request

### Creating A Pull Request

1. Fork the Project
2. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
3. Push to the Branch (`git push origin <your-branch>`)
4. Open a Pull Request

## Licenses

All files within this repo are licensed under the [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0.txt) 
except when stated otherwise. 
<br>
Copyright to the following images goes to [Anthony](https://twitter.com/intent/user?screen_name=anthonydavenpod):
- The NTify logo
- The setup image


## Authors

* [Werwolf2303](https://github.com/Werwolf2303/)

## Special Thanks

* [Anthony](https://twitter.com/intent/user?screen_name=anthonydavenpod) - For heavily improving the readme, creating the logo, name & rebranding the setup image.
* [Jri-creator](https://github.com/Jri-creator) - ~~For the base setup image (Old era)~~ For basic README contributions/fixes.
<br>
<br>
  <h3>This site/app is not affiliated with Spotify.</h3>

