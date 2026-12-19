---
title: "Kino auf Token"
episode_index: 71
published: "Sat, 19 Dec 2026 10:14:00 +0000"
duration: "2897"
page_url: "https://think-ai.podigee.io/71-kino-auf-token"
image_url: "https://images.podigee-cdn.net/0x,shyIJpDKqdAwSB0_wtb4gEUv0X09gfPb-E_l0tVojHW4=/https://main.podigee-cdn.net/uploads/u73317/e4b306ba-10a6-4a19-8b9f-0e924f4e6bb2.png"
audio_url: "https://audio.podigee-cdn.net/2676082-m-2d373b037060a7868bcb03f658a0aaf2.mp3?source=feed"
guid: "482f5fc643feee6e074cda196c0d1adb"
source_feed: "https://think-ai.podigee.io/feed/mp3"
whisper_model: "medium"
language: "de"
language_probability: "1"
transcribed_at: "2026-12-19T11:18:46+00:00"
---

# Kino auf Token

**Veröffentlicht:** Sat, 19 Dec 2026 10:14:00 +0000
**Dauer:** 2897
**Webplayer:** https://think-ai.podigee.io/71-kino-auf-token
**Cover:** https://images.podigee-cdn.net/0x,shyIJpDKqdAwSB0_wtb4gEUv0X09gfPb-E_l0tVojHW4=/https://main.podigee-cdn.net/uploads/u73317/e4b306ba-10a6-4a19-8b9f-0e924f4e6bb2.png
**Audio:** https://audio.podigee-cdn.net/2676082-m-2d373b037060a7868bcb03f658a0aaf2.mp3?source=feed

## Beschreibung

KI-Videos vom Storyboard bis zum Schnitt: Workflow, Tools und was die Tokens kosten
Mark und Jens sprechen über KI-Videos, die kurz vor Weihnachten als Geschenk entstehen. Am Anfang steht die Frage, wie weit die Videomodelle heute sind und welche Tools sich lohnen. Genannt werden unter anderem Seedance, Kling und Minimax, dazu Krea als Oberfläche, in der Claude die Arbeit steuert.

Der Schwerpunkt liegt auf dem Workflow. Einzelne Clips sind schnell gemacht, aber aus vielen Clips entsteht erst dann ein Ganzes, wenn Bilder und Übergänge zusammenpassen. Mark erklärt, wie er mit Startbildern arbeitet, die aus dem Endbild des vorherigen Clips entstehen, und warum ein Storyboard die Zahl der Renderläufe senkt. Bei Bildmodellen kommt Nano Banana von Google zur Sprache, mit dem sich Bilder und Texte in Bildern gezielt ändern lassen.

Der zweite Teil dreht sich um Kosten. Ein Videoclip frisst viele Tokens, und wer einen Clip nach dem anderen neu rendert, weil ihm der Schnitt nicht gefällt, zahlt doppelt. Mark nennt einen Richtwert für einen zehnminütigen Clip, der Ausgang ist aber sein eigener Eindruck und nicht gemessen.

Kapitel:

00:00 — Begrüßung und Anlass: Weihnachtsvideos
01:00 — Stand der KI-Videogenerierung
02:20 — Modelle: Seedance, Kling, Minimax
04:17 — Bildmodelle: Nano Banana
07:00 — Referenzobjekte und Konsistenz
12:28 — Storyboard als Eingabe
18:39 — One-Shot-Clips und ihre Grenzen
20:02 — Startbild aus dem Endbild des Clips davor
26:07 — Gesamtkunst statt Einzelclips
31:02 — Storyboard mit beschriebenen Szenen
36:02 — Drehbuch, Storyboard, Motion-Storyboard
38:08 — Tokenwert und Kosten eines Clips
42:11 — Schnitt in Final Cut per Computer-Use
46:21 — Ausblick und Verabschiedung

Think Different. Think AI. mit Mark Zimmermann und Jens Scharnetzki.

Hören: Apple, Spotify, YouTube, RSS
https://think-ai.podigee.io

Transkripte und Artikel zu allen Folgen
https://thinkdifferentai.de

Neue Folge zuerst im WhatsApp-Kanal
https://whatsapp.com/channel/0029VbDJ4ZlGufIrpquad004

Wenn euch die Folge was gebracht hat: einmal bei Apple bewerten. Das entscheidet, ob jemand Neues uns findet.
https://podcasts.apple.com/de/podcast/think-different-think-ai/id1828021699

Feedback und Gäste: über die Show-Seite.

## Transkript

**[00:00:00]** Willkommen bei Think Different. Think AI., dem Podcast von Mark und Jens.

**[00:00:07]** Zwei technologieverliebte Köpfe, die nicht nur über künstliche Intelligenz reden, sondern sie leben.

**[00:00:14]** Hier gibt's klare Einordnungen, echte Praxiseinblicke und einen frischen Blick auf das, was möglich ist.

**[00:00:20]** Verständlich, kritisch und immer mit einem Augenzwinker.

**[00:00:24]** KI zum Nachdenken, zum Schmunzeln und vor allem zum Mitreden.

**[00:00:33]** Herzlich willkommen bei Think Different. Think AI. Ich muss euch was sagen, der Jens ist da, aber nicht nur der Jens ist da, sondern der Jens hat mir letztens was gezeigt und das hat uns spontan dazu gebracht, 24 Stunden später uns hinzusetzen und eine Folge über unser Thema zu machen. Jens, schön, dass du da bist. Und welches Thema ist es denn?

**[00:00:51]** Das Thema Video-Generierung mit KI, weil es Weihnachten ja sehr und bei mir ist es auch so in der Herbstzeit,

**[00:01:00]** vor allem viele Geburtstage, und dieses Jahr habe ich dann sehr, sehr viele KI-Videos produziert in den letzten Wochen.

**[00:01:08]** Und dabei mein Workflow ein bisschen angepasst, die KI sind auch besser geworden.

**[00:01:12]** Und als ich dir gestern was gezeigt habe, was ich kurz erstellt habe, haben wir gedacht,

**[00:01:16]** ach, das ist doch wieder mal eine schöne Folge, die wir machen konnten, um dir ein bisschen zu erklären,

**[00:01:21]** Wie ist der Stand der Dinge rund um das Thema KI-Video-Benerierung?

**[00:01:26]** Was sind da so Sachen, die man machen kann? Was Futurs gibt es?

**[00:01:28]** Worauf sollte man achten, wenn man das macht?

**[00:01:31]** Damit im Prinzip keine unnötigen Token zum Beispiel verbrannt werden

**[00:01:36]** und hinterher schöne Sachen rauskommen.

**[00:01:38]** Und da können wir heute ein bisschen davon erzählen.

**[00:01:41]** Und wir haben uns extra, nachdem du mir das gestern gezeigt hast

**[00:01:45]** und wir uns spontan entschieden haben, haben wir uns quasi

**[00:01:48]** unserem langen Plan ergeben, dass wir nämlich kurz vor Weihnachten auch

**[00:01:53]** Zeugen machen wollen für die kurz entschlossenen Weihnachtskäufer unterm

**[00:01:57]** Herrn. Nämlich die, die sagen, verdammter Axe, ja, ist denn schon wieder Weihnachten?

**[00:02:00]** Ist das Jahr schon wieder rum? Ich habe ja nichts für meine Lieben. Und ich sage

**[00:02:04]** mal so rum, ich kann nicht malen. Ich grüße gern meinen Vater, der weiß das. Der hat mir

**[00:02:08]** früher mal sehr stark in der schulischen Zeit geholfen.

**[00:02:10]** Meine künstlerischen Fähigkeiten sind auch schrecklich. Ich grüße meine Frau,

**[00:02:14]** ja, das kann sie sicherlich beurteilen, weil sie macht das ja

**[00:02:16]** professionell und du kannst das vielleicht auch das eine mal einschätzen.

**[00:02:19]** Jetzt bin ich damit vielleicht nicht der Künstler unterm Herrn, was wir uns heute

**[00:02:23]** besprechen, aber ich habe definitiv im Sinne der KI demokratisiert uns

**[00:02:27]** Fähigkeiten, Möglichkeiten und so habt auch ihr vielleicht Möglichkeiten, Dinge

**[00:02:32]** zu tun mit den KI-Systemen unserer Wahl und mit welchem Themenblock wollen wir anfangen?

**[00:02:39]** Lass uns erstmal so einen leichten Überblick über, was ist denn

**[00:02:41]** eigentlich Videogenerierung mit KI, was gibt es da eigentlich für

**[00:02:44]** Möglichkeiten. Da vielleicht anfangen, was soll man sagen? Ja, draußen hat vielleicht der eine

**[00:02:49]** oder andere schon von unterschiedlichen KI-Videogenerierungsmodellen gehört. Da ist

**[00:02:54]** dann so was wie Seedance zum Beispiel zu nennen. Dann gibt es Klinge, Minimax, H3,

**[00:03:00]** genau solche Sachen. Google hat auch eins draußen. Also da sind unterschiedliche,

**[00:03:04]** das ist auch vielleicht nochmal wichtig. Es gibt tatsächlich auch immer noch, obwohl man

**[00:03:08]** ja immer das Gefühl hat, dass die großen KIs alles können, gibt es einfach auch sehr,

**[00:03:12]** sehr viele LMMs im medizinischen Umfeld, aber jetzt hier in diesem Fall im Videoschnitt-Umfeld,

**[00:03:17]** die speziell darauf trainiert sind, quasi Videos zu bearbeiten, zu schneiden.

**[00:03:23]** Dafür werden die trainiert mit Daten, damit die hinterher auch tatsächlich solche Sachen

**[00:03:28]** machen können, wie was ich jetzt in der letzten Woche erlebt habe.

**[00:03:31]** Ich hatte als Beispiel, für was man den Unterschied so ein bisschen feststellt,

**[00:03:37]** die eine oder andere KI stellt sich unter Umständen vielleicht ein bisschen quer

**[00:03:40]** bei der Frage, was du vorhast. Wir haben ja ein paar Cases vielleicht, die ich ja

**[00:03:43]** sehe von meinen, du vielleicht ein bisschen von deinen. Und wo die eine oder andere KI

**[00:03:46]** sagt, würde ich jetzt vielleicht nicht machen und einfach sagt, stopp, ob das

**[00:03:50]** heißt berechtigt oder unberechtigt ist, kommen wir später drauf. Und manche andere

**[00:03:53]** KI-Systeme sind auch darauf professionalisiert, dass sie zum

