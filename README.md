# Dotfiles

## Prerequisite

### Packages
Ensure these are installed on your system

- git
- [stow](https://www.gnu.org/software/stow/stow.html)
- [bun](https://bun.sh)


## Installation

Clone Repository
```shell
git clone git@github.com/dreamsofautonomy/dotfiles.git
cd dotfiles
```

Create symlinks
```shell
# replace {parent_directory} with the directory that contains the 'dotfiles' folder
stow -d {parent_directory} -t $HOME dotfiles
```