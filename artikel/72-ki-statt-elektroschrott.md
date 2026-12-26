---
folge: 72
titel: "KI statt Elektroschrott: Wie alte Geräte ein zweites Leben bekommen"
bildtitel: "Zweites Leben"
kicker: "Fachartikel zur Folge"
podigee: "https://think-ai.podigee.io/72-ki-statt-elektroschrott"
---

# KI statt Elektroschrott: Wie alte Geräte ein zweites Leben bekommen

*Ein Fernseher ohne Werbung, ein Router nach Jahren wieder zugänglich, ein alter E-Book-Reader als Familienkalender. Coding-Agenten machen aus vermeintlichem Schrott wieder nützliche Geräte. Sie machen aber auch Angriffe leichter.*

Von Mark Zimmermann

Unter dem Weihnachtsbaum liegt Technik. Man packt den neuen Fernseher aus oder holt den alten aus dem Keller, schaltet ihn ein, und dann begrüßt einen Werbung und eine Benutzerführung, die einen in Warteschleifen zwingt. Im Elektronikmarkt stehen 40 Fernseher desselben Herstellers nebeneinander. Technisch steckt in vielen dasselbe, verkauft werden unterschiedliche Funktionen. Manche Autohersteller bieten sogar die Sitzheizung im Abo an.

In Folge 72 sprechen Jens und ich darüber, was passiert, wenn man solche Grenzen mit KI umgeht. Vorab das Wichtigste: Wir sind keine Anwälte, und nichts davon ist eine Rechtsberatung oder eine Empfehlung. Wir erzählen, was möglich ist und was wir selbst ausprobiert haben.

> **kurz & knapp**
>
> - Coding-Agenten wie Claude Code oder Codex verstehen inzwischen, was fremde Software tut, und können Schnittstellen alter Geräte nachbauen.
> - Ein Foto vom Router reicht oft, damit die KI Einstellungen findet und das WLAN neu ordnet. Passwörter gehören dabei nie in den Chat.
> - Alte E-Book-Reader werden zu Familienkalendern, Datenbrillen lassen sich an eigene Bedürfnisse anpassen, Geräte ohne Updates laufen wieder.
> - Dieselben Werkzeuge helfen Angreifern: manipulierte Tastaturen, Daten in QR-Code-Videos, Türschlösser im Hotel-WLAN.
> - Mit WLAN-Signalen lässt sich erkennen, ob und wie sich Menschen in einem Raum bewegen. Dafür gibt es seit 2025 einen eigenen IEEE-Standard.

## Reverse Engineering für alle

Reverse Engineering ist das Wort des Jahres für alle, die mit KI programmieren. Jens erzählt, wie Coding-Agenten Computerspiele und große Programme nachgebaut haben. Sie lesen nicht einfach den Code ab, sie verstehen, was er tut, und bauen es neu. Kurz danach kamen die ersten Leute auf die Idee, das auch mit ihrer Klimaanlage zu versuchen, weil sich die Software des Herstellers nicht in ihr Smart Home einbinden ließ.

Sein Lieblingsbeispiel ist ein Sohn, den die Werbung auf dem Fernseher seiner Eltern genervt hat. Er hat Claude gesagt, welches Modell es ist und dass er keine Werbung mehr sehen will. Claude hat den Fernseher im Heimnetz gefunden und so lange daran gearbeitet, bis nach grob 90 Minuten ein aufgeräumtes Startmenü übrig war. Später entstand daraus ein offenes Projekt, mit dem sich Smart-TVs einiger Hersteller ohne Werbung, mit modernerer Oberfläche und spürbar schneller betreiben lassen. Auch ältere Fernseher, die längst keine Updates mehr bekommen, laufen damit wieder flüssig. Es gibt aber genauso Berichte von Fernsehern, die danach dauerhaft schwarz blieben.

## Ein Foto vom Router

Bei mir war es der Router. Als wir umgezogen sind, haben wir viel Mühe in die WLAN-Ausleuchtung gesteckt, mit mehreren Satelliten. Als einer davon nicht mehr ging, wollte ich mich anmelden, und das Kennwort aus meinem Schlüsselbund war falsch. Die Lösung des Herstellers: Werkseinstellungen. In einem Haushalt mit Smart Home, in dem jedes zweite Gerät einen WLAN-Zugang hat, ist das keine Lösung. Ein Werkzeug aus dem Netz, das nach Schwachstellen sucht, hat mir schließlich wieder Zugriff verschafft. Die KI hat mir also geholfen, meinen eigenen Router zu knacken. Dass so etwas geht, sagt allerdings auch viel über die Sicherheit dieser Geräte.