**[00:03:56]** Beispiel jetzt nicht Videos für dich machen im ganz normalen Stil, wie wir

**[00:04:01]** es kennen, wenn wir uns die Welt draußen erkunden, ja schön bunt und alles.

**[00:04:04]** also mega real, ja, die Natur ist ja wahnsinnig hochauflösend, sondern dir das mehr so als

**[00:04:11]** Illustration dann zeigt. Dafür gibt es ja spezielle Modelle. Und gerade bei den Bildmodellen, ja,

**[00:04:17]** in meinem Video ist ja die Aufeinanderfolgung von Bildern. Ein Bildmodell alleine ist ja auch

**[00:04:22]** ganz viel, gerade so im Umbruch. Ich habe vor kurzem noch von Quen das Bildmodell gerne

**[00:04:28]** benutzt auf meinem Rechner, weil das schöne Bilder gemalt hat. Ehrlicherweise habe ich auch

**[00:04:33]** gerne das unzensierte Modell genutzt. Also ein Modell, das quasi von den Guardrails

**[00:04:38]** befreit wird und wenn man ihnen bittet, etwas zu tun, sich dann quasi nicht

**[00:04:42]** hinstellt und sagt, na mach ich nicht, nee, sondern das auch tut für den

**[00:04:46]** persönlich privaten kleinen Rahmen, für die Liebsten, sage ich mal. Und da ist

**[00:04:52]** jetzt beispielsweise auch von Google das neue NanoBanana rausgekommen. Ich denke

**[00:04:56]** immer an die Minions. Banana! Aber an der Stelle war NanoBanana damals mit

**[00:05:01]** war der Nanobanane ja ein Modell, das erstmalig in die Masse das Thema Textgenerierung gebracht hat,

**[00:05:07]** dass Texte aussahen wie Text, dass man es lesen konnte. Da haben wir heute so Beispiele gebracht,

**[00:05:12]** wie ich mache ein Foto von der Küche und sage, schreibe mir englische Vokabeln dazu und

**[00:05:16]** dann wurden englische Vokabeln dazu geschrieben oder ändere Texte in einem Bild und so was.

**[00:05:19]** Und jetzt hat Google mit dem neuen Nanobanane anscheinend wieder den Vogel abgeschossen.

**[00:05:24]** Warum sage ich anscheinend? Ich habe es jetzt noch nicht wirklich ausprobiert,

**[00:05:28]** Aber was ich gesehen habe, ist, er zerlegt dir jetzt anscheinend auch Bilder in Ebenen.

**[00:05:33]** Und zwar so, dass du auch sagen kannst, okay, gut, ich ändere nur den Hintergrund, nur

**[00:05:38]** den Vordergrund, nur die Brille, nur das Gesicht, nur den Menschen vorne links und

**[00:05:42]** dass du auch Inhalte verschieden kannst und dass dann zum Beispiel auch Schattenwürfe

**[00:05:46]** und Ähnliches angepasst werden.

**[00:05:47]** Und ich finde, das ist ja allein, wenn man sich das in den Demos anschaut, mal wieder

**[00:05:53]** unglaublich, wie gut das wird, weil hast du früher Photoshop gebraucht und hast damit

**[00:05:57]** irgendwie, keine Ahnung, mit Ebenen gearbeitet, dann wirst du wahrscheinlich heute immer noch

**[00:06:02]** Photoshop brauchen für den guten Geschmack oder du wirst irgendwie den guten Geschmack brauchen,

**[00:06:05]** um der KI zu sagen, was guter Geschmack ist. Aber die Tatsache, dass du jetzt sagst, okay gut,

**[00:06:10]** wir sind jetzt hier, beispielsweise, stell dir vor, du bist in einem Raum, ja Tisch, so ein

**[00:06:13]** Saatfels, irgendwie ein Whiteboard, keine Ahnung was und du gehst jetzt hin und sagst, du willst

**[00:06:17]** jetzt ein Foto machen und für das Foto sollen die Sachen jetzt nicht rausretuschiert werden,

**[00:06:21]** das kennt man ja schon, sondern verschoben werden, damit es einen professionellen Eindruck hat.

**[00:06:24]** Also das ist ja tatsächlich, da bekommt man jetzt sehr viele Möglichkeiten, die handelt.

**[00:06:29]** Was in den letzten Jahren ja auch passiert ist, ist, dass diese Video-Generierungs-KI immer umfangreicher in dem Kontext geworden sind.

**[00:06:39]** Aber auch das Thema, dass die am Anfang natürlich nur sehr kurze Videos produziert haben,

**[00:06:43]** also so 6-7 Sekunden lang und dann musste man die zusammen schnibbeln, da wird die Länge immer größer.

**[00:06:49]** Also, die Länge, in der die KI dann etwas produzieren kann,

**[00:06:55]** reicht jetzt 15 Sekunden oder teilweise noch länger.

**[00:06:58]** Das heißt, sie kann im Prinzip komplexe Bewegungen, Motion-Abläufe und alles dann reinmachen

**[00:07:03]** und macht die nicht nur noch so kurze Snippets, sondern sind schon längere Themen.

**[00:07:07]** Und seitdem ist es spannender geworden, eben auch zu sagen,

**[00:07:09]** okay, wenn ich jetzt mal einen Kurzfilm produzieren möchte,

**[00:07:13]** der vielleicht, wie dieser Beispielfilm, den ich dir gezeigt habe, zehn Minuten lang ist,

**[00:07:17]** Da muss ich halt nicht mehr in wie zig, hunderte kleine Snippets produzieren, sondern

**[00:07:22]** die KI kann dann schon sehr, sehr gut auch da längere Kontexte halten und eine

**[00:07:27]** tatsächlich durchgehendige Figurtreue, durchgehendige Hintergrundbilder, Storyline und sowas dann eben alles machen.

**[00:07:34]** Ich weiß nicht mehr, welches Modell das war, aber das Klingen wurde,

**[00:07:37]** müsste ich tatsächlich mal nachreichen, nee, was sie dennst,

**[00:07:40]** dass du nämlich auch bis zu 50 Referenzobjekte definieren kannst, die dann quasi konsistent in den Filmen vorkommen.

**[00:07:46]** Ja und 50 Referenzobjekte, das hört sich nicht nur viel an, aber ich sag

**[00:07:51]** erstmal, für den Hausgebrauch kriegt man 50 zusammen. Also, das ist eine Menge Holz.

**[00:07:57]** Das heißt, das geht schon sehr gut und Silenz ist auch ein guter

**[00:08:00]** Stichpunkt, mit dem habe ich jetzt zum Beispiel viele von diesen Geburtstag-

**[00:08:04]** Könnte meinen, ich hab's immer gesagt.

**[00:08:05]** Genau, Silenz macht da wirklich echt, liefert meiner Meinung nach, für mich

**[00:08:09]** persönlich gerade sehr, sehr gute Ergebnisse. Vielleicht gehen wir mal

**[00:08:14]** Bisschen so ein Toolaufbau rein? Genau, ein Toolaufbau und wie kann man das eigentlich machen,

**[00:08:19]** teilweise? Also klar könnte man jetzt irgendwie hingehen und sagen, ich gehe jetzt, lade mir

**[00:08:23]** auch gerne lokal und laute halt ein bisschen länger der Video-Rührungskai. Nutze die auf

**[00:08:30]** diversen Webseiten, da gibt es sowas wie X-Feld oder Crea, das sind solche, ja, wie man das

**[00:08:37]** nennen, das sind so Aggregatatoren einfach, die im Prinzip mehrere Video-Kais dir anbieten,

**[00:08:42]** von unterschiedlichen Anbietern, darüber eine Art Toolset, weil wenn ich jetzt zum Beispiel

**[00:08:52]** einer KI sage, dann machen wir ein Einfach und Zwei Beispiel, ich möchte zwei Videos,

**[00:08:57]** die jeweils gerendert worden sind, mit gewissen Promts zueinander schneiden, dann ist das

**[00:09:03]** ja wieder eigentlich fast wie so ein Prompt, der ich der KI wieder mitgebe, mach das,

**[00:09:06]** schneide das mal zusammen.

**[00:09:08]** Was diese Anbieter machen, sind uns Menschen dann eben Tools wieder zur Verfügung zu stellen,

**[00:09:14]** die eine grafische Beobachtfläche haben, wo ich dann auch diese Sachen händisch machen kann.

**[00:09:19]** Da gibt es dann zum Beispiel jetzt bei Craya gibt es so einen Motion-Study.

**[00:09:22]** Das sieht eigentlich aus wie so ein einfacher Video-Bearbeitungstool.

**[00:09:26]** Da habe ich eine getrennte Tonspur, kann mehrere Tonspuren einfügen, kann Videoclips einfügen,

**[00:09:31]** ob die jetzt direkt gerendert sind oder Videoclips, die ich privat aufgenommen habe.

**[00:09:36]** das ist dann egal, kann das wieder so ein bisschen, kann das Level hochladen, kann das

**[00:09:38]** benutzen wie so ein Video-Editor. Oder es gibt so ein Note-Editor, wie man das von den

**[00:09:43]** N8n-Workflow-Thematiken kennt, wo ich sage, okay, es gibt verschiedene Workflows, die

**[00:09:48]** ich habe, dann möchte ich vielleicht an dem einen Workflow möchte ich zum

**[00:09:51]** Beispiel erst noch ein Bild generieren von meinem Charakter, das soll dann an

**[00:09:55]** dem nächsten Note der Videogenerierung übergeben werden und dann kann ich

**[00:09:58]** dann einfach auswählen, ach, jetzt möchte ich dir die Nano-Banana-Video

**[00:10:01]** flingen, bla bla bla, Seedance oder irgendwas anderes benutzen, je nachdem,

**[00:10:05]** welche die besten Ergebnisse für mich liefern und kann mir das so zusammenbauen.

**[00:10:09]** Nein, da gibt es halt verschiedene Anbieter. Ich würde das zusammenbauen,

**[00:10:11]** vielleicht noch versuchen, ein bisschen zu verbildlichen.

**[00:10:14]** An dieser Stelle kleine Werbung. Wenn ihr das machen wollt, holt euch doch

**[00:10:18]** einen Kurs von Jens und Scharnetzky. Nein, Spaß beiseite, wir monetarisieren ja nicht.

**[00:10:22]** Also, Note, ich würde mal sagen, stellt euch einen Kasten vor. In dem Kasten

