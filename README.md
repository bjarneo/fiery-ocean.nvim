# Fiery Ocean

A simple, elegant, and dark theme for Neovim.

<p align="center">
  <img src="theme.png" alt="Fiery Ocean Theme Preview">
</p>

> Where the sun dips low, a fiery kiss,  
> On ocean waves, a moment of bliss.  
> The sky ablaze, a vibrant hue,  
> A masterpiece for me and you.

## Installation

Install with your favorite plugin manager.

### lazy.nvim

Add the following to your `lazy.nvim` configuration:

```lua
{
  "bjarneo/fiery-ocean.nvim",
  priority = 1000,
  config = function()
    vim.cmd([[colorscheme fiery-ocean]])
  end,
}
```

## Usage

To use the theme, add the following to your `init.lua`:

```lua
vim.cmd.colorscheme "fiery-ocean"
```