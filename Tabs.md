Built-in feature

## Open/Close

Command	| Alternative | Description
--------|-------------|-------------
:tabedit FILENAME|:tabe FILENAME|Open a file in a new tab
:tabclose|:tabc|Close current tab.
:tabonly|:tabo|Close all OTHER tabs (leave ONLY currently selected tab)
ctrl-w T||If current file is part of a split view, then open currently selected split as a new tab

## Browse
- gt : move to the next tab
- gT : move to the previous tab
- \<number\>gt : move to the \<number\> tab starting from the left

## Rearrange
- tabmove \<number\> : move current tab to position \<number\>
- tabmove : move current tab to the end

## .vimrc 
```
   #Better tab experience - from https://webdevetc.com/
     
   map <leader>tn :tabnew<cr>
   map <leader>t<leader> :tabnext
   map <leader>tm :tabmove
   map <leader>tc :tabclose<cr>
   map <leader>to :tabonly<cr>
```