**[00:10:28]** könnt ihr Dateien reinladen und Befehle reinschreiben und dann

**[00:10:31]** passiert in diesem Kasten was. Sehr vereinfacht, ausgedrückt und

**[00:10:34]** übergreifen. Und dann hast du einen Kasten, in dem sagst du, nimm das Bild, das ich hochgeladen habe,

**[00:10:38]** und mach da raus eine Strichzeichnung oder hol das Gesicht raus. Oder keine Ahnung, das ist mir

**[00:10:43]** fehlt. Und dann hat dieser Kasten vereinfacht einen kleinen Knopf, einen kleinen Bubble,

**[00:10:47]** einen kleinen Kreis. Da steht dann vielleicht Output dran. Und dann kannst du Linien ziehen

**[00:10:51]** zwischen so einem anderen Kasten. Das heißt, du ziehst den Output von dem einen in den Input

**[00:10:55]** von dem anderen. Und dann kannst du halt sagen, okay, der neue Input ist jetzt nicht ein

**[00:10:58]** hoch von mir hochgeladenes Bild, sondern das Ergebnis aus dem vorherigen Kasten. Und dann

**[00:11:02]** bearbeitet man das weiter. Diese Kästen haben mittlerweile mehrere Inputs und mehrere Outputs

**[00:11:06]** mit verschiedenen Hier und Da und Überhaupt- und Einstellmöglichkeiten. Von der Seite sollte das

**[00:11:10]** nur der Versuch sein, zu erklären. Und bei N8n ist das halt auf die Programmierung der N8n

**[00:11:16]** Workflows optimiert. Und bei diesen Grafik-Dingern ist das halt mehr so für Bildbarbeitung.

**[00:11:21]** Für Bildbearbeitung, ja. Und jetzt nochmal vielleicht auch als Beispiel nochmal unsere

**[00:11:25]** Cover. Die machen wir ja auch mit so einer Note, die wir uns angelegt haben in Craya,

**[00:11:30]** wo im Prinzip wir hingehen und sagen, aha, da ist dann zum Beispiel ein erster Note,

**[00:11:35]** ein Text-Input-Field, wo ich einfach im Prinzip nur das, was Mark und ich so als Skript gegeben

**[00:11:41]** haben für eine Folge reinwerfe, dann interpretiert einen Text-LMM. Das kann dann eine Fable sein,

**[00:11:48]** das kann auch mehr sein, das ist egal, kann ich auch da auswählen, auch über

**[00:11:51]** Craya, kann also auch da die normalen Text-LMMs ansprechen, interpretiert das,

**[00:11:56]** beurteilt das, was es für Bilder daraus generieren würde, und gibt das dann

**[00:12:01]** innerhalb dieses Tools quasi an den nächsten Node weiter, der dann ein

**[00:12:06]** Bildgenerierungs-Node ist. Da habe ich dann einfach drei oder vier, und die nehmen

**[00:12:10]** dann einfach aufgrund von der Texteingabe und Referenzbildern, die ich

**[00:12:14]** dann auch quasi per Node mit solchen Verbindungslinien, wie der Mark gerade

**[00:12:17]** erzählt habe, mit diesen Bildgenerierungs-KI-Nodes, die gebe ich dann im

**[00:12:22]** Im Prinzip alles kam man mit und dadurch weiß dann die Bildgenerierungs-KI heute ist das Thema das und das.

**[00:12:27]** Das soll immer so aussehen, da soll immer Mark links und Jens rechts sein.

**[00:12:31]** Da soll im Prinzip das Finktiff, Finktink, AI unten stehen und oben kommt der Podcasttitel und generiert das dann raus.

**[00:12:36]** Und dann habe ich einfach so, dann gucken Mark und ich mal, weil wir dann fünf oder sechs Outputgenerierungs-Images dann angelegt haben,

**[00:12:42]** dass man sagen kann, okay, automatisch springen dann einfach fünf oder sechs KIs an jeweils, um das richtige Bild zu generieren.

**[00:12:50]** und dann können wir im Prinzip einfach eine Auswahl treffen, um eins daraus auszuwählen.

**[00:12:53]** Also das sind solche Sachen, die in diesen Bild- und Videogenerierungstools angeboten werden,

**[00:12:58]** um einem so ein bisschen eine visuelle Art und Weise zu geben, damit zu arbeiten,

**[00:13:03]** um Sofferenzen zu machen, um vielleicht Input reinzuliefern,

**[00:13:07]** wie ein Storyboard zum Beispiel, wenn man Video generiert, aber da komme ich gleich.

**[00:13:12]** Ich wollte auch gerade sagen, eine Überleitung, aber vorher noch ein Hinweis,

**[00:13:15]** ihr habt jetzt nicht keinen Spoiler gehört, also wenn wir sagen,

**[00:13:17]** Skript hochladen. Das ist nicht die wortwörtliche Wiedergabe unseres heutigen

**[00:13:20]** Gespräches, sondern die bloße Blattsammlung zum Thema nach dem Motto

**[00:13:25]** welchen Link wollten wir denn erwähnen, welche Studie haben wir denn mal

**[00:13:28]** vielleicht als Titel. Ja, also das reicht aber den System durchaus aus,

**[00:13:32]** wenn du halt sagst, okay, du willst das Cover haben. Und an der Stelle vielleicht

**[00:13:36]** noch ein kleiner Hinweis in eigener Sache. Ich habe mal gerade heute Morgen

**[00:13:39]** nochmal die Statistiken geschaut. Wir haben sehr viele, die uns über den

**[00:13:42]** RSS-Kanal bzw. die Webseite anhören. Wenn ihr noch keinen Podcast

**[00:13:47]** euer Wahl habt, können wir auch mal über Podcast-Player eine Folge machen. Aber es

**[00:13:51]** wird sich durchaus lohnen, es zu abonnieren, dann kriegt ihr nämlich viel

**[00:13:54]** einfacher mit, dass es da was Neues gibt. Jetzt haben wir diese Bilder, ja, und haben

**[00:13:58]** wir Ihnen schon gesagt, eine Bilder sind eine große Ansammlung von Bildern,

**[00:14:02]** könnte ein Video werden. Früher war das bei mir ein Daumenkino. So, hast du

**[00:14:07]** hier in die Hand genommen und hast schnell durchgeblättert und hast ein

**[00:14:09]** Strichmännchen tanzen sehen. Heute wünschst du dir zum Beispiel so ein

**[00:14:13]** Strichmännchen von der KI und manche Systeme, egal, du bist jetzt Creator oder

**[00:14:17]** ich nutze KeyAI sehr gerne, Higgs Field oder wie heißt das? Da kannst du ja auch mit

**[00:14:23]** verschiedenen Verfahren arbeiten, du gibst ihm ein Bild und sagst, was

**[00:14:26]** passieren soll und dann passiert was mit dem Bild, so nach dem Motto, ich mach

**[00:14:30]** ein Foto von Jens und dann gebe ich dem das und dann soll der Jens

**[00:14:34]** weglaufen. Das ist dann der Moment, wo dann diese KI-Systeme manchmal auch

**[00:14:37]** sagen, mach ich nicht, weil wenn ich einen Jens abbilde, ist der Jens noch

**[00:14:40]** nicht, wir müssen an dem Podcast arbeiten, eine Person des Ruhmes, sondern wenn ich da jemand hoch

**[00:14:45]** lade wie, keine Ahnung, Robby Downey Jr., dann sagt er, ah, das könnte aber sein, dass das jetzt

**[00:14:50]** vielleicht, also das ist ein richtiges Schützgerät. An der Stelle unterscheiden sich dann unter

**[00:14:55]** Umständen Modelle, die Guardrails haben oder nicht. Aber sei mal dahingestellt, ja, also

**[00:15:01]** die einfachste Falle ist, du gibst der KI quasi den Auftrag, animiere mir dieses Bild und

**[00:15:05]** gibt so ein bisschen vor und dann hast du halt einen 15, 30 Sekunden wieder Jens,

**[00:15:10]** Volleyball spielen, Seil hüpfend, in dem Raum mit dem Flip-Jump und im Side-Face-Hub

**[00:15:15]** einen Podcast aufnimmt. Genau. Und das ist manchmal ein spannendes Thema, was du

**[00:15:21]** sagst, das könnte man jetzt prompten und dann würde heutzutage ein immer

**[00:15:25]** besseres Ergebnis kommen, weil die KI weiß, wie Volleyball aussieht und all diese Sachen

**[00:15:29]** macht das ganz gut. Man erinnere sich an Will Smith, der Spaghetti isst.

**[00:15:32]** Das Spektakel ist eine Wildness, war damals so ein Bild, ein Video, das im Netz war, das war ja furchtbar.

**[00:15:38]** Mittlerweile würde ich sagen, euer gut, hat sowohl Tischmanieren als auch Copyright-Protekken, ist aber egal.

**[00:15:44]** Das ist im Prinzip so, das funktioniert auch, ich würde jetzt immer noch sagen, okay-isch.

**[00:15:49]** Also wenn man jetzt so was promptet und sagt, ich kriege daraus dann ein tolles Video und das sieht super aus, ja, das kann klappen, muss aber nicht, ehrlich gesagt.

**[00:15:59]** Die Tools bieten immer so schöne Videovorlagen.

**[00:16:07]** Wenn man aber das erste Mal mit rumspielen muss, möchte, wie der Mark auch gerade beschrieben hat,

**[00:16:11]** dann bietet es sich einfach an, so in ein Tool reinzugehen.

**[00:16:14]** Da hat man dann solche Sachen wie Face Swap oder sowas.

**[00:16:17]** Da gibt es dann vorgefertigte Videos.

**[00:16:19]** Kennen wir, kann das doch auch, oder?

**[00:16:21]** Ja, genau, da gibt es alle möglichen.

**[00:16:23]** Da gibt es dann so vorgefertigte Videos wie, keine Ahnung,

**[00:16:25]** Jemand auf dem Jetski sitzt, rumtanzt mit irgendwelchen Tänzern oder irgendwas anderes und wenn man da einfach nur ein Referenz-Image hochlädt für das Foto der Person, mit der man dann quasi in dem Video sehen möchte, dann kriegt man echt sehr, sehr gute Ergebnisse.

**[00:16:39]** Weil dann im Prinzip der Rahmen, wo die KI arbeiten muss, eher kleiner ist. Sie muss im Prinzip nur bei dieser einen Person quasi dafür sorgen, dass der Kopf ausgetauscht wird, die restlichen Bewegungen sind alles schon vorhanden und als Vorgabe vorhanden und dadurch kann sie das sehr, sehr gut machen.

