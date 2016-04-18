### .absatz / .para

| language | syntax                                          | return value |
| -------- | ----------------------------------------------- | ------------ |
| FO       | `.absatz CMD` <br> `.para CMD` | |
| JFOP     | `EKS.absatz(CMD);`             | |
| GroovyFO | `absatz(CMD)` <br>`para(CMD)`  | |

***

### .aktion / .action

| language | syntax                                          | return value |
| -------- | ----------------------------------------------- | ------------ |
| FO       | `.aktion CMD` <br> `.action CMD` | |
| JFOP     | `EKS.aktion(CMD);`               | |
| GroovyFO | `aktion(CMD)` <br>`action(CMD)`  | |

***

### .art / .type

TYPE := GD TEXT R7.2 PS2:1.5 ...

VARNAME := name of the variable

| language | syntax                                                             | return value |
| -------- | ------------------------------------------------------------------ | ------------ |
| FO       | ``````.art TYPE VARNAME`````` <br> ``````.type TYPE VARNAME``````  | |
| JFOP     | ``````EKS.art(TYPE+" "+"VARNAME");``````                           | |
| GroovyFO | ``````art(TYPE, VARNAME)`````` <br>``````type(TYPE, VARNAME)`````` | String "U\|"+'VARNAME' |

| language | syntax                                                             | return value |
| -------- | ------------------------------------------------------------------ | ------------ |
| FO       | ``````.art TYPE VARNAME VARNAME1 VARNAME2 ...`````` <br> ``````.type TYPE VARNAME VARNAME1 VARNAME2 ...``````  | |
| JFOP     | ``````EKS.art(TYPE+" "+"VARNAME VARNAME1 VARNAME2 ...");``````                           | |
| GroovyFO | ``````art(TYPE, VARNAME, VARNAME1, VARNAME2, ...)`````` <br>``````type(TYPE, VARNAME, VARNAME1, VARNAME2, ...)`````` | String[] {"U\|"+'VARNAME', "U\|"+'VARNAME1', ...} |

***
### .atext
| language | syntax                                          | return value |
| -------- | ----------------------------------------------- | ------------ |
| FO       | `.atext CMD` | |
| JFOP     | `FO.atext(CMD);`               | |
| GroovyFO | `atext(CMD)`  | |
***

### .ausgabe / .output
| language | syntax                                          | return value |
| -------- | ----------------------------------------------- | ------------ |
| FO       | `.ausgabe CMD` <br> `.output CMD` | |
| JFOP     | `EKS.ausgabe(CMD);`             | |
| GroovyFO | `ausgabe(CMD)` <br>`output(CMD)`  | |
***

### .belegen / .occupy
| language | syntax                                          | return value |
| -------- | ----------------------------------------------- | ------------ |
| FO       | `.belegen CMD` <br> `.occupy CMD` | |
| JFOP     | `EKS.belegen(CMD);`             | |
| GroovyFO | `belegen(CMD)` <br>`occupy(CMD)`  | |
***

### .blocksatz / .justified
| language | syntax                                          | return value |
| -------- | ----------------------------------------------- | ------------ |
| FO       | `.blocksatz` <br> `.justified` | |
| JFOP     | `FO.blocksatz("");`             | |
| GroovyFO | `blocksatz()` <br>`justified()`  | |
***

### .box
| language | syntax                                          | return value |
| -------- | ----------------------------------------------- | ------------ |
| FO       | `.box CMD`| |
| JFOP     | `FO.box(CMD); <br> FO.box(title, text[]);`     | |
| GroovyFO | `box(CMD)` <br>`box(title, text[])`  | |
***

### .bringe/ .rewrite
| language | syntax                                          | return value |
| -------- | ----------------------------------------------- | ------------ |
| FO       | `.bringe CMD` <br> `.rewrite CMD` | |
| JFOP     | `FO.bringe(CMD);` <br> `FO.bringe("");`      | |
| GroovyFO | `bringe(CMD)` <br> `rewrite(CMD)` <br>`bringe()` <br>`rewrite()`  | |
***

### .browser
| language | syntax                                          | return value |
| -------- | ----------------------------------------------- | ------------ |
| FO       | `.browser CMD`| |
| JFOP     | `EKS.browser(CMD);`             | |
| GroovyFO | `browser(CMD)`| |

