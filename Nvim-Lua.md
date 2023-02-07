## Theme

Find a theme consistent with the terminal. In my case this is Nord theme. `https://www.nordtheme.com/` 

Enable `set.termguicolors = true` in nvim. This will expand the colors to the 256 hex color palette.

## Directory setup

Starting completely from the beginning. First create a `nvim` directory in `$XDG_CONFIG_HOME`. Inside that create a Lua directory `lua`. This directory will contain files that we will require in what was our .nvimrc, because we are requiring them they can be in any structure that's best for our head. There doesn't seem to be a consistent structure people use. This is mine. 
    
    
    after/
    plugin/
    init.lua
    lua/
        options
        |
        commands
        |   spell.lua 
        |   init.lua  
        keymaps
        |   navigation.lua
        |   search.lua
        |   init.lua
        lsp
        |   diagnostic.lua
        |   lsp_config.lua
        |   init.lua
        load_plugins.lua
        utils.lua

## init.lua

Each init file within the directory is used to require the files in the directory. The main init.lua which is akin to the `vimrc`
requires each of the init files in the directories. Example:

    require(lsp.init) 
    require(keymaps.init)


## plugin

 A plugin directory is already on the runtimepath. So create the directory. `$XDG_CONFIG_HOME/nvim/plugin` this is where all configuration files for plugins will live (they do not need to be required from init.lua). The actual plugins are no longer kept in .config, This directory is purely for configuration files.

## Plugins

## keymaps

## options

## commands