**[00:16:54]** Da brauche ich einen Tipp von dir.

**[00:16:56]** Jetzt bin ich gespannt, ob du mir helfen kannst.

**[00:16:57]** Ansonsten geht es in die Community.

**[00:17:00]** Stell dir vor, ist jetzt auch völlig egal woher.

**[00:17:02]** Du hast eine Filmsequenz, die ist zehn Sekunden.

**[00:17:05]** Und darauf ist eine Person und du möchtest jetzt das Gesicht tauschen.

**[00:17:09]** Was mir auffällt, ist, dass ich sehr häufig das Gesicht getauscht bekomme,

**[00:17:13]** was das Aussehen des Gesichtes angeht.

**[00:17:16]** Aber die Gesichtsmuskulatur, die Kopfform bleibt manchmal sehr...

**[00:17:24]** Was heißt manchmal? Bei mir sehr häufig am Original, wodurch du zwar einerseits siehst,

**[00:17:29]** ach guck mal, soll der Mark sein, aber andererseits, weil der Name schon gefallen ist,

**[00:17:34]** sieht das mehr aus wie Robbie Downey Jr. und wer mich kennt, weiß, dass ich mit Robbie Downey Jr.

**[00:17:38]** sehr wenig zusammen habe, aber wenn du das in die KI schmeißt, passiert das so. Würde das so

**[00:17:42]** passieren, würde ich formulieren. Und an der Stelle, damit man sich das vorstellen kann,

**[00:17:46]** irgendeine Idee, welche Systeme da an der Stelle besser sind. Ich hab das mit Klingen mal

**[00:17:50]** probieren und sowas. Das ist immer irgendwie schwierig.

**[00:17:54]** Ich kann es jetzt nicht falsch sagen, aber ich hatte mit Kimi das bei Creama gemacht, da war

**[00:18:02]** eben auch so ein Fest-Swap-Thema. Das hat wunderbar funktioniert und wurde noch besser,

**[00:18:06]** wenn man immer so zwei, drei Referenz-Images auch nimmt. Das heißt, dass du sagst, okay,

**[00:18:09]** das ist nicht nur ein Bild, sondern sind da zwei oder drei. Da hat es dann sehr gut

**[00:18:12]** funktioniert, dass die ganze Person sauber ausgetauscht wurde. Ich hatte das in dem Fall,

**[00:18:17]** es ging mit Paten, das auch genutzt. Da war so ein Fußball-Dribble-Video aus irgendeiner

**[00:18:22]** Original-Fußball-Szene und da konnte man quasi so einen Personenswap machen und hatte da in

**[00:18:28]** dem Fall zwei, drei Bilder von meiner Mutter mal hochgeladen und dieser junge Mann, der da

**[00:18:34]** Fußball gespielt hat, war dann aber tatsächlich meine Mutter komplett mit Klamotten und alles,

**[00:18:38]** die Jacke war, die auf dem Foto zu sehen war, war am Schwingen. Also da hat das wirklich

**[00:18:41]** sehr, sehr gut funktioniert, diese gesamte Person auszutauschen und dass es nicht irgendwie

**[00:18:45]** awkward war. Bis darauf natürlich, dass meine Mutter, ich habe meine Mutter nie so gut Fußball

**[00:18:49]** spielen können. Aber das war schon ziemlich geil. Aber auch da jetzt mal

**[00:18:56]** wieder so ein kleines aus dem Nickes hin. Trotzdem kamen auch Verteidiger und so was vor

**[00:19:00]** in diesem Video. Die KI hat es dann trotzdem hinbekommen, auch meine Mutter dann auch

**[00:19:04]** einmal noch als Verteidigung zu rendern. Also war dann so ein bisschen wild die Zähne,

**[00:19:08]** weil meine Mutter dann mehrmals in der Zähne. Also es ist nicht alles sofort Gold, was da

**[00:19:12]** glänzt, wenn man so einfach mal so One-Shot manchmal in diesen Tools durch einen kleinen

**[00:19:18]** Klipp erstellt. Du hast jetzt anonym irgendwelche Fußballer genannt, ich

**[00:19:22]** hatte jetzt mal Beispiel eines Darstellers genannt, ja, demnächstes Doomsday,

**[00:19:25]** freue mich auf die Kino-Vorführung. Wie gesagt, wir sind nicht befranchised,

**[00:19:30]** von der Seite kriegen wir kein Geld, wir können ja alle Marken nennen,

**[00:19:32]** wie würde es die sind, das ist an der Stelle egal, bringt uns nichts.

**[00:19:35]** Aber wenn man trotzdem diese markanten Gesichtszüge von dem Darsteller sieht und weiß,

**[00:19:41]** wie hier Tony Stark und was weiß ich aus Marvel rennt, dann merkt man durchaus mindestens einen

**[00:19:45]** Unterschied zwischen ihm und mir. Da kann man sich das vielleicht vorstellen. So, das Thema

**[00:19:49]** Face Swap. Aber es gibt ja noch ein bisschen mehr. Ich meine, Face Swap heißt ja, okay,

**[00:19:53]** ich nehme ja keine Ahnung. Ein Video von sonst woher oder ein Bild von sonst woher und tausche

**[00:19:56]** was aus. Damit habe ich aber jetzt, ich sag mal, die Kreativität, von der ich vorhin sprach,

**[00:20:00]** dann beim letzten Mal noch als Bild, jetzt beim Video, ja noch nicht genüge getan. Was können

**[00:20:06]** wir dann noch Cooles machen mit einfachsten Mitteln für ein schönes Weihnachtsvideo?

**[00:20:11]** Was häufig gerne gemacht wird, wenn man jetzt auch in Richtung denkt, ich möchte jetzt,

**[00:20:16]** wir hatten das vorhin erzählt, mit den KI-Kamera-Glips-Rennlern, was ein probates

**[00:20:21]** Mittel ist, ist zum Beispiel, wenn ich jetzt ein längeres Video haben möchte, dass ich

**[00:20:25]** der KI quasi ein Anfang und ein Endbild mitgehe. Aber dann von diesen Sequenzen,

**[00:20:30]** nicht vom ganzen Film, sondern von Sequenzen. Das heißt, wenn ich jetzt sage, ich möchte

**[00:20:35]** vielleicht eine Minute haben und muss das irgendwie aus vier Clips zusammenschneiden,

**[00:20:38]** dann ist es eine schlaue Idee, vielleicht erst mal mit einer Bildgenerierungs-KI und vielleicht,

**[00:20:45]** ich komme jetzt gleich auch nochmal zu so einem besseren Workflow da tatsächlich,

**[00:20:47]** wo man andere KI's noch einbindet, sich zu überlegen, wie könnten jetzt diese

**[00:20:51]** vier, fünf, sechs Einzelzäden aussehen, die ich in diesem Video haben möchte und

**[00:20:55]** generiere mir die erst mal als Standbild. Macht aus mehreren Gesichtspunkten Sinn,

**[00:21:00]** ich spare erstmal Tokens auf. Weil ein Bild rendern ist deutlich günstiger als 24 Bilder pro Sekunde

**[00:21:06]** zu rendern von der KI. Das heißt, Videogenerierung frisst auch sehr, sehr viele Tokens. Da muss man

**[00:21:11]** aufpassen. Das heißt, da den Schritt zurückzutreten und erst mal sich ein paar Standbilder zu machen,

**[00:21:18]** diese Standbilder dann der KI zu geben und zu sagen, okay, das ist dann halt das Endbild

**[00:21:24]** von dem einen Clip, ist das Startbild von dem nächsten Clip. Dadurch kann ich dann eine

**[00:21:28]** sehr hohe Konsistenz zum Beispiel haben. Das ist ein sehr, sehr probates Mittel, was gerade

**[00:21:31]** benutzt wird, dass man mit so Start- und Endbildern dann einfach arbeitet, um festzulegen, was die KI

**[00:21:37]** dann machen soll und wo vielleicht auch dieser Filmschnipsel, den ich habe, in der Einstellung

**[00:21:41]** enden soll. Gut, und das Ende des einen ist der Anfang des nächsten. Und von der Seite kann

**[00:21:48]** ich mir halt auch gut vorstellen, dass die KI, was heißt vorstellen, der das auch schon erlebt,

**[00:21:52]** mit Start- und Endbild gut was anfangen kann, wenn du die Szenen dazwischen beschreibst und nicht

**[00:21:56]** einfach mach mal was, weil dann brauchst du dich auch nicht wundern, wenn wilde Kameras

**[00:22:00]** harten oder sonst was passieren, sondern möglichst gut beschreibst.

**[00:22:04]** Was noch was beschreiben dann sein kann, ist auch das, Entschuldigung, das was

**[00:22:09]** ich häufig in der... Das ist übrigens unser Watermark, Heuspern, damit ihr wisst,

**[00:22:15]** es ist echt und regelmäßig. Also weiter geht's. Was häufig auch

**[00:22:19]** natürlich auch schon lange in der Filmindustrie bekannt war, was in der

**[00:22:24]** und das die hoffentlich eingesetzt wird, erkennt alle diese Green-Screen-Geschichten,

**[00:22:27]** wo Schauspieler mit Punkten beklebt, dann irgendwo lang hüpfen vor der Wand

**[00:22:32]** und dann hinterher im Prinzip in der Postproduktion das 3D-Rendering drum gemacht wird.

**[00:22:38]** Dieses Verfahren, dass ich sage, ich nehme etwas auf und nehme eine Motion auf

**[00:22:44]** und dann wird im Prinzip aus dem Schauspieler, der dann so langsam durch den Raum geht,

**[00:22:48]** hinter der große Ork oder der Drache, der irgendwo durch die Gegend fliegt.

**[00:22:53]** Das heißt, dieses Motion-Transfer-Thema ist auch ein privates Mittel, um sehr, sehr gute Ergebnisse zu erreichen.

**[00:22:57]** Also ich kann sagen, wenn ich der KI jetzt mitgebe, ich möchte einen leicht staxigen Roboter, der über einen Stuhl klettert, rendern,

**[00:23:07]** dann könnte ich mich jetzt einfach von dem Mark aufnehmen lassen, wie ich über den Stuhl klettere.

**[00:23:13]** Dieses Video gebe ich dann als Referenz, Motion, auch einfach wieder in den jeweiligen KI-Tools, das ist relativ einfach,

