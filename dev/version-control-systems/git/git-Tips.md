# Add current branch to PS1 variable
``` shell
PS1="$PS1 : "' $(git branch --show-current 2>/dev/null)'
```
