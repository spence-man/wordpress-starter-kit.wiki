**Changing Codesniffer defaults**
```
phpcs --config-set show_progress 1
phpcs --config-set colors 1
phpcs --config-set show_warnings 0
phpcs --config-set tab_width 4
phpcs --config-show
// ignore vendor directory & run all current dir files
phpcs --ignore=vendor .
```