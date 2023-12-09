# my arch dotfiles

|Shell (Shell framework)|WM / DE|Editor|Terminal|Multiplexer|Monitor|File Manager|
|----|----|----|----|----|----|----|
|bash|KDE|vim / vscode|konsole / alacritty|tmux|htop|ranger|

## Install this dotfiles onto a new system (or migrate to this setup)

```bash
alias gitdot='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'

git clone --bare https://github.com/test482/dotfiles.git ~/.dotfiles

# checkout to specify branch
gitdot checkout $BRANCH_NAME
# or create new branch
gitdot switch --create $NEW_BRANCH

# backup configuration files that might already exist if needed
# mkdir -p ~/.config-backup && gitdot checkout 2>&1 | egrep "\s+\." | awk {'print $1'} | xargs -I{} mv {} ~/.config-backup/{}
# gitdot checkout

gitdot config --local status.showUntrackedFiles no

gitdot submodule update --init

# ignore some files change
# gitdot ls-files -v | rg "^S" for check skiped file list
gitdot update-index --skip-worktree $HOME/.ssh/authorized_keys
```