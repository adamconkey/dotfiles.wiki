# MacOS Setup

## Bash 
### Tab Completion
Need to install [bash-completion](https://formulae.brew.sh/formula/bash-completion) to get tab completes:
1. `brew install bash-completion`
2. Add to `.bash_profile`: `[[ -r "$(brew --prefix)/etc/profile.d/bash_completion.sh" ]] && . "$(brew --prefix)/etc/profile.d/bash_completion.sh"`

## SSH
### Copy SSH Keys to Remote
Can enable password-less logins to a remote server by copying ssh key to the remote:
```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub adam@REMOTE_IP
```