**[00:23:20]** gebe das mit und dann wird, ich beschreibe dann noch, jetzt möchte ich so einen, keine Ahnung, metallisch aussehenden Tesla-Bot oder T800 oder was auch immer haben, ja.

**[00:23:30]** Und dann passt das sehr, sehr gut. Dann können diese Motions wunderbar übertragen werden und dadurch erreicht man eine sehr natürliche Bewegung.

**[00:23:38]** Das kann ich noch weitertragen, kann das auch noch mit Objekten auch machen, dass ich sage, okay, den Stuhl oder den großen, keine Ahnung,

**[00:23:47]** Mach aus dem Computer oder aus dem Buch, das ich in Hand habe, mach daraus ein, an der Stelle

**[00:23:52]** soll ein kleines, magisches, whatever, blitzgegöltes, oder sowas.

**[00:23:57]** Und zwar genauso, das ist der Witze gebrummt, ja, immer das magische, das ist so ein bisschen

**[00:24:02]** gebrummt schreiben.

**[00:24:03]** Wenn man mal kreativ sein muss, dann klappt es gerade nicht.

**[00:24:05]** Also was auch immer dann ist, ihr könnt euch mal vorstellen, auch diese Objekte,

**[00:24:07]** die ich dann in Hand habe, können im Prinzip, kann ich sagen, okay, aus diesem Objekt

**[00:24:10]** mach bitte, keine Ahnung, einen Zauberstab oder was auch immer dann dieser Roboter

**[00:24:14]** gerade braucht.

**[00:24:15]** Egal, also das sind Sachen, die gut funktionieren, so Motion-Transfer-Thema.

**[00:24:20]** Das habt ihr vielleicht auch schon ab und an mal im Video so gesehen, wenn ihr da so

**[00:24:25]** geht, justiert wie T800-Tennis-Spiel, dann ist das, also ich meine, wir nehmen das

**[00:24:32]** noch im Jahr 26 auf, wer weiß was, wo du die Dinge, die du nichtstfähigst, sind,

**[00:24:36]** aber an der aktuellen Standertechnik, nicht echt, dann ist das durch solche

**[00:24:40]** KI entsprechend.

**[00:24:42]** Also da gibt es viele Sachen, die man machen kann.

**[00:24:45]** Wenn man mal mit dem Thema Video rumspielen will, ist es dann,

**[00:24:49]** meine macht der schlauste Weg, sich so ein kostenloses Account

**[00:24:52]** einmal mal anzulegen bei einem von diesen Anbietern.

**[00:24:54]** Wobei man da auch schnell an seine Grenzen geht.

**[00:24:55]** Mit den kostenlosen, da kannst du jetzt nicht den Familienfilm mit rein.

**[00:24:59]** Nee, das kannst du nicht machen.

**[00:25:00]** Aber das kannst du ganz wenigstens mal ausprobieren,

**[00:25:01]** um so ein Gefühl dafür zu bekommen, wie das funktioniert.

**[00:25:04]** Machst du das mit diesen Netzeucreer und so weiter über die Oberflächen

**[00:25:07]** oder nutzt du Skills für Code Code und so?

**[00:25:10]** Also, Mischungen?

**[00:25:12]** Ich habe es eine Zeit lang über die Oberflächen gemacht.

**[00:25:16]** Aber seit einer Weile nutze ich eigentlich die MCP-Serve-Anbindung jetzt zum Beispiel von Craya.

**[00:25:21]** Die habe ich Claude zur Verfügung gestellt.

**[00:25:24]** Und wenn ich jetzt einen Film mache,

**[00:25:28]** dann habe ich jetzt einen Projektordner mir einfach in Claude angelegt, wo Claude weiß, dass ich da im Prinzip mit Craya zusammenarbeiten möchte,

**[00:25:33]** mache da in dem Projektordner einen neuen Chat pro neuen Film,

**[00:25:37]** geb dem ein Ordner jeweils frei auf meinem Rechner, in dem er dann gegebenenfalls Referenzbilder findet,

**[00:25:43]** ob das dann von meiner Mutter war oder von anderen Situationen, die er dann auslesen darf.

**[00:25:48]** Und Claude steuert dann Krea, ich gehe dann nur noch teilweise in Krea rein,

**[00:25:54]** weil es dann manchmal solche Sachen gibt wie exportieren in hoher Auflösung,

**[00:25:58]** das ist nicht über die MCP-Schnittstelle freigegeben, dann muss ich dann noch mal händisch was machen.

**[00:26:02]** Das heißt, Claude bereitest dir vor und jetzt nur für die Höhrenden,

**[00:26:06]** Du meinst jetzt nicht Claude Code, du meinst Claude Code.

**[00:26:09]** Ich meine Claude, frag mich mal gerade, ich benutze es einfach.

**[00:26:13]** Wir hatten jetzt vor kurzem eine Folge, ich weiß jetzt auch gar nicht mehr.

**[00:26:15]** Ich nehme einfach mein Claude Desktop Anwendung mittlerweile,

**[00:26:19]** wechsle da nicht mehr bewusst in Code oder Code oder irgendwas anderes ein,

**[00:26:23]** sondern starte aus meinem Projektordner einfach den Chat.

**[00:26:28]** Hast du noch einen Tipp vielleicht, und das würde mich auch persönlich interessieren,

**[00:26:33]** Wenn ich jetzt mehrere Videos mache, dann habe ich ja unter Umständen verschiedene Probleme,

**[00:26:38]** weil ich will ja nicht mehrere Videos machen, weil ich darauf stehe,

**[00:26:42]** aus lauter 15 Sekunden Einzelclips, sondern ich will ja ein Gesamtkunst.

**[00:26:45]** Und das Gesamtkunstwerk haben wir jetzt ja mitbekommen, okay, du kannst ja so ein Storyboard machen

**[00:26:50]** und dann die Bilder und du gibst ihm vielleicht während der 15, 30 Sekunden, die er da rendert pro Szene, was mit.

**[00:26:56]** Aber gibt es da auch Möglichkeiten, ich sage jetzt mal Motion Control besser zu steuern

**[00:27:00]** hinterhalb dieser Bilder und gibt es auch die Möglichkeit, ich sage mal, sein

**[00:27:06]** Gesamtkunstwerk zu wünschen. Weil wenn ich sage, okay, ich will jetzt keine

**[00:27:09]** Ahnung, ja, ich möchte 60 Sekunden aufnehmen zur Huldigung der

**[00:27:14]** Arbeitsleistung meines Teams. Ich mache hier diese Hanes-Bauerei und sowas, jetzt

**[00:27:19]** möchte ich so 60 Sekunden machen. Mal egal, ob ich da jetzt Bilder von den

**[00:27:22]** Leuten rein mache oder natürlich immer mit Zustimmung, ist klar, oder mit

**[00:27:26]** oder generierte Bilder, möchte ich ja unter Umständen so einen 60-Sekunden-Film haben.

**[00:27:30]** Und dann habe ich einerseits die Chance zu sagen, ich mache mir die Sequenzen.

**[00:27:35]** Also ein 60-Sekunden-Film ist mit 15, 30 Sekunden, also ihr versteht vielleicht ein bisschen,

**[00:27:40]** worauf ich heraus will. Wie kann ich dieses Gesamtkunstwerk noch besser machen,

**[00:27:45]** besser unterstützen? Hast du da noch ein paar Tipps?

**[00:27:47]** Natürlich. Dann lass uns so ein bisschen auf, also lass mich jetzt mal von meinem

**[00:27:53]** erzählen, der jetzt auch in so zwei, drei, vier Iterationen von verschiedenen Filmen,

**[00:27:58]** die ich in den letzten Wochen gemacht habe, gewachsen ist. Und ich springe jetzt

**[00:28:01]** einfach nur schon ans Ende und erzähle von paar Fails, die ich dann bei den

**[00:28:05]** Videos vorher hatte. Was ein guter Weg ist. Wir hatten ja vorhin schon mal so ein

**[00:28:08]** bisschen das Thema Scribbeln angegeben und ein bisschen das Thema

**[00:28:12]** Motion-Transfer angegeben und schauen, wieso Film-Macher, denn eigentlich

**[00:28:18]** ein Film-Macher, wenn ein Film-Macher...

**[00:28:19]** und Kleber. Nicht mehr ganz, aber... Der letzte Film, der im IMAX lief, ist auch egal.

**[00:28:27]** Ist auch egal. Dann... Also so ein Film, wenn der produziert wird. Da ist natürlich jemand,

**[00:28:33]** der ein Drehbuch schreibt. Da ist jemand, der sich die Charakterzüge der Charaktere ausdenkt.

**[00:28:40]** Da ist jemand, der sich dann ausdenkt, wie sehen denn diese Charaktere einzeln aus? Der

**[00:28:44]** dann erst mal diese Charaktere in allen möglichen Posen zum Beispiel sich überlegt,

**[00:28:49]** die könnten die agieren. So ein bisschen wie beim Spielen, wie hat der in der letzten Folge das Thema

**[00:28:53]** Spiele, wie sieht der Charakter aus? Genau. Und nach dem Motto, dass der Shitstorm kommt, wieso hat

**[00:28:57]** dieses Bild KI? Und genauso machst du es beim Film ja auch. Du überlegst diese ganzen Ebenen,

**[00:29:03]** überlegst dir auch die rote Linie durch den Film, also das Drehbuch ist ja da. Dann sagst,

**[00:29:10]** okay, hier sind so ein paar entscheidende Szenen, die ich vielleicht mir schon mal

**[00:29:13]** vorher auch visualisieren möchte. Das machst du dann mit dem Film. Dazu filmst du ja nicht

**[00:29:17]** sofort direkt und ruf die ganzen Schauspieler an und sagst, jetzt machen wir mal so ein Set und dann

**[00:29:20]** denkst du so, ui, das Set ist aber doof und wir bauen alles wieder ab, was wir eigentlich aufgebaut haben,

**[00:29:24]** das muss ganz anders aussehen. Ne, du arbeitest natürlich auch erst mal mit Stichzeichnungen,

**[00:29:29]** mit einfachen Scribbles, um das Thema zu visualisieren, zu sagen, okay, passt dieser

**[00:29:34]** dieser Flow, weil ich kann natürlich in so einer, wir sind ja immer sehr, sehr viel

**[00:29:38]** Text basiert momentan mit KIs unterwegs, aber ich kann natürlich jetzt in so einem langen

