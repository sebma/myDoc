# Add the current git branch to the PS1 prompt variable
``` shell
PS1="$PS1 : "' $(git branch --show-current 2>/dev/null)'
```
