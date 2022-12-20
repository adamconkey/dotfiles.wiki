# MacOS Setup

## Bash Tab Completion
Need to install [bash-completion](https://formulae.brew.sh/formula/bash-completion) to get tab completes:
1. `brew install bash-completion`
2. Add to `.bash_profile`: `[[ -r "$(brew --prefix)/etc/profile.d/bash_completion.sh" ]] && . "$(brew --prefix)/etc/profile.d/bash_completion.sh"`