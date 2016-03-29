
### .dazu / .add
| language | syntax                                          | return value |
| -------- | ----------------------------------------------- | ------------ |
| FO       | ``````.dazu CMD`````` <br> ``````.add CMD`````` | |
| JFOP     | ``````EKS.dazu(CMD);``````                      | |
| GroovyFO | ``````dazu(CMD)`````` <br>``````add(CMD)``````  | |

***
### .mache / .make
| language | syntax                                                                  | return value |
| -------- | ----------------------------------------------------------------------- | ------------ |
| FO       | ``````.mache CMD`````` <br> ``````.make CMD``````                       | |
| JFOP     | ``````EKS.mache(CMD);``````                                             | |
| GroovyFO | ``````mache(CMD)`````` <br>``````make(CMD)``````                        | |

| language | syntax                                                                  | return value |
| -------- | ----------------------------------------------------------------------- | ------------ |
| FO       | ``````.mache maske zeile +O`````` <br> ``````.make screen line +O`````` | |
| JFOP     | ``````EKS.mache("maske zeile +O");``````                                | |
| GroovyFO | ``````plusZeile()`````` <br>``````addRow()``````                        | |

| language | syntax                                                                  | return value |
| -------- | ----------------------------------------------------------------------- | ------------ |
| FO       | ``````.mache maske zeile --`````` <br> ``````.make screen line --`````` | |
| JFOP     | ``````EKS.mache("maske zeile --");``````                                | |
| GroovyFO | ``````entfAlleZeilen()`````` <br>``````removeAllRows()``````            | |

| language | syntax                                                                  | return value |
| -------- | ----------------------------------------------------------------------- | ------------ |
| FO       | ``````.mache maske zeile -O`````` <br> ``````.make screen line -O`````` | |
| JFOP     | ``````EKS.mache("maske zeile -O");``````                                | |
| GroovyFO | ``````entfZeile()`````` <br>``````removeRow()``````                     | |

***