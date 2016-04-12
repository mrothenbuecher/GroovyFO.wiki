### Field access

| action | abas                                                       | groovyFo                                                    |
| ------ | ---------------------------------------------------------- | ----------------------------------------------------------- |
|  read  | `'M|foo'`                                                  | `m.foo`                  |
|  write | `.fo 'M|foo' = "hello world" `                             | `m.foo = 'hello world'` or <br> `fo('M|foo', 'hello world')`|
| write<br> with interpretation  | `.fo 'M|foo' = "hello world "+'evtvar' ` |  `formula('M|foo', \"hello world"+'evtvar'\)`|
| get Result <br> as Java datatyp  |  |  `/* will return the Result computed by abas as Integer*/` <br>`def xi = expr(\ 1+1 \) `|

**Note** 

GroovyFO uses `.formula` as default to assign values to fields. 

This may change in future releases.