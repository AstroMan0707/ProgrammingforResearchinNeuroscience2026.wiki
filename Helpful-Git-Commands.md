## First, check if you have Git installed on your device
* In your terminal, type `git --version`
* If you see `git version 2.**.**`, you can skip #1-3 below.
* If it is not downloaded, continue below.

## 1. Install Git in Terminal
1. MacOS
    * `xcode-select --install`
    * confirm download with `git --version`

2. Linux (WSL Ubuntu)
    * `sudo apt update`
    * `sudo apt install git`
    * confirm download with `git --version`

3. Windows
    * Download and run the installer for the official [site](https://git-scm.com/install/windows)
    * During setup, accept defaults
    * confirm download with `git --version`

4. Configure Git Identity
    * `git config --global user.name "Your name"`
    * `git config --global user.email "you@example.com`
    * **USE GITHUB NAME AND EMAIL**