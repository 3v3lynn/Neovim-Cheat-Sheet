
## OFFICIAL INTERACTIVE TUTORIAL 

To learn interactively:
```
nvim -u NONE -c ':Tutor'
```

## NEOVIM MODES
|Mode|Key to Enter|Purpose|
|---|---|---|
|Normal|`Esc`|Navigation, editing, running commands|
|Insert|`i`, `a`, `o`, etc.|Typing text|
|Visual|`v`, `V`, `Ctrl+v`|Selecting text|
|Command-line|`:`|Running commands like `:w`, `:q`|
|Replace|`R`|Replacing text|
## BASIC COMMANDS (Normal Mode)
|Action|Command|
|---|---|
|Insert before cursor|`i`|
|Insert after cursor|`a`|
|Insert below (new line)|`o`|
|Insert above|`O`|
|Exit insert mode|`Esc`|
|Save file|`:w`|
|Quit|`:q`|
|Save and quit|`:wq` or `ZZ`|
|Quit without saving|`:q!`|
## MOVEMENT / NAVIGATION
| Move to…                    | Command    |
| --------------------------- | ---------- |
| Left                        | `h`        |
| Down                        | `j`        |
| Up                          | `k`        |
| Right                       | `l`        |
| Start of line               | `0`        |
| First non-blank character   | `^`        |
| End of line                 | `$`        |
| Next word                   | `w`        |
| Previous word               | `b`        |
| End of current word         | `e`        |
| Top of file                 | `gg`       |
| Bottom of file              | `G`        |
| Go to line number (e.g. 42) | `:42`      |
| Page up                     | `Ctrl + b` |
| Page down                   | `Ctrl + f` |
## EDITING
|Action|Command|
|---|---|
|Delete character|`x`|
|Delete line|`dd`|
|Delete word|`dw`|
|Delete to end of line|`D`|
|Copy (yank) line|`yy`|
|Paste after cursor|`p`|
|Paste before cursor|`P`|
|Replace one character|`r<char>`|
|Replace mode|`R`|
|Change word|`cw`|
|Change whole line|`cc`|
## UNDO / REDO
|Action|Command|
|---|---|
|Undo|`u`|
|Redo|`Ctrl + r`|
## SEARCHING
| Action                   | Command |
| ------------------------ | ------- |
| Search down              | `/word` |
| Search up                | `?word` |
| Next match               | `n`     |
| Previous match           | `N`     |
| Search word under cursor | `*`     |
## VISUAL MODE (Selection)
|Action|Command|
|---|---|
|Start character selection|`v`|
|Start line selection|`V`|
|Start block (column) mode|`Ctrl + v`|
|Copy selection|`y`|
|Delete selection|`d`|
|Paste over selection|`p`|
## FILES, WINDOWS & BUFFERS
|Action|Command|
|---|---|
|Open new file|`:e filename`|
|Save as|`:w newname`|
|List open buffers|`:ls`|
|Switch to buffer N|`:bN`|
|Horizontal split|`:split` or `:sp`|
|Vertical split|`:vsplit` or `:vsp`|
|Move between windows|`Ctrl + w` + `h/j/k/l`|
## MISC SETTINGS & COMMANDS
|Action|Command|
|---|---|
|Show line numbers|`:set number`|
|Hide line numbers|`:set nonumber`|
|Show help|`:help`|
|Quit all|`:qa`|
|Command history|`q:`|
|Search history|`q/`|
## CODE FOLDING (If enabled)
| Action          | Command |
| --------------- | ------- |
| Fold            | `zc`    |
| Unfold          | `zo`    |
| Close all folds | `zM`    |
| Open all folds  | `zR`    |