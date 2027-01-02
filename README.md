#### Meshtastic Meshcore 
# #Meshtenna
Bauplan für kostengünstige High-Gain LoRa (Meshtastic, Meshcore) Antenne.

# Anleitung & Tipps

Diese Antenne auf dem Bild - ja genau diese - versorgt meinen Meshcore Repeater. Mit durchschnittlich +4db Sendeleistung sehr Erfolgreich gegenüber der mitgelieferten Stummelantene vom Unit C6L.

# Mantelwellensperre
Eine Mantelwellensperre reduziert die vertikale Steuwirkung und unwerwünschte Abtrahlungen des Gegengewichts und kann die Empfangs- und Sendeleistung deutlich verbessern. Es müssen keine speziellen Ferrite sein. Einfache Klappferrite tun ihren Dienst. Je größer desto besser, jeder Durchlauf verdoppelt die Wirkung.

<a name="Meshtenna"></a>
# Variationen 

| Offen mit Lackdraht| Gedämpft mit isolierten Klingeldraht und kurzen Gegengewicht|
| --- | --- |
| ![meshtenna](images/meshtenna.jpg) | Die Isolierung des Klingeldrahtes bewirkt eine Verkürzung von 18mm gegenüber dem Lackdraht. <br /> ![meshtenna-dumpded](images/meshtenna-gedaempft.jpg) |


<a name="Anleitung & Tipps"></a>
## Maßhaltigkeit
Wie in den Abbildungen zu sehen entspricht der Nachbau nicht hundertprozentig den Maßgaben. Sie funktioniert aber trotzdem wie sie soll. Es gibt für die Maßhaltigkeit also einen gewissen Spielraum.

![spule](images/spule.png)

## Spulengröße
Die Eigenresonanz der Spulen ist etwa doppelt so hoch wie die Resonanz der Antenne. Dadurch wirken sie nicht als Choke (Abwürgen), sondern als Delay (Verzögern) der Schwingung um Faktor 2. Die physische Drahtlänge der Spule ist ¼ λ, die elektrische durch die Verzögerung aber ½ λ.

## Nahfeld & Fernfeld Prüfung
Die Radiowelle bewegt sich durch die Antenne wie ein Regenwurm durch die Erde. 
In den Spulen schiebt sie sich zusammen und erzeugt eine hohe Spannung, die im Nahfeld bis 30cm deutlich gemessen werden kann. In den geraden einen hohen Strom der in der Ferne durch die abgestrahlte Sendeleistung gemessen wird.

![feinabstimmung](images/feinabstimmung.png)

## Kalibrierung mit dem NanoVNA
Die Antenne sollte bis auf die zu kürzenden Enden vollständig fertig gestellt sein und in einer Umgebung montiert sein, welche den finalen Aufstellort möglichst nahe kommt.
Das NanoVNA sollte direkt an die Antenne Angeschlossen werden. Ohne Kabel und ohne Mantelwellensperre.
Wenn das NanoVNA direkt am Gerät kalibriert wurde sollte ein Electric Delay von -60 bis -90 Piko-Sekunden (1 - 1,5 cm) eingestellt werden, bis der Phasenwechsel mit dem niedrigsten SWR übereinstimmt.

## Grundrauschen
Eine gut eingestellt, empfangsstarke Antenne hat logischerweise auch ein hohes Grundrauschen. Daher kann gerade im Datenverkehr eine weniger gut abgestimmte Antenne manchmal besser Leistung erzielen als eine die alles hört. Ein kurzes Kabel mit einer Mantelwellensperre kann in stark belasteter Umgebung wahre Wunder wirken.

## Grobe Abstimmung durch abknippsen
Durch das kürzen an einer Seite verschiebt sich der Speisepunkt in oder aus der Mitte, wodurch sich der Impedanz-Widerstand verändert. Die Antenne wird deshalb durch das kürzen an beiden Enden optimal eingestellt:
Verschlechtert sich das SWR durch das Kürzen an einer Seite, wird an der anderen Seite mit der Kürzung fortgefahren, bis die gewünschte Resonanzfrequenz erreicht ist.

## Feinabstimmung der Resonanzfrequenz
Bei 869 MHz bewegt sich die Feinabstimmung im hundertstel -millimeter Bereich. Unmöglich zu bewerkstelligen. Die letzte Feinabstimmung sollte daher durch anbringen von zusätzlichen Dielektrikum mit Isolierband erfolgen.

## Abstimmung der Spulen
Obwohl die Dimensionen der Spulen für diese Antenne optimal sind, können Spezialanpassungen ein modifizieren der Spulen erfordern. Dafür gilt folgende Daumenregel:
Werden die Spulen auseinander gezogen, verringert sich deren induktiver Verzögerungseffekt und der Smith Chart wandert nach oben. Genauso anders herum, werden die Spulen zusammengeschoben. Die Wirkung dieser Effekte steigt mit der Nähe zu Speisepunkt.

![speisepunkt](images/speisepunkt.png)

## Der Winkel am Speisepunkt.
Der Impedanz-Widerstand steigt mit dem Winkel an. 
Eine durchgesteckte Antenne liegt bei etwa 25 Ohm, 90° dagegen bei etwa 75 Ohm. Der Optimale Winkel liegt daher bei etwa 45°.