Oft braucht es gar keinen Angriff. Was im Netz als „versteckte Schalter“ kursiert, sind häufig nur ausgeblendete Optionen in der Weboberfläche. Der Mensch sieht sie nicht, die KI im Quelltext schon. Jens hat dafür ein schönes Beispiel recherchiert: Jemand fotografiert seinen Router, schreibt dazu, dass sein Internet lahm ist, und Claude macht den Rest. Auf dem Aufkleber stehen meist IP-Adresse und Zugangsdaten. Die KI meldet sich an, wählt bessere Frequenzen, wirft Geräte aus dem Netz und baut die WLAN-Architektur um.

Eine Regel dazu ist mir wichtig: Kennwörter gehören nie in den Chat. Wer einen Chat teilt, verschickt oft nur einen Link, und die Kenntnis dieses Links ist der einzige Schutz. Zugangsdaten gehören in Umgebungsvariablen. Wem das nichts sagt, der lässt es besser ganz.

## Eine Brille für ein schielendes Auge

Ich habe eine Datenbrille ohne Kamera, mit geschliffenen Gläsern in meiner Sehstärke. Die Anzeige erscheint auf beiden Gläsern. Weil ich schiele, springt das Bild ständig hin und her, gerade bei der Teleprompter-Funktion, bei der die Brille zuhört und der Text mitläuft. Claude hat ein offenes Projekt zum Vorgängermodell gefunden und so lange probiert, bis die Helligkeit auf einer Seite auf null stand. Die Brille glaubt weiterhin, beide Seiten anzuzeigen, und ich kann wieder lesen. Ohne diese Lösung wäre ein teures Gerät für mich Elektroschrott gewesen.

Jens kennt Berichte, in denen die sichtbare Fläche solcher Displays größer wird, als der Hersteller vorsieht, oder in denen Brillen plötzlich mit dem eigenen Rechner sprechen. Das heißt nicht, dass ein Hersteller etwas vorenthalten will. Vielleicht ist die Fläche für spätere Updates gedacht, vielleicht lenkt mehr Anzeige schlicht zu sehr ab.

## Der E-Book-Reader vom Dachboden

Ein alter E-Book-Reader ist im Kern ein E-Ink-Display mit Chip und WLAN, das kaum Strom braucht, weil es nur beim Seitenwechsel Energie verbraucht. Jens sieht in seinen Feeds immer öfter Leute, die so ein Gerät an einem Abend mit Claude zum Familienkalender umbauen. Der hängt an der Wand, holt einmal pro Stunde die Termine aus dem eigenen Kalender und zeigt den Kindern das Wetter, damit sie an die Regenjacke denken.

Ich habe zwei Erfahrungen beigesteuert. Für einen Urlaub mit etwas Digital Detox hatte ich einen chinesischen E-Book-Reader mit Android dabei und habe Claude Code darauf installiert. Ob das noch Detox ist, darüber kann man streiten. Einige Apps ließen sich nicht installieren, weil die Prüfung des Betriebssystems scheiterte. Claude fand baugleiche Modelle desselben Herstellers, baute daraus eine passende Firmware, und seitdem nutze ich das Gerät so, wie es mir ursprünglich versprochen wurde. Auf meinem reMarkable mit Farbdisplay habe ich dagegen nichts verändert, sondern den Entwicklermodus genutzt, den der Hersteller samt Dokumentation anbietet. Dort laufen jetzt eigene kleine Viewer für Dashboards und Wissenshäppchen aus meinem Second Brain, neben der Software des Herstellers. Der weist selbst darauf hin, dass ein Update das wieder entfernen kann.

## Smart Home zum Selberbauen

Jens geht noch weiter. Viele Geräte schicken ihre Daten ohnehin durchs Heimnetz. Sind die Schnittstellen bekannt und die Daten nicht verschlüsselt, kann man sie mitlesen und daraus eine eigene Oberfläche oder Steuerung bauen, über Hersteller und Ökosysteme hinweg. Ein Hersteller könnte so etwas kaum anbieten, weil er sofort bei Lizenzen und Gewährleistung landet. Wer sich selbst an seiner Wärmepumpe zu schaffen macht, sitzt im Zweifel eben im Kalten.

Dazu kommen alte Handys mit alternativen Betriebssystemen, eine Küchenmaschine, deren Kochprogramm sich aus dem Smart Home starten lässt, und Produkte, deren Server abgeschaltet wurden, weil der Hersteller aufgegeben hat. Jens erzählt von jemandem, der mit KI ein Zip-Laufwerk mit 100 Megabyte wieder an einen Mac gebracht hat. Die KI schreibt Treiber und sagt, welche Bauteile man kaufen muss, Löten ist oft gar nicht nötig. Mit einem 3D-Drucker oder einem Fab Lab um die Ecke entstehen Halterungen, Gehäuse oder kleine Roboter. Wenn Strom fließt, ist trotzdem Vorsicht angesagt, und bei Akkus heißt es Finger weg.

## Computer-Use für alles mit Tastatur

