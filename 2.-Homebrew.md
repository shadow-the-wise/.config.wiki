## install

Instructions for a supported install of Homebrew are on the [homepage](https://brew.sh/).

This script installs Homebrew to its default, supported, best prefix (/usr/local for macOS Intel, /opt/homebrew for Apple Silicon and /home/linuxbrew/.linuxbrew for Linux) so that [you don’t need sudo after Homebrew’s initial installation](https://docs.brew.sh/FAQ#why-does-homebrew-say-sudo-is-bad) when you brew install. This prefix is required for most bottles (binary packages) to be used. It is a careful script; it can be run even if you have stuff installed in the preferred prefix already. It tells you exactly what it will do before it does it too. You have to confirm everything it will do before it starts

    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

To manage all brews use bundle. This will create a list of all installed packages. Next time your doing a setup it will be easy to remember what was installed.

    brew install bundle
    brew bundle dump --force --file=~/.config/homebrew/Brewfile

## frequent commands

- brew search <app or package name> (search the repository)

- brew install <app or package name> (install app or package)

- brew info <app or package name> (information on the app after installation)

- brew list (list installed packages))

- brew uninstall <app or package name> (remove package)