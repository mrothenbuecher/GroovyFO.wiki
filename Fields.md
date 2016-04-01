### Field access

| action | abas                           | groovyFo                                                  |
| ------ | ------------------------------ | --------------------------------------------------------- |
| read   | `'M|foo'`                      | `println m.foo` or <br> `println m("foo")`                |
| write  | `.fo 'M|foo' = "hello world" ` | `m.foo = "hello world"` or <br> `fo("M|foo", "hello world")`|

**Note** 

GroovyFO uses `.formula` as default to assign values to fields. 

If you want your values interpreted you need to use `formel("M|foo","'evtvar'")` or `m.foo = "'evtvar'"`

This may change in future releases.