**[00:29:42]** Text, ich habe eine gewisse Vorstellung, wenn ich ein Buch lese, habe ich eine gewisse

**[00:29:47]** visuelle Vorstellung, wie das passiert. Wenn du das Buch liest, hast du eine leicht andere visuelle

**[00:29:52]** Vorstellung, was da in diesem Buch, wenn du das dann in deinem Kopf vorstellst, passieren wird.

**[00:29:55]** Deshalb ist es schlau, diese Sachen zu visualisieren, weil du magst jetzt in dem

**[00:30:00]** Fall die Video KI und ich bin Jens, der Regisseur. Das heißt, wenn wir uns da nicht über gewisse

**[00:30:05]** Key-Elemente, wie die Charaktere aussehen, geeinigt haben, indem wir uns beide dazu ein

**[00:30:11]** Bild gemacht haben, dann kann es hin zu abweichenden Ergebnissen führen. Das heißt,

**[00:30:17]** was ich jetzt über die drei, vier Iterationen, die ich da gemacht habe, gelernt habe, dass ich

**[00:30:21]** mit Claude zusammen zum Beispiel erst mal über die Story rede. Das heißt, ich beschreibe,

**[00:30:28]** was ich mache. Ein Teamfilm, ein Geburtstagsfilmchen, das Ende muss es sein, wichtig ist, dass das und

**[00:30:34]** das betont wird. Was auch immer. Da sollen dann noch mal alle Charaktere vorkommen. Herzlichen

**[00:30:39]** Glückwunsch sagen, was auch immer. Solche Sachen, die bespreche ich erst mal. Dann

**[00:30:43]** Dann lege ich mit Claude fest, welche Charaktere gibt es, wie werden die aussehen.

**[00:30:51]** Und da fängt dann Claude das erste Mal an, die Crea MCP-Schnitzel zu nutzen, weil er

**[00:30:55]** kann da einfach auf Nanobanana oder andere Bildgenerierungstools zugreifen und fängt

**[00:31:01]** mir dann an, zum Beispiel mal einen Charakter zu generieren oder auch erstes Skribbels

**[00:31:06]** einer Szene zu generieren oder ich lasse ihm, weil ich einen gewissen Stil haben

**[00:31:10]** möchte, eine Weihnachtslandschaft oder irgendwas anderes, lasse ihn schon mal ein Bild rendern,

**[00:31:15]** das dann ungefähr den Stil beschreiben würde. Das ist also so eine kleine Diskussion über

**[00:31:19]** drei, vier, fünf Prombs am Anfang, die ich führe, um den groben Stil des Videos

**[00:31:24]** festzulegen. Dann gehe ich weiter und sage, okay, jetzt scribble mir mal die fünf, sechs,

**[00:31:31]** sieben Einzelzene, auf die wir uns jetzt geeinigt haben, und gib mir da schon

**[00:31:35]** mal ein Bild, für das ich so ein erstes Storyboard habe. Da auch wieder ein kleiner

**[00:31:38]** Ich sag ihm dann, gib mir nicht sechs oder sieben einzelne Bilder, sondern sag, pack mir

**[00:31:42]** das alles auf ein einziges Image, weil dann spare ich auch wieder ein bisschen Tokens

**[00:31:45]** und ein paar Dateien, dass ich zu viele Dateien rumfliegen habe, sodass er ja quasi mehrere

**[00:31:50]** Bilder einfach in einem Bild generiert, dann habe ich dann so mein Storyboard langsam,

**[00:31:55]** wo einzelne Szenen dann beschrieben sind, mit Namen auch der Szenen, das ist wichtig.

**[00:32:00]** Szenen nicht beschrieben sind in Form von Text und Szenen beschrieben sind in Form

**[00:32:03]** von Visualisierung.

**[00:32:04]** Genau so. Und dann hat er aber auch zeitgleich, fängt Claude bei mir dann an im Prinzip ein, das Drehbuch weiter auszuarbeiten, zu den Zähnen passend, zu den Zähnennummern passend, eben auch eine textliche Beschreibung zu machen und auch zu beschreiben, weil jetzt in dem Fall mal ein Sprecher vielleicht eine Geschichte aus dem Off dazu erzählt zu den Bildern, eben auch schon den Text für die einzelnen Zähnen zu beschreiben, die ein Sprecher sprechen müsste, weil das war eine Anforderung war. Ich wollte einen Sprecher zum Beispiel haben.

**[00:32:29]** Da kann ich den Claude mit dem, so wie Claude das gerade macht, mit der Artifacts kann ich sehr, sehr schön dann auch die einzelnen Szenen direkt kommentieren muss.

**[00:32:36]** Also nicht immer sagen, du hast da oben was gesagt, copy und paste, sondern ich kann den Claude selber reingehen und an der Stelle, wo es ist, im Prinzip einen Kommentar hinterlassen sagen,

**[00:32:43]** wie an dieser Stelle das hast du falsch interpretiert, das ist nicht nicht x oder da müsste ein Charakter y vorkommen und das und das sagen.

**[00:32:49]** Damit wissen wir, dass Jens nicht auf der Kommandozeile umherläuft, weil da geht das nicht.

**[00:32:53]** Genau. So, dann habe ich, oder wenn wir noch so weit sind, haben wir die 10, das Storybook, der Text ist klar.

**[00:33:03]** Dann habe ich jetzt in dem letzten Fall zum Beispiel, weil ich über Creo auf 11Labs zugreifen kann,

**[00:33:08]** da ist eben auch 11Labs angebunden und das bedeutet, ich kann da auch Stimmen erzeugen.

**[00:33:12]** Das kann dann Claude auch wieder über die MCP-Schnittstelle machen, hat also schon mal die ersten Sachen eingesprochen,

**[00:33:18]** weil das manchmal das Thema, auch gerade wenn man deutsche Texte machen möchte, wenn man coole Sprecher nimmt,

**[00:33:22]** die kommen dann aus dem englischen Bereich raus, die Stimmlagen oder sowas, die haben

**[00:33:25]** dann manchmal eben auch ein Thema mit deutschen Namen, da muss man so ein bisschen reinhören,

**[00:33:28]** dann höre ich mir halt schon mal, dass die, also Kreator generiert dann auch erst mal

**[00:33:34]** die ganzen Sprechertexte dazu. Dann habe ich da schon mal die Texte, kann die schon

**[00:33:37]** mal freigeben, also geh so Step für Step den Prozess einer Videoproduktion durch.

**[00:33:42]** Und dann ist der Moment erreicht, wenn ich damit schon mal zufrieden bin, dass

**[00:33:45]** ich sage, okay, jetzt, und da habe ich es mal wieder vor kurzem wieder falsch

**[00:33:49]** gemacht, da habe ich den Weg, und das werde ich gleich gleich auch noch verbessert,

**[00:33:51]** jetzt rennen mir mal diese einzelnen 15 Sekunden Clips aufgrund der Bilder, die wir

**[00:33:56]** generiert haben, auf dieser 10 Bilder, die wir generiert haben. Dabei kam

**[00:33:59]** ehrlicherweise dann wieder... Das heißt, dieses Skrippels hatte dann

**[00:34:02]** ein echtes Bild, also in das Format, wie du es hattest,

**[00:34:06]** fotorealistisch, künstlerisch, illustrativ, was auch immer überführt.

**[00:34:09]** Genau. Und hat das dann im Prinzip da jetzt in der Video-Königungskai dann in

**[00:34:12]** Craya gegeben und sagt, mach jetzt aus diesem Endskrippel, dem Anfangskrippel im

**[00:34:16]** Storyboard, mach da einfach diese 10er. Aber diese Bilder hast du ja noch nicht noch mal

**[00:34:19]** gesehen. Genau, ich habe dann schon nochmal gesagt, jetzt renn da mal von den 10 Szenen,

**[00:34:27]** die wir da insgesamt besprochen haben, renn da die jetzt auch nochmal in dem Stil, wie wir das

**[00:34:30]** haben wollen, damit ich auch sehen konnte, passt das. Dann habe ich gesagt, okay, mach einfach

**[00:34:35]** diese Videos. Da ist mir bei den Videos dann aufgefallen, da waren dann manche Bewegungen,

**[00:34:39]** da ging es dann einmal, musste man so einen Berg hochgehen, dann lief dann die eine Truppe

**[00:34:42]** den Berg runter, die andere hoch. Da waren dann so kleine Fehler, die die KI mal macht,

**[00:34:47]** wenn nicht alles ausreichend beschrieben ist. Auf der anderen Seite hat sie sehr schöne

**[00:34:51]** Kamerafahrten teilweise gemacht, also echt überraschend gute, wo man nichts dran machen

**[00:34:55]** müsste. Das ist so, wie wenn du sagst, du lässt ihm ein Software bauen und fragst ihn danach,

**[00:35:01]** ah du, warte mal, wir haben so ein Multi-User-Thema und er sagt, habe ich das schon gebaut.

**[00:35:04]** Was langweilst du mich? Was langweilst du mich? Er zieht mich weiter und macht Filme.

**[00:35:10]** Ja, ja. Und dann habe ich im Prinzip ein weiteres Mittel genutzt, auch aus der

**[00:35:16]** Filmbranche. Was sie nachher in solchen Fällen, damit man im Prinzip in diesen Clips, auch jeder

**[00:35:21]** weiß Bescheid, was passiert, der Kameramann Bescheid, weiß welche Kamerafahrten er machen soll,

**[00:35:25]** das kann ich natürlich alles textlich beschreiben. Nein, ich habe dann jetzt aber in diesem Fall

**[00:35:29]** wieder das Mittel der Visualisierung genutzt und von Claude quasi ein Motion Storyboard für die

**[00:35:37]** einzelnen Szenen erstellen lassen, wo halt dann mit so, müsst ihr euch das vorstellen,

**[00:35:41]** dann sind dann vier, fünf oder sechs Bilder nochmal auf einem Bild drauf, wo beschrieben worden

**[00:35:45]** ist, der Roboter klettert über den Stuhl, diese Gruppe von Menschen geht den Berg hoch,

**[00:35:53]** da ist dann halt so ein Pfeil daneben, der dann anzeigt, dass da eine Bewegung von den

**[00:35:57]** Menschen in die Richtung ist. Dann sind so ein paar Anweisungen, wo die Kamera langschwenken

**[00:36:01]** soll, das ist alles in diesen Scribbles hinterlegt. Das musst du ihm aber dann sagen,

