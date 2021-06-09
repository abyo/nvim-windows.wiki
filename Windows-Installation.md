Windows installation is funky when it comes to LUA and compilers for neoVim. Here's a step by step installation for my config on Windows 10!

Obviously, you need neoVim to be installed on your machine before reading past this message. If you don't have it installed, [you can follow this article](https://dev.to/ritikadas/using-neovim-as-an-effortless-way-to-edit-code-installation-and-setup-guide-for-windows-10-5dhc). Stop before the title **Configuring NeoVim – the easiest way**.

## Step 1: Installation

First, let's start by installing stuff to make this config works.

- LUA is installed with [WinLua](http://winlua.net/), necessary for the config in general
- Git is installed with [Git](https://git-scm.com/downloads), necessary for tree-sitter and git plugins
- GitCLI is installed with [GitCLI](https://cli.github.com/), necessary for the `Octo` plugin
- Choco is installed with [Choco](https://chocolatey.org/install), necessary to install the compiler (llvm)
- Scoop is installed with [Scoop](https://scoop.sh/), necessary to install lazygit
- Hack Nerd font is installed with [Hack](https://github.com/ryanoasis/nerd-fonts/releases/download/v2.1.0/Hack.zip), necessary for some plugins icons

Don't forget to reboot your computer after installing everything. Let's move on to specific plugins now.

## Step 2: Open neoVim

Before installing specific plugin stuff, we need to open neoVim to install our package manager `packer`. Simply launch neoVim, launch a file in the config (init.lua for example) then type `:PackerSync`. At this point, neoVim should ask you if you want to install Packer, just press `y` then follow instructions.

Before going to next step, use scoop to install fzf and ripgrep: `scoop install fzf ripgrep`

## Step 3: Lazygit, glow & tree-sitter

Now that our package manager is setup and that plugins are installed, we need to type a command to make the `lazygit/glow` plugins work, simply open a powershell in admin then type: `scoop install lazygit glow`. Done!

### Tree-sitter

This plugin is mandatory and offers better syntax highlighting (and way more...), the issue is that it's pretty confusing to install on Windows.

First, we need to install the compiler (llvm), simply open a powershell in admin then type: `choco install llvm`. Next, you need to download the pre-compiled parsers by using [this link](https://github.com/nvim-treesitter/nvim-treesitter/suites/2333878319/artifacts/49201263) or [this one](https://cdn.discordapp.com/attachments/833397619233521724/851120448745766942/tree-sitter-windows-x64.gz). Unzip the compressed file in `C:\Users\<USER>\AppData\Local\nvim-data\site\pack\packer\start\nvim-treesitter\parser`. Done!

## Step 4: Profit!

At this point the generic installation is done.