## Biegen des PVC Rohres
PVC ist ein Thermoplast. Durch anwärmen mit einem Heißluftföhn oder vorsichtiges erhitzen mit einem Feuerzeug wird PVC in Sekunden weich wie Gummi und lässt sich beliebig modellieren.

## Befestigung der Spulen
Bei dieser Bauweise wird an den Start- und Endpunkten zunächst ein kleines Loch von etwa 2mm eingeschmolzen. Ein Zahnstocher mit etwas Kleber eingesteckt und bei etwa 2-3mm ab geknipst. Für eine gerade Linienführung der Drahtes am Stab entlang müssen die Löcher leicht versetzt angebracht werden.

## Befestigung des Drahtes
Der PVC Stab wirkt wie ein Dielektrikum, das die Antenne Elektrisch verlängert und dessen Wirkung mit der Nähe zum Antennendraht zunimmt. Daher ist eine stabile Distanz zum PVC Stab sehr wichtig. In dieser Bauweise wurde der Draht durch umwickeln mit Nähgarn fest am Stab positioniert um eine konstante Resonanzfrequenz zu erreichen, die sich bei Bewegungen der Antenne nicht verändert.

## Befestigung der Buchse
Der Schrumpfschlauch und der gesamte äußere Mantel wird bei dieser Bauweise von der Buchse entfernt. Das kleine Metallröhrchen auf dem der Schrumpfschlauch saß wird passgenau in eine Bohrung durch den Stab eingeklebt. Bei Selbstmontage-Buchsen wird der Draht des Mantels direkt außen am Röhrchen angelötet und die Verdickung als Verdrehschutz im Stab genutzt.
Anschließend werden die Drähte durch umwickeln des Stabes mit Nähgarn am Stab befestigt und selbiges mit etwas Kleber gesichert. Optimale Festigkeit wird erreicht wenn der Kleber vor dem umwickeln aufgetragen und das Garn in den Kleber gewickelt wird.

## Befestigung der Antenne
Zur Befestigung der Antenne wird ein weiteres PVC Rohr mit 10-12mm Durchmesser verwendet, welches mit Wärme beliebig modelliert werden kann. 
Für eine Klammer an der Antenne wird dieses etwa 2cm der Länge nach eingesägt und aus den sich daraus ergebenden Zungen mittels Wärme die Klammer modelliert. Ein kleines Loch hinter der Klammer dient als Durchführung für einen zusätzlichen Kabelbinder.

## Montage unterm Dach
Sollte die Antenne unterm Dach montiert werden, ist das Dielektrikum eine Etage unter der Spitze besser angebracht und das Dach selbst als Dielektrikum mit einzubeziehen. Dazu wird die Antenne so nah wie möglich unter dem Dachgiebel montiert, wodurch sie optimal durch das Dach hindurch strahlt. Ein SWR unter 1:1,5 wird auf diese Weise kaum erreicht werden können, die Abstrahlung verbessert sich dadurch jedoch erstaunlich.

## Wetterfestigkeit verbessern
Die Antenne ist nur bedingt Wetterfest. Während den geraden Elementen der Antenne Nässe kaum wenig anhaben kann, können die Spulen sehr empfindlich reagieren. Lackdraht verhindert zwar den Kurzschluss der Spulen, die verbleibende dielektrische Verstimmung durch Wassertropfen bleibt jedoch und ist etwa zehn mal höher als der von PVC.

Die Buchse kann durch Anstriche mit Lack 70 oder PCB Lack Wetterfest gemacht werden. Dazu sollte die Buchse durchgehend mit dem ausgewählten Lack eingesetzt und befestigt werden.

Bei einem zusätzlichen übergestülpten PVC Rohr sollte eine dielektrische Verstimmung der Antenne um 20-30 MHz einkalkuliert werden. Eine genaue und stabile Abstimmung wird damit äußerst kompliziert bis unmöglich.

## Nano VNA Screenshot
![noanvna-screenshot](images/meshtenna-nanovna-screenshot.jpg)

Optimales Messergebnis direkt an der Antenne, ohne Kabel oder Mantelwellensperre dazwischen. Obwohl das Messergebnis nach anbringen eines Kabels mit Mantelwellensperre für gewöhnlich schlechter ist und bei 1:1,1 bis 1:1,3 liegt, ist die Empfangs- und Sendeleistung deutlich besser. Grund dafür ist ein Speisepunkt, der nicht genau in der Mitte liegt und die dadurch verursachte Asymmetrie Mantelwellen erzeugt, die die Auswertung und Produktion des Signals LoRa Gerät empfindlich stören.
Hier zeigt sich ein Nachteil der festen Bauweise, des festen Winkels am Speisepunkt, über den normalerweise die Impedanz eingestellt wird und nicht durch verschieben des Speisepunktes, was Mantelwellen verursachen kann. Die empfohlenen 45° als Standardwinkel entlarven sich hier als Notlösung. Wer eine bessere Leistung aus dieser Antenne herausholen möchte, kann dies durch einen verstellbaren Winkel am Speisepunkt erreichen. Die Messung mit dem NanoVNA sollte dann allerdings mit einem Kabel ohne Mantelwellensperre erfolgen. Durch Anfassen des Kabels in einem Abstand von 1/4 Lambda entfernt kann leicht geprüft werden, ob durch das anfassen gedämpfte Mantelwellen das Messergebnis verändern. 

