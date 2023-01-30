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

## Neovim Lua

Starting completely from the beginning. First create a `nvim` directory in `$XDG_CONFIG_HOME`. Inside that create a Lua directory `lua`. This directory will contain files that we will require in what was our .nvimrc, because we are requiring them they can be in any structure that's best for our head. There doesn't seem to be a consistent structure people use. This is mine. 


    options
    |
    commands
    |   |    spell.lua 
    keymaps
    |   |    navigation.lua
    |   |    search.lua
    lsp
    |   |    diagnostic.lua
    |   |    lsp_config.lua
    load_plugins.lua
    utils.lua

 A plugin directory is already on the runtimepath. So create the directory. `$XDG_CONFIG_HOME/nvim/plugin` this is where all configuration files for plugins will live (they do not need to be required from init.lua). The actual plugins are no longer kept in .config, This directory is purely for configuration files.


## Iterm 2

