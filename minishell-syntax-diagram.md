# program
<img width="141" alt="image" src="https://github.com/Wolframike/minishell/assets/145457464/125507d3-fcfb-4e6b-a112-6fb56bac300f">

```
program ::= and_or
```

# and_or
<img width="198" alt="image" src="https://github.com/Wolframike/minishell/assets/145457464/3d5d8798-4969-4d9e-a596-8b2e542fafa6">

```
and_or ::= pipeline ( ( 'AND_IF' | 'OR_IF' ) pipeline )*
```

# pipeline
<img width="266" alt="image" src="https://github.com/Wolframike/minishell/assets/145457464/85838c0c-3b6f-4974-b9cb-4e8c2545e64b">

```
pipeline ::= simple_command ( '|' simple_command )*
```

# simple_command
<img width="496" alt="image" src="https://github.com/Wolframike/minishell/assets/145457464/32928d3e-9674-499d-9cf0-a58406353244">

```
simple_command ::= (io_redirect?) + ( 'WORD' cmd_suffix? )?
```

# cmd_suffix
<img width="225" alt="image" src="https://github.com/Wolframike/minishell/assets/145457464/db5ca627-10f2-4388-a259-7779ed5c473c">

```
cmd_suffix ::= ( io_file | 'WORD' )+
```

# io_file
<img width="248" alt="image" src="https://github.com/Wolframike/minishell/assets/145457464/0810087f-46a6-4bbc-ae03-03f4f6cfdf01">

```
io_file  ::= ( '<' | '>' | '>>' | '<<') 'WORD'
```