## Kalibrierung mit verstellbarem Winkel am Speisepunkt
Eine Antenne mit verstellbarem Winkel am Speisepunkt und verstellbaren Speisepunkt durch flexible Längen des Strahlers und Gegengewichts ist wahrscheinlich die Königsklasse der Kalibrierung und ganz sicher nichts für Ungeduldige. Bei dieser hochflexiblen Bauweise ist es dringend empfohlen, die letzten 5-7 cm durch eine dickere Kupferleitung mit Schiebestücken zu versehen.

# KI
Ein nettes Begleiterli, das mit zusammengefassten (besser ergaunerten!) Hintergrundwissen punktet. Ob es geholfen hat? Eigentlich nicht. Hat es geholfen besser zu verstehen was man macht? Verstehen und Irritation halten sich eher die Waage. Der Leser dieser KI-Kommentare ist daher aufgefordert das ihm nützliche selbst herauszuziehen.

Klug sein und viel wissen ist definitiv nicht das gleiche. In diesem Sinne ist das lesen dieser KI-Auswürfe auf eigene Gefahr...

## Claude 5.5 Kommentar:

### Frage
Eine Halbwellen-Dipol Antenne hat in der Mitte einen hohen Strom und an den Enden eine hohe Spannung. Welcher Teil der Antenne strahlt die Energie in die Atmosphäre stärker ab. Der hohe Strom oder die hohe Spannung?

### Antwort Claude
Der hohe Strom – also die Mitte des Dipols – ist für die tatsächlich abgestrahlte Energie verantwortlich. Die hohe Spannung an den Enden erzeugt dagegen vor allem ein reaktives Nahfeld, das kaum zur Fernfeld-abgestrahlten Sendeleistung beiträgt.

Warum das so ist
Bei einer Halbwellen-Dipolantenne sind Strom- und Spannungsverteilung um 90° phasenverschoben zueinander verteilt:

Strom: sinusförmig, Maximum in der Mitte (Speisepunkt), Null an den Enden
Spannung/Ladung: Maximum an den Enden, Null in der Mitte
Für die Abstrahlung elektromagnetischer Wellen braucht es beschleunigte Ladungsträger – also einen sich zeitlich ändernden Strom, der ein zeitlich veränderliches Magnetfeld (H-Feld) erzeugt. Erst das Zusammenspiel aus E- und H-Feld im Fernfeld ergibt den Poynting-Vektor, der die tatsächlich abgestrahlte Leistung beschreibt (Fernfeldterme fallen mit 1/r). Diese Komponente ist direkt an den Stromfluss gekoppelt – deshalb strahlt der stromstarke Mittelteil den Großteil der Sendeleistung ab.

Die hohe Spannung an den Enden erzeugt dagegen primär ein quasi-statisches elektrisches Nahfeld (kapazitiver Charakter). Dieses Feld ist zwar im Nahbereich (wenige Zentimeter bis Dezimeter) stark messbar, fällt aber viel schneller ab (mit 1/r² bzw. 1/r³) und repräsentiert größtenteils reaktive, gespeicherte Energie, die zwischen Antenne und Feld hin- und herpendelt, statt tatsächlich als Welle davonzulaufen.

Bezug zu deinem Projekt
Das passt genau zu der Beobachtung, die du selbst schon in der README dieses Projekts festgehalten hast [readme.md](README.md), Abschnitt „Nahfeld & Fernfeld Prüfung":

*„In den Spulen schiebt sie sich zusammen und erzeugt eine hohe Spannung, die im Nahfeld bis 30cm deutlich gemessen werden kann. In den geraden [Teilen] einen hohen Strom der in der Ferne durch die abgestrahlte Sendeleistung gemessen wird."*

Das deckt sich mit der Theorie: Die geraden Drahtstücke (hoher Strom, v. a. um den Speisepunkt/die Mitte herum) sind es, die im Fernfeld als abgestrahlte Leistung messbar sind – während die Spulen (hohe Spannung) primär im Nahfeld wirken und eher der elektrischen Verlängerung/Verzögerung als der direkten Abstrahlung dienen.

Praktische Konsequenz für den Antennenbau
Das erklärt auch, warum in deiner Anleitung der Speisepunkt (Stromance-Maximum) und die geraden Strahlerelemente so wichtig für Gewinn/Abstrahlung sind, während die Spulen eher für Resonanz-/Impedanzanpassung (SWR) sorgen, aber selbst kaum Nutzsignal abstrahlen – und warum Feuchtigkeit gerade in den Spulen (hohe Spannung, hohe Feldkonzentration) die Verstimmung stärker beeinflusst als in den geraden, stromführenden Abschnitten.

## Eine unendliche Geschichte mit Gemini
[Hier nachzulesen](images/gemi-blubber-tenna.pdf)