Ich habe zwei linke Hände, aber ein Projekt habe ich mir gebaut: einen Tastatur-Maus-Simulator mit einem ESP32. Das ist ein kleiner Chip, den man für wenige Euro bekommt. Die eine Seite hält ihn für Tastatur und Maus, die andere Seite sieht einen MCP-Server, also etwas, mit dem eine KI arbeiten kann. Dazu kommt ein Bild vom Zielgerät, per AirPlay oder über einen HDMI-Adapter. Damit lässt sich Computer-Use auf alles anwenden, was Tastatur, Maus und einen Videoausgang hat, vom Handy über das BIOS eines PCs bis zum C64, sofern es passende Adapter gibt.

## Die Kehrseite

Wer fremde Hardware einsteckt, sollte wissen, woher sie kommt. Ich habe von einem Projekt gelesen, bei dem jemand den Mikrocontroller einer Tastatur so umprogrammiert hat, dass sie zum Keylogger wurde, äußerlich unverändert. Firmen, die USB-Sticks sperren, aber Tastaturen vertrauen, haben damit ein Problem. Ein anderes Projekt verwandelt Dateien in ein Video aus vielen QR-Codes, die ein iPhone gleichzeitig erkennt. Auch das ist eine Datenübertragung.

Jens ist über einen Beitrag gestolpert, in dem jemand im Hotelzimmer mit Claude Code über das Hotel-WLAN das elektronische Schloss seiner Tür geöffnet hat und nebenbei die Lampe des Rauchmelders blinken ließ. Wer Gäste ins eigene WLAN lässt, sollte also kein Passwort wie 12345678 verwenden, und kritische Systeme wie ein Türschloss gehören nicht ins selbe Netz. Unser Schloss hängt nicht im WLAN, das war für mich ein Kaufkriterium. Und selbst ohne Zugang verraten Funksignale etwas: Mit WLAN lässt sich erkennen, ob jemand zu Hause ist und wie er sich bewegt.

> ### WLAN als Bewegungsmelder
>
> Funkwellen werden von Wänden, Möbeln und Menschen reflektiert und gestreut. Aus diesen Veränderungen lässt sich zurückrechnen, ob und wo sich jemand bewegt, ganz ohne Kamera. Die IEEE hat dafür am 26. September 2025 die Erweiterung 802.11bf veröffentlicht, die „Enhancements for Wireless LAN Sensing“. Sie legt fest, wie WLAN-Geräte ihre Sensing-Fähigkeiten melden, Messungen anfordern und Ergebnisse austauschen, in den Bändern zwischen 1 und 7,125 Gigahertz und oberhalb von 45 Gigahertz. Als Anwendungen nennt eine Veröffentlichung des US-Instituts NIST die Erkennung von Anwesenheit, die Überwachung von Gebäuden und die Fernüberwachung des Wohlbefindens. Ein Router nach dem neuesten WLAN-Standard bringt die Funktion nicht automatisch mit.

## Basteln zwischen den Jahren

Für die Tage nach Weihnachten hat Jens einen einfachen Vorschlag: ein Chip, eine LED-Leiste und die Frage an Claude, wie man daraus eine Wetteranzeige für sich oder für die Oma baut. Die KI kann auch sagen, was man bestellen muss. So kommt KI aus dem virtuellen Raum in den Alltag.

Mir hat ein KI-Shoppingdienst kürzlich bei etwas ganz Profanem geholfen. Die Müslischale, die meine Frau am liebsten mag, war angeschlagen, und eine Tasse gab es nur noch in einer größeren Ausführung. Ich hatte jeweils nur ein Foto. Der Dienst hat beides gefunden, eine Auktion in London und einen Händler in Frankreich, die Preise verglichen und mir gesagt, was rechtzeitig vor Weihnachten ankommt. Bestellt habe ich auch gleich darüber.

## Fazit

Coding-Agenten verschieben die Grenze zwischen Reparatur und Experiment. Vieles, was früher Spezialwissen brauchte, erledigt heute ein Foto und ein Satz. Das kann Geräte retten, die sonst im Elektroschrott gelandet wären, und es macht Dinge möglich, die der Hersteller nie vorgesehen hat.

Die gleichen Werkzeuge stehen aber jedem zur Verfügung. Wer das ausprobiert, sollte sein WLAN absichern, Passwörter nie im Chat teilen, Hardware nur aus vertrauenswürdigen Quellen einstecken und wissen, dass ein Gerät dabei auch kaputtgehen kann. Ein guter Anfang ist, die eigene KI zu fragen, wie sicher das eigene Heimnetz eigentlich ist.

---

Die ganze Folge: [KI statt Elektroschrott](https://think-ai.podigee.io/72-ki-statt-elektroschrott)
Alle Folgen mit Volltext-Transkript: [Think Different. Think AI. Archiv](https://thinkdifferentai.de/)