***

### .datei / .file
| language | syntax                                          | return value |
| -------- | ----------------------------------------------- | ------------ |
| FO       | `.datei CMD` <br> `.file CMD` | |
| JFOP     | `EKS.datei(CMD);`             | |
| GroovyFO | `datei(CMD)` <br>`file(CMD)`  | |

***

### .dazu / .add
| language | syntax                                          | return value |
| -------- | ----------------------------------------------- | ------------ |
| FO       | ``````.dazu CMD`````` <br> ``````.add CMD`````` | |
| JFOP     | ``````EKS.dazu(CMD);``````                      | |
| GroovyFO | ``````dazu(CMD)`````` <br>``````add(CMD)``````  | |

***

### .drucke/ .print
| language | syntax                                          | return value |
| -------- | ----------------------------------------------- | ------------ |
| FO       | `.drucke CMD` <br> `.print CMD` | |
| JFOP     | `EKS.drucke(CMD);`                      | |
| GroovyFO | `drucke(CMD)` <br>`print(CMD)`  | |
***

### .editiere/ .edit
| language | syntax                                          | return value |
| -------- | ----------------------------------------------- | ------------ |
| FO       | `.editiere CMD` <br> `.edit CMD` | |
| JFOP     | `EKS.editiere(CMD);`                      | |
| GroovyFO | `editiere(CMD)` <br>`edit(CMD)`  | |
***

### .eingabe / .input
| language | syntax                                                             | return value |
| -------- | ------------------------------------------------------------------ | ------------ |
| FO       | ``````.eingabe FONAME`````` <br> ``````.input FONAME``````  | |
| JFOP     | ``````EKS.eingabe(FONAME);``````                           | |
| GroovyFO | ``````ein(FONAME)`````` <br>``````eingabe(FONAME)`````` <br>``````in(FONAME)``````<br>``````input(FONAME)`````` | |
***

### .farbe / .colour

COLOR := Color as String or java.awt.Color (Color.BLACK,Color.RED,...) if Color is null or empty color of the field/row will be reseted

FIELD := name of the Field as String

ROW := integer

| language | syntax                                                                      | return value |
| -------- | --------------------------------------------------------------------------- | ------------ |
| FO       | ``````.farbe CMD`````` <br> ``````.colour CMD``````                         | |
| JFOP     | ``````EKS.farbe(CMD);``````                                                 | |
| GroovyFO | ``````farbe(CMD)`````` <br>``````color(CMD)``````<br>``````colour(CMD)``````| |

Setting the background color of a single field

| language | syntax                                                                      | return value |
| -------- | --------------------------------------------------------------------------- | ------------ |
| FO       | ``````.farbe -HINTERGRUND COLOR FIELD`````` <br> ``````.colour -BACKGROUND COLOR FIELD``````                         | |
| JFOP     | ``````EKS.farbe("-HINTERGRUND "+COLOR+" "+FIELD);``````                                                 | |
| GroovyFO | ``````hfarbe(COLOR, FIELD)`````` <br>``````bcolor(COLOR, FIELD)``````<br>``````bcolour(COLOR, FIELD)``````| |

Setting the background color of a single field in a row

| language | syntax                                                                      | return value |
| -------- | --------------------------------------------------------------------------- | ------------ |
| FO       | ``````.farbe -HINTERGRUND COLOR FIELD ROW`````` <br> ``````.colour -BACKGROUND COLOR FIELD ROW``````                         | |
| JFOP     | ``````EKS.farbe("-HINTERGRUND "+COLOR+" "+FIELD+" "+ROW);``````                                                 | |
| GroovyFO | ``````hfarbe(COLOR, FIELD, ROW)`````` <br>``````bcolor(COLOR, FIELD, ROW)``````<br>``````bcolour(COLOR, FIELD, ROW)``````| |

Setting the background color of a row

