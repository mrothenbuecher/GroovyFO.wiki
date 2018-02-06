Grundlegend wird zwischen folgenden Datentypen unterschieden:

|Java Typ|abas Typ Bezeichnung|
| ------- | ------------------ |
| [int](#int)     |(I[0-9]) <br>(IP.*) <br> (IN.*)<br>(K.*)<br>(AN.*)|
| [double](#double)  |(R.*)<br>(M.*)|
| [boolean](#boolean)|(B)<br>(BOOL)|
| [AbasPointer](#AbasPointer) |(P.*)<br>(ID.*)<br>(VP.*)<br>(VID.*)<br>(C.*")|
| [AbasDate](#AbasDate) |(GD.*)<br>(GW.*)<br>(Z)<br>(J2)<br>(GJ)<br>(GP.*)<br>(DATUM)<br>(WOCHE)<br>(TERMIN)<br>(ZEIT)|
| [String](#String)  | alle Datentypen die nicht auf diese Muster matchen|


### <a name="int"></a> Integer
| abas Operation          | GroovyFO Operation                       |
| ----------------------- | ---------------------------------------- |
| `.fo u\|xi = u\|xi +1`    | `u.xi = u.xi+1`<br>`u.xi +=1`<br>`u.xi++`|

### <a name="double"></a> Double
| abas Operation          | GroovyFO Operation                       |
| ----------------------- | ---------------------------------------- |
| `.fo u\|xr = u\|xr +1`    | `u.xr = u.xr+1`<br>`u.xr +=1`            |

### <a name="boolean"></a> Boolean
| abas Operation          | GroovyFO Operation                       |
| ----------------------- | ---------------------------------------- |
| `G\|true & G\|true`       | `true && true`                           |
| `G\|true ; G\|true`       | `true \|\| true`                           |

### <a name="AbasPointer"></a> AbasPointer
de.finetech.groovy.utils.datatypes.AbasPointer

| abas Operation                                    | GroovyFO Operation                          |
| ------------------------------------------------- | ------------------------------------------- |
| `.fo u\|xid = 'm\|vorgang^id'`                      | `u.xid = m.vorgang^"id"`<br>`u.xid = m.vorgang^id`                |
| `.fo u\|xlandname = 'm\|vorgang^staat^namebspr'`    | `u.xlandname = m.vorgang^"staat"^"namebspr"` <br> `u.xlandname = m.vorgang^staat^namebspr` |

### <a name="AbasDate"></a> AbasDate
de.finetech.groovy.utils.datatypes.AbasDate

| abas Operation                                    | GroovyFO Operation                           |
| ------------------------------------------------- | -------------------------------------------- |
| `.fo u\|xtext = m\|von // 7`                        | `u.xtext = M.von % 7`                        |
| `.fo u\|xtext = m\|von // 1`                        | `u.xtext = M.von % 1`                        |
| `.fo m\|von = "."`                                 | `m.von = "."`                                |
| `.fo m\|von = m\|von +1 `                           | `m.von = m.von+1`<br>`m.von +=1`<br>`m.von++`|

### <a name="String"></a> String
| abas Operation                              | GroovyFO Operation                                             |
| --------------------------------------------| -------------------------------------------------------------- |
| `.fo u\|xtext = "Hello World"`               | `u.xtext = "Hello World"`<br>`u.xtext = 'Hello World'`         |
| `.fo u\|xtext = "Hello World "+'u\|xi'`       | `u.xtext = "Hello World"+u.xi`<br>`u.xtext = 'Hello World'+u.xi`         |