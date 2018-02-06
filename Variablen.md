### Zugriff

| action | abas                                                       | groovyFo                                                    |
| ------ | ---------------------------------------------------------- | ----------------------------------------------------------- |
|  lesen | `'M\|foo'`                                                  | `m.foo`                  |
|  schreiben | `.fo 'M\|foo' = "hello world" `                             | `m.foo = 'hello world'` oder <br> `fo('M\|foo', 'hello world')`|
| schreiben<br> mit Interpretation <br> durch abas  | `.fo 'M\|foo' = "hello world "+'evtvar' ` |  `formula('M\|foo', \"hello world"+'evtvar'\)`|
| Werte durch abas<br> errechnen lassen |  |  `/* gibt den durch abas errechneten Wert zurück als Ganzzahl (Integer)*/` <br>`def xi = expr(\ 1+1 \) `|

**Achtung** 

GroovyFO nutzt `.formel` als Standard methode um Feldwerte zusetzen