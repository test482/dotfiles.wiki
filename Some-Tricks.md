* Start `tmux` on every ssh login

```bash
if which tmux >/dev/null 2>&1 && -n "$SSH_CONNECTION"; then
    #if not inside a tmux session, attach start a new session
    test -z "$TMUX" && tmux new-session -A -s tmux
fi
```

* Use Trash replace `rm`

```bash
alias rm='trash-put'
```