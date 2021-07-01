### Literaturangaben im Text

#### `@xml:id`

Ersetze: Leerzeichen mit Unterstrich, Punkt für Komma, Bindestrich bleibt Bindestrich

```
Prv 31,27 => Prv_31.27
```  

#### `<seg>` mit `@source` und `@type`

im Text: "cf. Lc 10,30-40" wird zu:

```xml
<seg type="cf" source="Lc_10.38-40">...</seg>
```

Im Anhang (z.B. `<back>`) gibt es eine Liste der Zitate/Literaturangaben:

```xml
<cit xml:id="Lc_10.38-40">
  <bibl>
    Lc 10,38–40
  </bibl>
  <quote>
   ... text ...
  </quote>
</cit>
```

### Seiten- und Spaltenumbrüche

```xml
<pb ed="S" facs="http://digital.wlb-stuttgart.de/purl/bsz332502295/page/261"/>
<cb ed="S" n="130ra"/>
... 
<cb ed="S" n="130rb"/>
...
```

### Übersetzung

vgl. [TEI P5](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/SA.html#SACSAL)

```
<text>
  <group>
    <text type="source" xml:lang="lat">
      <body>
        <div>
          <seg xml:id="vw1-I.1">...</seg>
        </div>
    </text>
    <text type="translation" xml:lang="de">
      <body>
        <div>
          <seg corresp="vw1-I.1">...</seg>
        </div>
    </text>
  </group>
</text>
```

Kleinere Einheiten kann man mit `<seg xml:id="vw1-I.1.1">` bzw. <seg corresp="vw1-I.1.1"> usw auszeichnen. 


