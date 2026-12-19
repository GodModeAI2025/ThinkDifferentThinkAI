---
folge: 71
titel: "Kino auf Token: Wie aus einzelnen KI-Clips ein ganzer Film wird"
bildtitel: "Szene für Szene"
kicker: "Fachartikel zur Folge"
podigee: "https://think-ai.podigee.io/71-kino-auf-token"
---

# Kino auf Token: Wie aus einzelnen KI-Clips ein ganzer Film wird

*Ein Geburtstagsfilm von mehreren Minuten, mit Sprecher, Musik und durchgehenden Figuren, für rund 60 Euro. Der Trick liegt nicht im besten Videomodell, sondern in der Vorbereitung.*

Von Mark Zimmermann

Jens hat mir neulich einen Film gezeigt, den er mit KI gebaut hatte. Mehrere Minuten lang, mit Figuren, die von Szene zu Szene gleich aussehen, mit einem Sprecher aus dem Off und Musik darunter. 24 Stunden später saßen wir im Studio und haben diese Folge aufgenommen. Ich kann nicht malen, mein Vater kann das bestätigen, er hat mir in der Schulzeit oft genug geholfen. Gerade deshalb wollte ich wissen, wie man so etwas macht, ohne dabei sinnlos Tokens zu verbrennen.

In Folge 71 erzählt Jens, wie sein Arbeitsablauf über mehrere Filme gewachsen ist. Er hat in den letzten Wochen viele Videos zu Geburtstagen produziert, und jeder Fehler hat ihn etwas gelehrt. Am Ende steht eine Anleitung, die eher nach Filmproduktion klingt als nach Prompten.

> **kurz & knapp**
>
> - Videomodelle wie Seedance oder Kling erzeugen inzwischen Clips von 15 Sekunden und mehr. Vor kurzer Zeit waren es noch sechs bis sieben.
> - Plattformen wie Krea bündeln viele Bild- und Videomodelle unter einer Oberfläche, mit Videoeditor und Knoten-Editor wie bei n8n.
> - Standbilder kosten einen Bruchteil eines Videos. Wer zuerst Szenen als Bild entwirft und das Endbild eines Clips als Startbild des nächsten nutzt, spart Geld und gewinnt Konsistenz.
> - Jens lässt Claude über die MCP-Schnittstelle von Krea arbeiten: Story, Figuren, Storyboard, Drehbuch, Sprecher und ein Motion-Storyboard für die Kamera.
> - Ein Film mit rund zehn Minuten hat ihn so etwa 60 Euro und zweieinhalb Stunden gekostet. Ein früherer Film ohne diese Vorbereitung kostete 200 Euro.

## Vom Daumenkino zum 15-Sekunden-Clip

Ein Video ist eine schnelle Folge von Bildern. Früher war das für mich ein Daumenkino, heute wünscht man sich das tanzende Strichmännchen von der KI. Die Auswahl an Modellen ist groß: Seedance, Kling, Minimax, auch Google hat eines. Daneben gibt es spezialisierte Modelle, die etwa eher Illustrationen als fotorealistische Szenen erzeugen. Manche Modelle verweigern Aufgaben, die andere ohne Rückfrage erledigen. Lädt man das Foto eines bekannten Schauspielers hoch, greifen die Schutzmechanismen.

Bei den Bildmodellen hat Nano Banana von Google viel verändert, weil Schrift im Bild erstmals zuverlässig lesbar wurde. Die neue Version soll Bilder nach den Demos in Ebenen zerlegen, sodass sich nur der Hintergrund, nur die Brille oder nur eine Person verschieben lässt, samt passendem Schattenwurf. Jens hat das selbst noch nicht ausprobiert. Für den guten Geschmack, sagt er, braucht man weiterhin einen Menschen, der der KI sagt, was gut aussieht.

Bei den Videos ist vor allem die Länge gewachsen. Am Anfang lieferten die Modelle sechs bis sieben Sekunden, die man mühsam zusammenschneiden musste. Heute sind 15 Sekunden und mehr üblich, und die Modelle halten Figuren, Hintergründe und Handlung über längere Strecken durch.

## Kästen, Linien und unsere Cover

Wer nicht jedes Modell einzeln buchen will, landet bei Plattformen wie Krea oder Higgsfield. Sie bieten mehrere Modelle verschiedener Anbieter an und dazu Werkzeuge mit grafischer Oberfläche. Krea hat ein Motion Studio, das wie ein einfacher Videoeditor aussieht, mit getrennten Tonspuren und eigenen Clips. Außerdem gibt es einen Knoten-Editor. Ich stelle mir das als Kästen vor: In einen Kasten lädt man ein Bild und schreibt einen Befehl hinein, aus dem Ausgang zieht man eine Linie zum Eingang des nächsten Kastens. So entsteht eine Kette, die Schritt für Schritt arbeitet, ähnlich wie ein Workflow in n8n.