**[00:36:04]** dass das Anweisungen sind, sonst wird er wahrscheinlich die Pfeile malen, oder?

**[00:36:08]** Das macht er schon. Das macht er gut. Die Dinge sind einfach zu starr, oder?

**[00:36:11]** Gemäß Kapazi erzähle ich so viel und dann kann ich einfach machen.

**[00:36:14]** Genau, Claude macht das dann schon gut.

**[00:36:15]** Naja, also der weiß dann so ein bisschen die Dramatik.

**[00:36:18]** Ich habe dann tatsächlich manchmal so eine kleine Kamerafahrt vorgegeben und habe dann,

**[00:36:22]** weil ich nicht viel Zeit hatte, habe ich dann den Trick angewendet zu sagen,

**[00:36:25]** und jetzt für die Übergänge, überleg dir ähnliche Kameraübergänge, wie ich das gerade gemacht habe.

**[00:36:30]** Und dann macht er das einfach sehr, sehr gut.

**[00:36:32]** Das heißt, Claude bereitet all diese Sachen mit Hilfe vom Creator eigentlich auf.

**[00:36:36]** Da gibt es dann, wenn wir zusammenfassen, gibt es ein Storyboard, es gibt das Drehbuch,

**[00:36:40]** das Drehbuch, es gibt die Texte von den Sprechern schon eingesprochen, es gibt die Motion-Beschreibung

**[00:36:46]** für diese einzelnen Szenen als schwarz-weiß kribbelt, so wie ihr das dann auch vielleicht

**[00:36:50]** mal gesehen habt in unserer, wenn ihr mal so eine Produktion von so einem Film gesehen

**[00:36:53]** habt, wie so ein Film produziert wird, die dann an den Wänden dann früher gehangen

**[00:36:56]** hat.

**[00:36:57]** Vielleicht machen wir das auf unserer Kappe.

**[00:36:58]** Können wir auch machen.

**[00:36:59]** Und all diese Sachen sind im Prinzip dann hinterher, wenn man so mag, die Prompt-Vorgabe

**[00:37:06]** für die Videos.

**[00:37:07]** Da geht Kreer dann hin und nutzt jetzt im Prinzip dieses Motion Studio.

**[00:37:12]** Welche Teile er da noch nutzt, weiß ich jetzt gar nicht so ganz genau, weil ich

**[00:37:17]** dann nämlich irgendwann gesagt habe, ok jetzt hast du alles, jetzt muss ich weg zum

**[00:37:19]** Training, hab jetzt keine Zeit mehr, mach bitte fertig. Und es war so, dass ich

**[00:37:25]** dann nach dem Training, aber dann glaube ich nicht vorher fertig, aber nach dem

**[00:37:28]** Training dann wieder reingeguckt habe, es mir angeguckt habe und ich muss sagen,

**[00:37:33]** Ich war bei dem letzten Film, den ich gemacht habe, wirklich selber echt geflasht davon,

**[00:37:40]** weil das war ein siebenminütiger Film, den ich da zusammengeschnitten hatte,

**[00:37:44]** mit Hintergrundmusik, Vertonung und da waren natürlich so paar kleine EI-Slop-Geschichten.

**[00:37:53]** Da geht mal eine Person durch ein Haus oder eine Schaufel taucht man noch mal auf an einer

**[00:37:57]** Stelle, wo sie vorher nicht war. Da sind so Kleinigkeiten drin, wo du sagst,

**[00:37:59]** um es jetzt richtig professionell professionell zu machen, musst du da nochmal Arbeit reinstecken.

**[00:38:03]** Aber für diesen Zweck, den ich hatte, war das ein beeindruckendes One-Shot-Video in dem Moment

**[00:38:09]** dann hinterher nur noch, wo ich dann gesagt habe, füge jetzt einfach alles zusammen,

**[00:38:12]** der schneit mir alles zusammen und ich konnte das so nehmen und runterladen. Ich habe dann

**[00:38:16]** natürlich trotzdem nochmal anderthalb Stunden so ein bisschen nachgearbeitet.

**[00:38:18]** Ja, lass den Daddy nochmal ran.

**[00:38:20]** Ja, aber auch nur so ein bisschen mit ihm gepomptet, mich jetzt nachgearbeitet zu müssen.

**[00:38:23]** Schön, ich texte irgendwas und gucke mir immer ein paar Sachen an. Aber es ist

**[00:38:27]** tatsächlich so, dass du sagen musst, so eine Kompletterstellung von so einem

**[00:38:31]** zehnminütigen Animationsfilm in diesem Fall hat mich jetzt bei der letzten

**[00:38:34]** Interaktion, wo ich das gemacht habe, dann, wenn du das zusammenzählen würdest,

**[00:38:38]** zweieinhalb Stunden meiner Zeit gekostet. Ja und das ist einfach...

**[00:38:41]** Tokenwert? Tokenwert ist ja immer das Ding, mit dem die Tokenwerte manchmal

**[00:38:46]** unterschiedlich berechnet sind. Alle Angaben sind übrigens nur ganz grob.

**[00:38:49]** Ich würde jetzt so bei, kann ich jetzt sagen, bei Crayer hat mich das, dieser

**[00:38:53]** zehnminütige Clip hat mich ungefähr 60 Euro gekostet.

**[00:38:55]** Das steht ja in gar keinem Verhältnis wahrscheinlich zu dem, was du sonst auch noch von uns zeigst.

**[00:39:00]** Das kannst du sonst ja nicht, auf einer Zeit alleine nicht.

**[00:39:03]** Und aber auch, wichtig, dadurch, dass ich diese Tricks gemacht habe.

**[00:39:07]** Vor ein paar Wochen habe ich ein anderes Video gemacht.

**[00:39:09]** Das hat mir 200 Euro gekostet.

**[00:39:11]** Weil ich da nicht diese Tricks mit dem Storybook und sowas gemacht habe.

**[00:39:15]** Sondern da habe ich mir dann immer direkt so den Clip rendern lassen.

**[00:39:19]** Ich weiß ja, was ich will.

**[00:39:21]** Genau. Und dann habe ich den Clip gesehen, aber das geht nicht.

**[00:39:23]** Clip nochmal neu. Also ich habe sehr, sehr viele Videoclips damals produziert, die

**[00:39:28]** natürlich wahnsinnig viele Tokens gekostet haben. Diesmal war der Workflow

**[00:39:32]** schon viel optimierter, weil ich gesagt habe, gib mir erst mal diese Scribbles,

**[00:39:35]** gib mir erst mal diese Motion, weil ich weiß ja, das Video, weil ich ihm den

**[00:39:39]** Stil schon besprochen hatte mit ihm, das wird hinterher gut werden, wenn er das

**[00:39:41]** macht. Ich musste nicht mehr mehrmals ein Video angucken, um zu beurteilen,

**[00:39:44]** dass es ein gutes Ergebnis, sondern ich habe das tatsächlich eher so auf

**[00:39:47]** der konzeptionellen Ebene erst mit Claude und Crea zusammen gemacht,

**[00:39:50]** und ist dann hinterher quasi aus dem konzeptionellen Text, Schrift, Motion, Beschreibung, Charakter,

**[00:39:57]** Charakter schon mal gesehen, ein Bild von allen Charakteren gemacht, damit man die ganzen Charaktere

**[00:40:01]** auch mal nebeneinander sieht und dann dann als Gesamtpaket das an die Videokais quasi erst zu

**[00:40:06]** übergeben. Ich finde es schön, dass wir am Schluss, ich sage erst mal, wie so eine Anleitung

**[00:40:10]** haben, ja, also der Anfang war die Herleitung, am Schluss war die Anleitung, aber ich habe noch

**[00:40:15]** drei Fragen zum Schluss. Ja, ich hoffe, wir fallen alle drei Fragen ein, ansonsten... Machst du nur zwei oder vier?

**[00:40:20]** Ich mache schon zwei, oder? Ja, genau. Das eine ist, das heißt, dadurch, dass du mit dem Projektordner gearbeitet hast, kannst du ein paar Szenen neu erinnern lassen?

**[00:40:27]** Ist das ein Ja? Also der Projektordner ist im Prinzip für mich eigentlich nur jetzt in Claude.

**[00:40:34]** Der Projektordner in Claude ist für mich einfach dieses, da kann ich das schon gar nicht mehr sagen, ist das jetzt dann über das Memory oder Skill,

**[00:40:41]** ist für mich der Ort, wo ich das Gefühl habe, Claude versteht mich jetzt gerade am besten, wenn ich Videos genieße.

**[00:40:45]** Ich meinte, wenn du sagst, okay, keine Ahnung, hier ist ein Männlein an der Tür festgefroren,

**[00:40:49]** mache ich dann diese Szene neu und dann weiß er, ja, ich hab hier alles, ich hab die ganzen

**[00:40:53]** Stüffel, ich hab den ganzen Schneegschnack.

**[00:40:55]** Genau, er weiß das über den Namen, er kann das über den Namen zuweisen, weil er weiß

**[00:40:59]** dann selber, wie die Images auch heißen, und versucht dann manchmal eben auch die Images

**[00:41:02]** dann auch schon vernünftig zu benennen, aus Kräher raus und sowas, das hat er mir.

**[00:41:05]** Weil die lagen jetzt zum Beispiel, die haben man nicht runtergeladen, die lagen

**[00:41:08]** dann weiterhin quasi in Kräher, manche von den Sachen kann man sich angucken,

**[00:41:11]** manche sagt auch, die sieht er erstmal nicht, weil die dann noch in Kräher liegen

**[00:41:14]** und der Kreator das nicht freigibt, dann musst du im Prinzip manchmal hingehen und sagen okay,

**[00:41:17]** hier ist zum Beispiel dieses Kribbel, das sieht gut aus, sondern paces einmal in den Chat rein und

**[00:41:22]** dann hat er das im Prinzip auch. Dann hast du gesagt, mit MCP kannst du nicht hoch auflösen,

**[00:41:26]** das heißt du lädst das dann von Hand runter und wer setzt das dann zusammen? Also ich war in

**[00:41:31]** dem Moment faul, ich habe dann hinterher doch eine Version genommen, die dann noch

**[00:41:34]** ausreichend auflösend war, das war jetzt nicht perfekt, das wäre jetzt nicht für ein

**[00:41:40]** riesiges Beamer-Ding oder sowas gut gewesen. Ja, man hätte das jetzt im Prinzip,

