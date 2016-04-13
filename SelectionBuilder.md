| Type | Bezeichnung | Parameter | Eigenschaften |
| ---- | ----------- | --------- | ------------- |
|Konstruktor| |( )|dialoglose Selektion|
|Konstruktor| |(String lang)| dialoglose Selektion, Sprache "de" ansonsten wird englisch angenommen|
|Konstruktor| |(boolean hidden)| true für dialoglose Selektion, false für Dialog|
|Konstruktor| |(boolean hidden, int selection)| true für dialoglose Selektion, false für Dialog<br> Nummer der Selektion|
|Konstruktor| |(boolean hidden, String selection)| true für dialoglose Selektion, false für Dialog<br> Nummer oder Suchwort der Selektion|
|Methode| setLanguage|(String lang)| setzen der Sprache,<br> "de" ansonsten wird englisch angenommen|
|Methode| normal|(String var, Object ofrom, Object oto)| entspricht abas Operator Normal|
|Methode| normalEx|(String var, Object ofrom, Object oto)| entspricht abas Operator Normal exklusiv|
|Methode| normalExG|(String var, Object ofrom, Object oto)| entspricht abas Operator Normal exklusiv G|
|Methode| startWith|(String var, Object ovalue)| Variable beginnt mit|
|Methode| startWithG|(String var, Object ovalue)| Variable beginnt mit, Groß/Kleinschreibung wird ignoriert|
|Methode| empty|(String var)| Variable ist leer|
|Methode| filled|(String var)| Variable ist gefüllt|
|Methode| similar|(String var, Object ovalue)| Variable ist gleich|
|Methode| unsimilar|(String var, Object ovalue)| Variable ist ungleich|
|Methode| similarG|(String var, Object ovalue)| Variable ist gleich, Groß/Kleinschreibung wird ignoriert|
|Methode| unsimilarG|(String var, Object ovalue)| Variable ist ungleich, Groß/Kleinschreibung wird ignoriert|