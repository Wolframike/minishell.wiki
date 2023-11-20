```
bash-3.2$ ls -l | grep "txt" > filtered_files.txt | wc -l
       0
bash-3.2$ cat filtered_files.txt
-rw-r--r--   1 misargsy  2020         0 Nov 20 22:25 filtered_files.txt
bash-3.2$ wc -l
^C
bash-3.2$ | wc -l
bash: syntax error near unexpected token `|'
bash-3.2$ ls -l | grep "txt" | wc -l
       1
```

* Redirects are prioritized above pipes
* when stdout is redirected to a file, proceeding pipe will not receive any input