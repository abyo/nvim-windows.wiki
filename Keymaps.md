My mappings can be found in the [keymap file](https://github.com/abyo/nvim-windows/blob/main/lua/settings/keymap.lua). Also, here's the format for the mapping table below. **Keys are case sensitive.**

|  Mode  | Mapping |       Description       |
|:------:|:-------:|:-----------------------:|
| Normal |   C-s   | This is just an example |

A quick reminder:

- `C` is `CTRL`
- `S` is `SHIFT`
- `M` is `ALT`
- `Leader` is the space bar

**The leader key can be changed in the [settings.lua](https://github.com/abyo/nvim-windows/blob/main/lua/settings/init.lua) file
which can be found in the default folder.**

## ToC

- [Default](#default-back-to-top)
- [Kommentary](#kommentary-back-to-top)
- [Git](#git-back-to-top)
- [Startify](#startify-back-to-top)
- [Indent Guides](#indent-guides-back-to-top)
- [Fzf](#fzf-back-to-top)
- [FileTree](#filetree-back-to-top)
- [Terminal](#terminal-back-to-top)
- [Glow](#glow-back-to-top)
- [Motion](#motion-back-to-top)

## Default ([back to top](#toc))

|      Mode     |        Mapping       |                   Description                  |
|:-------------:|:--------------------:|:----------------------------------------------:|
|     Normal    |     Leader-Enter     |            Reload current lua file²            |
| Normal/Insert |          C-s         |               Saving current file              |
|     Normal    |          C-q         |         Saving and leaving current file        |
|     Normal    |       C-h/j/k/l      | Moving between windows (left/bottom/top/right) |
|     Normal    | C-Up/Down/Right/Left |    Resizing windows (top/bottom/right/left)    |
|     Normal    |     Leader-bp/bn     |             Moving between buffers             |
|    Terminal   |       Leader-jj      |              Escape terminal mode              |
|     Visual    |          C-c         |                      Copy                      |
| Normal/Insert |          C-v         |                      Paste                     |
|     Visual    |          J/K         |          Move a selected line up/down          |
|     Visual    |          </>         |                    Indenting                   |
|     Normal    |      Leader-bac      |      Close all buffers except current one      |
|     Normal    |       Leader-bc      |              Close current buffer              |
|     Visual    |           d          |          Delete a line in visual mode          |
|     Insert    |       jk/kj/jj       |           Fast escape in insert mode           |

²: Probably needs the plenary plugin to work

## Kommentary ([back to top](#toc))

```bash
use 'b3nj5m1n/kommentary'
```

|  Mode  |  Mapping |        Description       |
|:------:|:--------:|:------------------------:|
| Normal | Leader-c |   Comment current line   |
| Visual | Leader-c | Comment visual selection |

## Git ([back to top](#toc))

```bash
use 'lewis6991/gitsigns.nvim'
use 'kdheepak/lazygit.nvim'
use 'sindrets/diffview.nvim'
```

|  Mode  |   Mapping  |   Description  |
|:------:|:----------:|:--------------:|
| Normal |  Leader-gs | ~Opens Lazygit |

## Startify ([back to top](#toc))

```bash
use 'mhinz/vim-startify'
```

|  Mode  |  Mapping  |   Description  |
|:------:|:---------:|:--------------:|
| Normal | Leader-ss |  Save Session  |
| Normal | Leader-sl |  Load Session  |
| Normal | Leader-sd | Delete Session |

## Indent Guides ([back to top](#toc))

```bash
use 'glepnir/indent-guides.nvim'
```

|  Mode  |  Mapping  |      Description      |
|:------:|:---------:|:---------------------:|
| Normal | Leader-it |  Toggle Indent Guides |
| Normal | Leader-ie |  Enable Indent Guides |
| Normal | Leader-id | Disable Indent Guides |


## Telescope ([back to top](#toc))

```bash
use 'pwntester/octo.nvim'
use 'nvim-telescope/telescope.nvim'
use 'nvim-telescope/telescope-project.nvim'
use 'nvim-telescope/telescope-fzy-native.nvim'
```

|  Mode  |  Mapping  |             Description             |
|:------:|:---------:|:-----------------------------------:|
| Normal |  Leader-p |       Search a file in project      |
| Normal | Leader-bu |     Switch onto specific buffer     |
| Normal |  Leader-f | Search for specific line in project |

## FileTree ([back to top](#toc))

```bash
use 'kyazdani42/nvim-tree.lua'
```

|  Mode  | Mapping |   Description    |
|:------:|:-------:|:----------------:|
| Normal |   C-b   |  Show file Tree  |


## Terminal ([back to top](#toc))

```bash
use 'akinsho/nvim-toggleterm.lua'
```

|   Mode   |  Mapping |      Description     |
|:--------:|:--------:|:--------------------:|
|  Normal  | Leader-tt | Toggle/hide terminal |
| Terminal | Leader-tt | Toggle/hide terminal |

## Glow ([back to top](#toc))

```bash
use 'npxbr/glow.nvim'
```

|   Mode   |  Mapping  |              Description              |
|:--------:|:---------:|:-------------------------------------:|
|  Normal  | Leader-mp | Show markdown preview of current file |

## Motion ([back to top](#toc))

```bash
use 'mg979/vim-visual-multi'
use 'haya14busa/vim-asterisk'
use 'kevinhwang91/nvim-hlslens'
```

|  Mode  | Mapping |               Description              |
|:------:|:-------:|:--------------------------------------:|
| Normal |   /**   |   Search specific word (** = word(s))  |
| Normal |   n/N   |  Jump to next instance (last pattern)  |
| Normal |    *    |       Search word next to cursor       |
| Normal |   C-n   |          Select word to modify         |
|   V-M  |    n    | Add multiple cursor (c to modify word) |