### Field access

| action | abas                                                       | groovyFo                                                    |
| ------ | ---------------------------------------------------------- | ----------------------------------------------------------- |
|  read  | `'M|foo'`                                                  | `println m.foo` or <br> `println m("foo")`                  |
|  write | `.fo 'M|foo' = "hello world" `                             | `m.foo = "hello world"` or <br> `fo("M|foo", "hello world")`|
| write<br> with interpretation  | `.fo 'M|foo' = "hello world "+'evtvar' ` | `m.foo = "hello world "+g.evtvar` or <br> `formula("M|foo", "\"hello world\"+'evtvar'")`|

**Note** 

GroovyFO uses `.formula` as default to assign values to fields. 

This may change in future releases.