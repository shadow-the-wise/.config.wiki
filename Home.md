## XDG Environment 

The XDG Base Directory Specification is based on the following concepts:

### Date home

There is a single base directory relative to which user-specific data files should be written. This directory is defined by the environment variable 

    $XDG_DATA_HOME

### Config home

There is a single base directory relative to which user-specific configuration files should be written. This directory is defined by the environment variable 

    $XDG_CONFIG_HOME

### State home

There is a single base directory relative to which user-specific state data should be written. This directory is defined by the environment variable 

    $XDG_STATE_HOME

### Cache home

There is a single base directory relative to which user-specific non-essential (cached) data should be written. This directory is defined by the environment variable 

    $XDG_CACHE_HOME

### Env

If these variables are not already set (you can check by typing `env` in the terminal) they should be added to `.zshenv` create the zshenv file if it does not exist. This will be the only file that remains in the `$HOME` dir all other configuration files will reside in the `.config` directory.

    $XDG_DATA_HOME   = $HOME/.local/share 
    $XDG_CONFIG_HOME = $HOME/.config
    $XDG_STATE_HOME  = $HOME/.local/state
    

## Homebrew

## Neovim

## Iterm 2