Unsere Podcast-Cover entstehen genau so. Jens wirft unsere Stichwortsammlung zur Folge in einen Textknoten, ein Sprachmodell leitet daraus Bildideen ab und gibt sie an mehrere Bildmodelle weiter. Die bekommen Referenzbilder mit: Mark links, Jens rechts, unten der Schriftzug, oben der Titel. Fünf oder sechs Entwürfe kommen zurück, und wir suchen einen aus.

## Gesicht tauschen, Bewegung übertragen

Der leichteste Einstieg sind fertige Vorlagen. Jemand fährt Jetski oder tanzt, man lädt ein Foto hoch, und die KI tauscht die Person aus. Weil die Bewegung schon vorgegeben ist, muss das Modell wenig erfinden, und die Ergebnisse sind gut. Bei mir bleibt beim Gesichtstausch allerdings oft die Kopfform des Originals erhalten. Man erkennt dann, dass ich gemeint bin, sieht aber eher den Schauspieler aus der Vorlage. Jens' Tipp: zwei oder drei Referenzbilder statt einem. In einem Fußballvideo hat er so seine Mutter dribbeln lassen, komplett mit Jacke. Dass die KI sie zusätzlich noch als Verteidigerin eingebaut hat, zeigt, dass ein schneller Versuch nicht immer Gold ist.

Ein zweites Werkzeug kennt die Filmbranche seit Langem: Motion Transfer. Statt Darsteller mit Markierungspunkten vor einem Green Screen aufzunehmen, filmt man sich selbst mit dem Handy. Jens klettert über einen Stuhl, und das Modell macht daraus einen staksigen Roboter, der genau dieselbe Bewegung ausführt. Das Buch in der Hand wird dabei zum Zauberstab. Die Bewegungen wirken dadurch sehr natürlich.

## Erst das Standbild, dann der Clip

Der wichtigste Spartipp ist schlicht: Ein Bild zu rendern ist viel günstiger als 24 Bilder pro Sekunde. Wer eine Minute Film aus vier Clips braucht, entwirft die Schlüsselszenen deshalb zuerst als Standbilder. Das Endbild eines Clips ist das Startbild des nächsten. Dazwischen beschreibt man, was passieren soll, möglichst genau. Wer nur „mach mal was“ schreibt, muss sich über wilde Kamerafahrten nicht wundern.

Jens arbeitet dafür nicht mehr in der Weboberfläche, sondern lässt Claude über den MCP-Zugang von Krea arbeiten. In der Desktop-Anwendung hat er einen Projektordner angelegt, in dem Claude weiß, dass es mit Krea zusammenarbeitet. Für jeden Film gibt es einen neuen Chat und einen freigegebenen Ordner mit Referenzbildern. Ins Krea-Fenster muss er nur noch selten, etwa für den Export in hoher Auflösung, den die Schnittstelle nach seiner Erfahrung nicht anbietet.

> ### Von Spaghetti zum Kurzfilm
>
> Im März 2023 ging ein Clip um die Welt, der Will Smith beim Spaghettiessen zeigen sollte. Erzeugt hatte ihn das offene Modell ModelScope von Alibabas Forschungslabor DAMO. Der 20-sekündige Stummfilm bestand aus zehn einzeln erzeugten Abschnitten von je zwei Sekunden, mit verzerrten Gesichtern und Nudeln, die wie Brei aussahen. Der Clip gilt seither als inoffizieller Test für KI-Video. Heute stellt Krea einen gehosteten MCP-Server unter api.krea.ai/mcp bereit. Agenten wie Claude, ChatGPT oder Cursor können damit Modelle auflisten, Bilder und Videos erzeugen, Audio generieren und Knoten-Workflows starten. Nach Angaben von Krea stehen dabei unter anderem Seedance 2.5 mit Clips bis zu 30 Sekunden, Kling 4.0, Veo 3.1 und Wan 3.0 zur Verfügung. Die Anmeldung läuft über das eigene Krea-Konto, abgerechnet wird über den Krea-Tarif.

## Wie ein Filmteam arbeiten