**[00:41:44]** Cloud hat mir erst vorgeschlagen, du musst das dann selber in QuickTime einfach zusammenziehen

**[00:41:49]** oder in anderen Dingen, also das ist dann nicht das Schwierige. Dann kann man dann so drei,

**[00:41:52]** vier Snippets dann irgendwie exportieren, würde die dann einfach hintereinander legen.

**[00:41:56]** Da kommen dann diese Themen dazu, da muss Cloud natürlich dran denken und das macht er dann

**[00:42:00]** dann auch, dass er die übertan, der überlegt sich dann Schnittpunkte, wo sowohl Musik als

**[00:42:06]** auch Sprecher und Schnitt zusammenfassen. Das wäre das nächste. Das macht er dann, das macht er für sich.

**[00:42:13]** Er hatte jetzt unter anderem auch, weil es waren manchmal so leichte Stockmomente mal drin, dass er mal

**[00:42:17]** so ein Standbild hatte oder so was in der Videogenerierung. Das habe ich Claude mitgeteilt und Claude hat sich

**[00:42:22]** irgendeine Art Code Tool gebaut, um dann diese Videos zu überprüfen, ob da irgendwelche

**[00:42:27]** Veränderungen von einem Bild zu dem anderen nicht gegeben sind. Also daraus erschließt er dann,

**[00:42:33]** Hier muss irgendwie ein Standbild sein, das nicht normal ist.

**[00:42:36]** Ich gehöre ja zu der Fraktion der Apple-Freunde.

**[00:42:41]** Und dazu gehört, dass ich sehr gerne deren Hardware benutze, sehr gerne deren Software benutze.

**[00:42:45]** Und irgendwann habe ich mich mal hingesetzt und habe Final Cut geschoppt,

**[00:42:48]** als es nicht Abo war, sondern Festpreis.

**[00:42:51]** Und dann hattest du so eine nicht ganz günstige Videoschnittsoftware.

**[00:42:53]** Aber ich habe die aufgemacht und wieder zugemacht.

**[00:42:55]** Das wäre viel zu kompliziert.

**[00:42:57]** Und warum erzähle ich das?

**[00:42:59]** Weil diese Geschichte hier von wegen Videos zusammenschneiden,

**[00:43:01]** hab ich halt mit Final Cut gemacht, nicht ich, sondern Claude mit Computerjus.

**[00:43:08]** Ja, dem hab ich nämlich mal gesagt gehabt für ein Projekt von mir, hier sind die ganzen Sachen,

**[00:43:12]** guck's dir an, ich hätt gern Tonspur, Videospur, Schnick Schnack Schnuck Spur,

**[00:43:15]** guck's dir an, mach das so, dass die Übergänge und überhaupt und manche

**[00:43:20]** hatten am Schluss noch so einen kleinen Bildfehler bei Start Stop Bild, da hatten die

**[00:43:23]** irgendwie dann doch noch mal einen 3 Millisekunden weiter gedreht und hast

**[00:43:26]** gesehen wie ein Zocken in der Hand oder irgendwas. Und das hat er

**[00:43:29]** tatsächlich gefunden und hat dann in Final Cut über Computer-Use, das heißt,

**[00:43:33]** wir haben letztes Mal gelernt, Computer-Use, was heißt denn das? Ja, Computer-Use

**[00:43:37]** heißt, du hast weiterhin Tastatur und Maus, aber die KI guckt sich den Bildschirm an,

**[00:43:42]** die KI stört die Maus, rechts klick, links klick und die KI stört die Tastatur und bedient

**[00:43:46]** quasi dein Rechner. Sie ist vielleicht nicht so schnell wie du, stand heute, aber ziemlich

**[00:43:51]** zielsicher. Das ist halt faszinierend, wenn das noch miteinander kombiniert. Das wäre jetzt

**[00:43:55]** auch noch eine Möglichkeit gewesen. Im Moment hat Claude auch tatsächlich

**[00:43:57]** vorgeschlagen, dass er das auch selber durchführen könnte auf dem Rechner. Ich habe es jetzt aber

**[00:44:01]** sein lassen, weil das war jetzt in dem Fall nicht nötig, aber so könnte man dann auch

**[00:44:03]** weiterarbeiten, dass man sagt, okay, diese Video-Generierungstools lassen jetzt dann

**[00:44:09]** im Prinzip nur eine gewisse Frame-Rate zu, eine gewisse Auflösung zu für eine gewisse

**[00:44:13]** Sekundenanzahl. Da muss man halt sehen, dass man im Prinzip vielleicht das runterlädt

**[00:44:17]** und dann auf seinem eigenen Rechner einfach noch zusammenschneidet entweder Hände selber

**[00:44:21]** mit den Tools deiner Wahl oder im Prinzip, wie du es beschrieben hast, mit der KI,

**[00:44:24]** einfach machen. Ich glaube, wir haben unseren Zuhörenden ein paar Sachen mitgegeben.

**[00:44:31]** Ihr habt ein paar Tools gehört von Krea, KeyAI, Xfield, Kenda. Ihr habt gehört, dass das mit

**[00:44:39]** Promts geht im Terminal, aber auch in Anwendungen. Ihr habt gehört, dass man aufpassen

**[00:44:46]** sollte, wofür man es verwendet. Das ist aber bei Software und Video identisch. Macht nichts

**[00:44:52]** ohne die Einverständniserklärung der Leute, macht nichts, was euch in juristische Herausforderungen

**[00:44:58]** bringt.

**[00:44:59]** Aber mit all diesen Regeln und Vorsätzen kann man damit Dinge bauen, die ich ohne KI

**[00:45:07]** niemals hätte hinbekommen, die wahrscheinlich viele von euch, ich möchte niemanden die

**[00:45:11]** Professur absprechen, ich möchte auch nicht sagen, dass man diese Professur nicht braucht,

**[00:45:16]** aber ich möchte schon sagen, man hat halt die Möglichkeit, damit Dinge zu tun, die

**[00:45:20]** vorher nicht möglich waren. Und wenn es hilft, anderen Menschen ein Lächeln aufs Gesicht zu

**[00:45:25]** zaubern, wenn es hilft, die Leistung von Menschen anzuerkennen, wenn es hilft, für den passenden

**[00:45:31]** Moment, für die emotionale Unterstützung des Momentes einen Beitrag zu leisten im privaten

**[00:45:37]** Umfeld jetzt, dann sind das Dinge, wo ich sage, also ganz ehrlich, 60 Euro rein investiert in etwas

**[00:45:43]** Handgemachtes, weil es handgeprompt von dir überlegt, sind wir auch wieder bei unserer

**[00:45:48]** letzten Folge uns der Kollege gesagt hat, er hat sich ein Buch schreiben lassen von KI anhand seiner

**[00:45:53]** Ausschmückung von Charakteren, Story und so weiter. Dann ist das, wie ich finde, nichts Verwerfliches.

**[00:46:00]** Von der Seite her, ich würde schon mal teasern auf die nächste Folge. In der nächsten Folge wollen

**[00:46:05]** wir euch nämlich so ein bisschen was darüber erzählen, dass wenn ihr tolle Geschenke zu

**[00:46:09]** Weihnachten bekommen habt, die unter Umständen nicht so funktionieren, wie ihr sie gerne hättet,

**[00:46:12]** oder ihr habt vielleicht vor ganz vielen Jahren was zu Weihnachten geschenkt bekommen,

**[00:46:16]** das heute nicht mehr funktioniert, weil es nicht mehr unterstützt wird oder sonst was.

**[00:46:19]** Und damit cooles machen kann.

**[00:46:20]** Vielleicht könnt ihr Teasern schon folgen, das liegt einfach da dran.

**[00:46:23]** Wir haben uns in diesem besagten Raum, von dem ich eben sprach, auch in Physik getroffen.

**[00:46:27]** Wir sehen uns gerade und nehmen die nächste Folge auch schon mal auf,

**[00:46:30]** damit ihr gut versorgt habt über die Weihnachtsbeiträge.

**[00:46:33]** Jens, willst du noch was zum Messen geben?

**[00:46:34]** Sonst würde ich jetzt in die Abmoderation überleiten.

**[00:46:37]** Ihr habt es nicht gesehen, nicht nur weil es kein YouTube-Podcast ist,

**[00:46:40]** sondern weil ihr nicht mit Jens im Raume steht.

**[00:46:42]** Jens hat den Kopf geschüttelt.

**[00:46:44]** Von der Seite, Jens, danke für die Einblicke in die Videogenerierung.

**[00:46:46]** Gerne.

**[00:46:47]** Ich muss ein bisschen was von dem Konzept auch noch am Wochenende ausprobieren.

**[00:46:51]** Ich hoffe, es hat euch gefallen, hat euch Spaß gemacht.

**[00:46:54]** Ich bin auch sehr gespannt, wie der Ton ist,

**[00:46:56]** wenn wir im selben Raum mit neuen Mikrofonen aufnehmen.

**[00:46:58]** Aber das merken wir leider im Nachgang.

**[00:47:00]** Wenn euch die Folge gefallen hat, dann lasst ein Stern.

**[00:47:02]** Wenn euch die Folge, also gerne auch mehr als ein, ja.

**[00:47:04]** Wenn man sich fünf Sterne, ich wäre für fünf, falls das möglich ist.

**[00:47:08]** Falls ihr die Folge über den Webplayer hört, schaut euch doch mal um.

**[00:47:11]** Es gibt, von Spotify, Overcast, wie die ganzen Dinge alle heißen,

**[00:47:16]** haben wir verschiedenste Supporte von Haus aus,

**[00:47:19]** beziehungsweise da kann man auch den RSS-Kanal drin abonnieren.

**[00:47:22]** Auf YouTube haben wir auch einen Kanal.

**[00:47:24]** Und ja, sagt euren Freunden, Freundinnen, Bekannten, Kollegen Bescheid.

**[00:47:29]** Wenn ihr den Podcast nicht mögt, dann sagt den Bescheid,

**[00:47:31]** die ihr nicht mögt, wie auch immer.

**[00:47:33]** Helft uns dabei, bekannter zu werden, dass uns Bild- und Videokai verweigert,

**[00:47:38]** uns in unsere eigenen Videos zu rennen.

**[00:47:39]** Und damit sage ich Tschüss, bis zum nächsten Mal.

**[00:47:42]** Ciao Jens.

**[00:47:42]** Ciao, Mark.

**[00:48:09]** Zum Schmunzeln und vor allem zum Mitreden.
