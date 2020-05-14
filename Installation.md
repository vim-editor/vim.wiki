# Installation & Setup

## Preinstalled

- /usr/bin/vim
- /usr/local/bin/vim 

Check version
```
$ vim --version
```

## Building from sources (Recommended)

[how-to](https://www.vim.org/git.php)

- clone 
```
git clone https://github.com/vim/vim.git
```
- build
```
cd src
make distclean  # if you build Vim before
make
sudo make install
```
- update runtime files
```
% cd vimgithub/runtime
% cp -rf * $VIMRUNTIME
```

## Installing with brew

- 

## mvim

- download: https://github.com/macvim-dev/macvim/releases/latest
- install
- make default
```
sudo ln -s /Applications/MacVim.app/Contents/bin/mvim /usr/local/bin/mvim
```
- add to ~/.bash_profile or ~/.zshrc
```
# ----------------------
# MacVim alias
# ----------------------
# use mvim as a default text editor, assuming you already have mvim installed
alias vim="mvim -v" 
```