Bei einem echten Film schreibt jemand das Drehbuch, jemand entwirft die Figuren in allen möglichen Posen, und bevor ein Set gebaut wird, hängen Skizzen an der Wand. Genau so geht Jens inzwischen vor. Mit Claude bespricht er zuerst die Geschichte: ein Teamfilm, ein Geburtstagsfilm, was am Ende betont werden soll, welche Figuren vorkommen. Dann legen beide die Figuren fest. Claude erzeugt über Krea erste Figurenbilder und ein Stilbild, etwa eine Weihnachtslandschaft. Drei bis fünf Prompts genügen, um den groben Stil zu klären.

Danach kommt das Storyboard. Jens lässt alle Szenen auf ein einziges Bild zeichnen, mit Namen für jede Szene. Das spart Tokens und Dateien. Parallel schreibt Claude das Drehbuch mit Szenennummern und dem Text für den Sprecher. In der Artefakt-Ansicht kann Jens direkt an einer Szene kommentieren, was falsch verstanden wurde. Über Krea ist auch ElevenLabs angebunden, Claude lässt die Sprechertexte also gleich einsprechen. Bei deutschen Texten lohnt sich genaues Hinhören, weil viele gute Stimmen aus dem Englischen kommen und mit deutschen Namen kämpfen.

Beim ersten Versuch hat Jens danach direkt die Clips rendern lassen. Manche Kamerafahrt war überraschend gut, aber eine Gruppe lief den Berg hinunter, während die andere hinaufging. Deshalb lässt er jetzt zusätzlich ein Motion-Storyboard anfertigen: schwarz-weiße Skizzen mit Pfeilen für die Bewegung und Hinweisen, wohin die Kamera schwenkt. Für die Übergänge hat er einmal eine Kamerafahrt vorgegeben und Claude gebeten, ähnliche zu entwerfen.

Dann musste Jens zum Training. Er hat Claude gesagt, es habe jetzt alles, und es solle fertig machen. Als er zurückkam, lag ein Film von mehreren Minuten vor, mit Musik und Vertonung. Ein paar Fehler gab es: Eine Person geht durch eine Hauswand, eine Schaufel taucht an einer Stelle auf, an der sie vorher nicht war. Für seinen Zweck war das ein beeindruckendes Ergebnis. Anderthalb Stunden hat er noch nachgearbeitet, zusammen kamen rund zweieinhalb Stunden. Gekostet hat der Film nach seiner groben Rechnung etwa 60 Euro bei Krea. Ein früherer Film, bei dem er jeden Clip direkt gerendert und bei Nichtgefallen neu erzeugt hatte, lag bei 200 Euro.

## Schnitt per Computer-Use

Beim Zusammensetzen gab es kleine Standbilder zwischen den Clips. Claude hat sich dafür selbst ein kleines Werkzeug geschrieben, das prüft, ob sich von einem Bild zum nächsten nichts verändert. Ich bin bei diesem Teil auf einem anderen Weg unterwegs. Ich habe mir vor Jahren Final Cut gekauft, als es noch einen Festpreis gab, das Programm geöffnet und wieder geschlossen, weil es mir zu kompliziert war. Für ein eigenes Projekt habe ich Claude per Computer-Use daran gesetzt. Die KI sieht den Bildschirm, bewegt die Maus, klickt und tippt. Sie hat Tonspur und Videospur angelegt, Übergänge gesetzt und einen Bildfehler gefunden, bei dem ein Clip am Ende ein paar Millisekunden zu weit lief. Schneller als ein Mensch ist das heute noch nicht, aber ziemlich zielsicher.

## Fazit

KI-Video ist kein Glücksspiel mehr, wenn man es wie eine Produktion behandelt. Die teuren Schritte stehen am Ende, die günstigen am Anfang: Geschichte, Figuren, Stil, Storyboard, Drehbuch, Bewegungsskizzen. Wer diese Reihenfolge einhält, rendert weniger doppelt und bekommt Figuren, die über den ganzen Film gleich bleiben.

Zwei Regeln gelten dabei wie bei Software auch. Nichts ohne das Einverständnis der Menschen, die im Film vorkommen, und nichts, was einen in rechtliche Schwierigkeiten bringt. Innerhalb dieser Grenzen entstehen Dinge, die ich ohne KI nie hinbekommen hätte. Wenn so ein Film jemandem ein Lächeln ins Gesicht zaubert oder die Arbeit eines Teams würdigt, sind 60 Euro gut investiert. Handgemacht ist das trotzdem, nur eben von Hand gepromptet.

---

Die ganze Folge: [Kino auf Token](https://think-ai.podigee.io/71-kino-auf-token)
Alle Folgen mit Volltext-Transkript: [Think Different. Think AI. Archiv](https://thinkdifferentai.de/)