| language | syntax                                                                      | return value |
| -------- | --------------------------------------------------------------------------- | ------------ |
| FO       | ``````.farbe -HINTERGRUND COLOR ROW`````` <br> ``````.colour -BACKGROUND COLOR ROW``````                         | |
| JFOP     | ``````EKS.farbe("-HINTERGRUND "+COLOR+" "+ROW);``````                                                 | |
| GroovyFO | ``````hfarbe(COLOR, ROW)`````` <br>``````bcolor(COLOR, ROW)``````<br>``````bcolour(COLOR, ROW)``````| |

Setting the foreground color of a single field

| language | syntax                                                                      | return value |
| -------- | --------------------------------------------------------------------------- | ------------ |
| FO       | ``````.farbe -VORDERGRUND COLOR FIELD`````` <br> ``````.colour -FOREGROUND COLOR FIELD``````                         | |
| JFOP     | ``````EKS.farbe("-VORDERGRUND"+COLOR+" "+FIELD);``````                                                 | |
| GroovyFO | ``````vfarbe(COLOR, FIELD)`````` <br>``````fcolor(COLOR, FIELD)``````<br>``````fcolour(COLOR, FIELD)``````| |

Setting the foreground color of a single field in a row

| language | syntax                                                                      | return value |
| -------- | --------------------------------------------------------------------------- | ------------ |
| FO       | ``````.farbe -VORDERGRUND COLOR FIELD ROW`````` <br> ``````.colour -FOREGROUND COLOR FIELD ROW``````                         | |
| JFOP     | ``````EKS.farbe("-VORDERGRUND "+COLOR+" "+FIELD+" "+ROW);``````                                                 | |
| GroovyFO | ``````vfarbe(COLOR, FIELD, ROW)`````` <br>``````fcolor(COLOR, FIELD, ROW)``````<br>``````fcolour(COLOR, FIELD, ROW)``````| |

Setting the foreground color of a row

| language | syntax                                                                      | return value |
| -------- | --------------------------------------------------------------------------- | ------------ |
| FO       | ``````.farbe -VORDERGRUND COLOR ROW`````` <br> ``````.colour -FORGROUND COLOR ROW``````                         | |
| JFOP     | ``````EKS.farbe("-VORDERGRUND "+COLOR+" "+ROW);``````                                                 | |
| GroovyFO | ``````vfarbe(COLOR, ROW)`````` <br>``````fcolor(COLOR, ROW)``````<br>``````fcolour(COLOR, ROW)``````| |

***

### .fehler / .error
***

### .fenster / .window
***

### .flattersatz / .unjustified
***

### .formel / .formula

VAR:= variable with buffer letter (e.g. M|artex) as String

VALUE := the value which should be assigned to the variable

This method only assigns the value to the variable

| language | syntax                                                                  | return value |
| -------- | ----------------------------------------------------------------------- | ------------ |
| FO       | ``````.formel VAR = "VALUE"`````` <br> ``````.formula VAR = "VALUE"``````   | |
| JFOP     | ``````EKS.formel(VAR + "= \"" + VALUE+"\"");``````                              | |
| GroovyFO | ``````fo(VAR , VALUE)``````                                             | the value which has been assigned|

With this method you can compute within abas

| language | syntax                                                                  | return value |
| -------- | ----------------------------------------------------------------------- | ------------ |
| FO       | ``````.formel VAR = VALUE`````` <br> ``````.formula VAR = VALUE``````   | |
| JFOP     | ``````EKS.formel(VAR + "=" + VALUE);``````                              | |
| GroovyFO | ``````formel(VAR , VALUE)`````` <br>     ``````formula(VAR , VALUE)``````| the value which has been assigned|

***

### .gedruckt/ .printed
***

### .hilfe / .help
***

### .hinweis / .note
***

### .hole/ .select
***

### .kommando / .commando
***

### .kopieren / .copy
***

### .lade / .load
***

### .laenge / .length
***

### .lesen / .read
***

### .links / .left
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

### .menue
***

### .merke / .reserve
***

### .oben / .up
***

### .println
***

### .rechts / .right
***

### .schutz / .protection
***

### .seite / .page
***

### .setze / .set
***

### .sortiere / .sort
***

### .tabellensatz / .tablerecord
***

### .trenner / .seperator
***

### .uebersetzen / .translate
***

### .unten / .down
***

### .zeige / .view
***

### .zeile / .line
***

### .zuweisen / .assign
***