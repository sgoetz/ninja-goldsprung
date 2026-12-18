# Ninja-Goldsprung

Nicos Browserspiel: Ein Lego-Ninja läuft durch eine Pixel-Welt im Ninjago-Stil und springt im Salto über goldene, stinkende Kackhaufen. Jeder übersprungene Haufen zählt einen Punkt, das Spiel wird dabei immer schneller. Der Ninja wechselt mit den Punkten seine Farbe: weiß, ab 20 schwarz, ab 40 rot, ab 60 blau, ab 80 grün. Ab 50 Punkten kommt eine zweite Ebene aus unterbrochenen Dächern dazu, über der Schlangen fliegen. Dann bekommt der Ninja ein Schwert und das Spiel wird erst wieder langsamer. Ab 100 Punkten wird es Nacht und gruselig, die Musik wird dunkel, die Schlangen werden rot und größer, die Dächer immer kürzer, der Drache dunkelgrün, und die Farben beginnen von vorne, jetzt als Meister mit goldener Rüstung und zwei Schwertern. Ab 150 Punkten fliegen manche Schlangen auch knapp über dem Boden. Ab 200 Punkten geht es in die Lava-Welt. Wer reintritt oder eine Schlange berührt, ohne sie vorher zu zerhauen, verliert ein Leben. Das gilt auch, wenn man zu hoch springt und der goldene Drache zubeißt. Man hat drei Leben. Wer fünf Schlangen zerhaut, bekommt ein Schutzschild, das einen Treffer abfängt. Nach einem Treffer geht es mit 20 Punkten weniger weiter, nach dem dritten beginnt das Spiel wieder bei 0. Wer mit seinem besten Stand in die Top 5 kommt, trägt seinen Namen ein; die Liste erscheint am Ende.

Alles steckt in einer Datei: `ninja-sprung.html` (CSS, HTML und JavaScript, gezeichnet auf einem `<canvas>`). Es gibt keinen Build, keine Pakete, keine Bild- oder Tondateien. Musik und Rufe erzeugt der Browser live (Web Audio). Nur die Schriften Bungee und Nunito kommen von Google Fonts; offline greifen Ersatzschriften.

## Starten

`ninja-sprung.html` im Browser öffnen, zum Beispiel mit `open ninja-sprung.html`. Nach einer Änderung die Seite neu laden.

Steuerung: Leertaste, Pfeil hoch oder Antippen. Lange drücken springt höher, im Sprung nochmal drücken noch höher (Doppelsprung, einmal pro Sprung). Pfeil rechts schlägt ab 50 Punkten mit dem Schwert, Pfeil runter geht durchs Dach nach unten. Auf Handys spielt man quer im Vollbild: links tippen springt, ab 50 Punkten rechts oben Schwert und rechts unten runter. `M` oder der Knopf oben schaltet den Ton an und aus.

## Regeln für Änderungen

- Es ist Nicos Spiel. Ninja, Salto, goldene Haufen, Gestank und der Spruch „Igitt! Reingetreten!“ bleiben, solange Nico nichts anderes möchte.
- Bei einer Datei ohne Build und ohne Bibliotheken bleiben. Neue Figuren und Hindernisse werden wie die vorhandenen mit Canvas-Befehlen gezeichnet.
- Alle Texte im Spiel sind deutsch, kurz und lustig. Namen im Code sind englisch.
- Kleine Änderungen machen, die man sofort ausprobieren kann, und in einfachen Worten erklären, was sich im Spiel ändert.
- `BEST_KEY` und `TOP_KEY` nicht umbenennen, sonst sind Rekord und Top 5 weg.
- Die fünf Anzugfarben und ihre Reihenfolge hat sich Nico ausgesucht.
- Alles im Spielfeld ist Pixel-Art, auch Figuren und Teilchen. Keine glatten Kreise oder Kurven einbauen. Nur die Schrift in den Bannern ist glatt.
- Der Ninja ist von der Seite zu sehen und schaut nach rechts. Von vorne sah er beim Laufen komisch aus.
- Keinen Stimmrekorder ins Spiel einbauen.
- Kurzer Sprung: leises Plop. Langer Sprung: leises Zischen. Doppelsprung: Zischen wie beim Schwerthieb. Beim Springen ruft der Ninja gar nichts. Nico hat „huhaa“ und „Ni-HA!“ ausprobiert und wollte am Ende keinen Ruf.
- Der Ninja ruft beim Reintreten „iiiiiiii“ und bei einer Schlange „au“. Der Drache ruft beim Beißen „garrrr“. Das hat sich Nico so gewünscht.

## Aufbau des Codes

`frame()` läuft bei jedem Bild und ruft erst `update(dt)` und dann `draw()` auf. `dt` ist die vergangene Zeit in Sekunden, höchstens 0,033. Jede Bewegung muss mit `dt` multipliziert werden, sonst läuft das Spiel je nach Bildschirm unterschiedlich schnell.

- **Zustand:** Alles, was pro Runde neu beginnt, liegt in `state` und wird in `reset()` angelegt. `state.mode` ist `ready`, `run` oder `over`. `over` heißt nur „getroffen“: Sind noch `state.lives` übrig, macht `press()` mit `reset(nextLife())` weiter, sonst beginnt ein neues Spiel. Was ein Leben überdauern soll, muss in `nextLife()` stehen.
- **Koordinaten:** Das Spielfeld ist immer 800 × 320 groß (`W`, `H`), egal wie groß es angezeigt wird. `y` wächst nach unten, der Boden liegt bei `GROUND` = 272.
- **Ninja:** Er bleibt bei `x` = 120, die Welt bewegt sich. Sein Nullpunkt liegt zwischen den Füßen, gedreht wird um `FIG_CENTER`.
- **Ninja zeichnen:** `ninjaPose()` legt Beine, Arme und Klingen fest. Arme und Klingen sind Winkel (0 = nach vorne, `DOWN` = nach unten). Jedes Bein hat Oberschenkel, Knie und Unterschenkel: `leg(swing, knee)`, `swing` größer = weiter nach vorne, `knee` größer = stärker eingeknickt. `runLeg()` macht den Laufschritt, `bodyBob()` lässt den Körper mitwippen, damit der Standfuß am Boden bleibt. Nach einem Treffer steht er aufrecht und wird nicht gedreht, weil schräg gedrehte Pixel-Art zerrupft aussieht. Nach dem Reintreten (`state.dirtyFoot`) ist sein vorderer Stiefel golden. `paintNinja()` malt ihn auf ein kleines Bild, `drawNinja()` dreht es in Schritten von `TURN_STEP`, legt einen Umriss darum und vergrößert es. Die Koordinaten sind Figuren-Pixel (`CP` = 3 Punkte) ab der Körpermitte; die Füße liegen bei 12.
- **Hindernisse:** `spawnPoop()` erzeugt sie, `drawPoop()` und `drawStink()` zeichnen sie (das Bild steht als Text in `POOP_ART`), `hits()` prüft den Zusammenstoß.
- **Ton:** `createSound()` enthält alles. `startMusic()` läuft beim Start einer Runde, `stopMusic()` und `iiih()` bei `gameOver()`, `swish()` auch beim Doppelsprung in `press()`. Plop oder Zischen entscheidet sich erst nach dem Absprung: `release()` vor `LONG_PRESS` gibt `plop()`, sonst ruft `update()` `swish()` auf.
- **Musik:** `sound.tick()` plant bei jedem Bild die nächsten Noten, `playStep()` entscheidet, welches Instrument wann spielt. Ab `NIGHT_FROM` spielt stattdessen `playDarkStep()` die dunkle Musik (`DARK_CHORDS`, `DARK_MELODY`, `DARK_DRUMS`, Glocke `bell()`), ab `LAVA_FROM` `playLavaStep()` die Lava-Musik (`LAVA_CHORDS`, `LAVA_MELODY`, `LAVA_DRUMS`, Kriegstrommel `warDrum()`, Grollen). Welche läuft, sagt `world` in `tick()`. Ein Takt hat 16 Schritte. Nach und nach kommen Instrumente dazu, und die Musik wird mit dem Spieltempo schneller.
- **Stimme:** `shout()` formt aus einem Summton und Rauschen Vokale. Jeder Ruf ist eine Liste von Zeitpunkten mit Tonhöhe und Klangfarbe.
- **Hintergrund:** `makeLayer()` malt jede Ebene einmal am Anfang als kleines Bild. `drawTiled()` zeigt sie `PX`-fach vergrößert und nahtlos wiederholt. Ebenen: `skyLayer`, `mountainLayer`, `templeLayer`, `groundLayer`; ferne Ebenen laufen langsamer. Koordinaten darin sind Pixel-Kästchen (200 × 68 für den Himmel), nicht Spielfeld-Punkte.
- **Drei Welten:** `DUSK` (Abend), `NIGHT` (Gruselnacht) und `LAVA` (Lava-Welt ab `LAVA_FROM`) haben dieselben vier Ebenen. `state.night` blendet in zwei Sekunden vom Abend zur Nacht, `state.lava` genauso zur Lava-Welt. `drawNightLife()` zeichnet Fledermäuse und Nebel, `drawLavaLife()` aufsteigende Glutfunken. Vulkane, Lavafall und verbranntes Tor malen `paintVolcano()`, `paintLavaFall()` und `paintBurntGate()`.
- **Meister-Kostüm:** `isMaster(score)` schaltet es ein. Rüstung und Helm stecken in `paintTorso()`, `paintHead()` und `paintNinja()`. Schwerter und Rüstung zählen nicht zur Trefferfläche.
- **Anzug:** `suitFor(score)` liefert die Farben aus `SUITS`. `edge` ist die Farbe des Umrisses; beim schwarzen Ninja ist er hell, damit man ihn nachts sieht. Der schwarze Ninja hat außerdem eigene Farben für das hintere Bein und die Stiefel (`backLeg`, `boot`, `sole`), sonst verschwimmen seine Beine. Andere Anzüge können diese Felder auch bekommen.
- **Zweite Ebene:** `updateLevel2()` bewegt Dächer (`state.platforms`) und Schlangen (`state.snakes`) und erzeugt neue. `floorUnder()` sagt, worauf der Ninja landet. Von unten springt er durch ein Dach hindurch, am Ende fällt er herunter und kann in der Luft noch einmal springen. `drop()` (Pfeil runter) lässt ihn durch das Dach nach unten. `startLevel2()` bremst das Spiel auf `LEVEL2_SPEED`, danach wird es wieder schneller. Zwischen `ROOF_SHRINK_FROM` und `ROOF_SHRINK_TO` macht `roofShrink()` die Dächer in `spawnPlatform()` immer kürzer und die Lücken häufiger.
- **Schlangen:** Tiefe (`SNAKE_LOW`) überspringt man vom Dach aus, unter hohen (`SNAKE_HIGH`) bleibt man stehen. Ab `GROUND_SNAKES_FROM` gibt es auch Boden-Schlangen (`SNAKE_GROUND`), über die man vom Boden springt; vorher wird man am Boden nie getroffen. `spawnPlatform()` plant die nächste Schlange und ihre Bahn (`state.nextLane`). `pickLane()` lässt sie los, sobald `snakeIsFair()` dort Platz meldet. Wartet sie länger als `SNAKE_WAIT`, nimmt sie eine andere freie Bahn. Vorher wartete eine Boden-Schlange ab 150 ewig auf Platz, und dann kamen gar keine Schlangen mehr. Für eine geplante Boden-Schlange halten neue Haufen in `poopIsFair()` den Platz frei. Ab `LAVA_FROM` fliegen Schlangen schneller (`LAVA_SNAKE_PACE`, `LAVA_SNAKE_MAX`). `strike()` (Pfeil rechts) startet einen Hieb, `cutSnakes()` zerhaut alles in Reichweite. Zerhauene Schlangen haben `cutAt` und sind harmlos. Ab `NIGHT_FROM` erscheinen Schlangen mit `big: true`: rot (`SNAKE_COLORS`) und um `BIG_SNAKE` größer. `snakeBox()` liefert die Trefferfläche für Biss und Hieb, auch für die großen.
- **Schild:** `cutSnakes()` zählt mit `countCut()` in `state.snakesCut`. Bei `SHIELD_SNAKES` gibt es `state.shield` (höchstens eines). `shieldSaves()` fängt einen Treffer ab und macht den Ninja `SHIELD_SAFE` Sekunden unverwundbar (`state.safeUntil`, er blinkt). `drawShieldMeter()` zeigt Schild und Zähler neben den Herzen, `drawShieldBubble()` die Blase um den Ninja. `state.note` zeigt kurze Meldungen oben. Zähler und Schild überdauern ein Leben.
- **Top 5:** Liegt im Browser unter `TOP_KEY` (Liste aus `{ name, score }`), getrennt vom Rekord unter `BEST_KEY`. `state.peak` ist der höchste Stand im Spiel über alle Leben. Nach dem letzten Leben ruft `gameOver()` `askName()` auf, wenn `makesTop()` passt; das Formular `#name-form` liegt über dem Spielfeld. Solange man tippt, ignorieren die Tasten-Handler die Eingabe (`typing()`), und `press()` startet nichts (`state.entering`). `drawFinal()` zeigt die Schluss-Tafel mit Liste, der neue Eintrag ist golden. Test-Starts mit `?start=` tragen nichts ein. Eine echte Textdatei kann eine Webseite nicht von selbst schreiben, deshalb steht die Liste im Browser-Speicher wie der Rekord.
- **Drache:** Er fliegt von Anfang an mit und hängt nur von `state.t` ab. Ab `NIGHT_FROM` ist er dunkelgrün statt golden (`DRAGON_COLORS`). `touchesDragon()` prüft die Berührung, `state.bite` startet das Zuschnappen.
- **Zeichenreihenfolge in `draw()`:** Hintergrund mit Boden, Dächer, Gestank, Haufen, Drache, Schlangen, Ninja, Teilchen, Banner. Was später kommt, liegt weiter vorne.

## Wo man was ändert

| Wunsch | Stelle |
|---|---|
| Höher oder weiter springen | `JUMP_V` (negativer = höher), `GRAVITY` |
| Höhe des Doppelsprungs | `DOUBLE_JUMP_TOP` (kleiner = höher; unter etwa 70 fliegt der Kopf aus dem Bild) |
| Wirkung von kurzem Tippen | `JUMP_CUT` (kleiner = niedrigerer Sprung) |
| Tempo und Schwierigkeit | `START_SPEED`, `MAX_SPEED`, `SPEED_UP` |
| Tempo beim Start der zweiten Ebene | `LEVEL2_SPEED` |
| Reichweite, Dauer und Pause beim Schwerthieb | `STRIKE_REACH`, `STRIKE_SECONDS`, `STRIKE_PAUSE` |
| Zahl der Leben, Punktabzug, Tempo danach | `LIVES`, `LIFE_PENALTY`, `RESPAWN_PACE` |
| Wie viele Schlangen ein Schild geben, wie lange man danach sicher ist | `SHIELD_SNAKES`, `SHIELD_SAFE` |
| Klang des Schilds | `ding()`, `shieldOn`, `shieldOff` in `createSound()` |
| Salto schneller oder langsamer | `FLIP_SPEED` |
| Größe und Abstand der Haufen, Doppelhaufen | `spawnPoop()` |
| Lautstärke von Musik, Rufen und Sprunggeräuschen | `MUSIC_VOLUME`, `VOICE_VOLUME` (einzeln: `volume` im Ruf), `EFFECT_VOLUME` |
| Klang der Sprunggeräusche | `plop()`, `swish()` |
| Tempo der Musik | `BPM_START`, `BPM_MAX` |
| Melodie, Akkorde, Rhythmus | `MELODY`, `CHORDS`, `BASS_STEPS`, `DRUM_STEPS`, `DRUM_FILL` |
| Klang der Rufe | `SHOUT_IIIH`, `SHOUT_AU`, `SHOUT_GARRRR` (`pitch` größer = höhere Stimme) |
| Ab wann die zweite Ebene kommt | `LEVEL2_FROM` |
| Mit mehr Punkten anfangen (nur zum Testen) | Adresse mit `?start=50`, siehe `TEST_START` und `newGame()` |
| Länge und Lücken der Dächer | `spawnPlatform()` |
| Wie oft und wie schnell Schlangen kommen | `SNAKE_CHANCE`, `SNAKE_PACE`, Höchsttempo `SNAKE_MAX`, in der Lava-Welt `LAVA_SNAKE_PACE`, `LAVA_SNAKE_MAX` |
| Größe und Farben der roten Schlangen | `BIG_SNAKE`, `SNAKE_COLORS` |
| Ab wann Boden-Schlangen kommen, ihre Höhe, Abstand zu Haufen | `GROUND_SNAKES_FROM`, `SNAKE_GROUND`, `GROUND_GAP` |
| Wie stark und ab wann die Dächer schrumpfen | `ROOF_SHRINK_FROM`, `ROOF_SHRINK_TO`, `spawnPlatform()` |
| Farben des Drachen | `DRAGON_COLORS` |
| Dunkle Musik ab 100 | `DARK_CHORDS`, `DARK_MELODY`, `DARK_DRUMS`, `playDarkStep()` |
| Lava-Musik ab 200 | `LAVA_CHORDS`, `LAVA_MELODY`, `LAVA_DRUMS`, `playLavaStep()`, `warDrum()` |
| Ab wann die Lava-Welt kommt, ihr Aussehen | `LAVA_FROM`, `LAVA_SKY`, `LAVA` |
| Länge der Top-5-Liste und der Namen | `TOP_SIZE`, `NAME_MAX` |
| Ab wann Nacht und Meister-Kostüm kommen | `NIGHT_FROM` |
| Nach wie vielen Punkten die Farben neu beginnen | `SUIT_ROUND` |
| Grusel-Himmel, Bäume, Gräber, Kürbisse | `NIGHT_SKY`, `NIGHT` |
| Anzugfarben und ab wie vielen Punkten | `SUITS` |
| Haut und Gold des Ninjas | `LEGO` |
| Himmelsfarben, Berge | `SKY_BANDS`, `MOUNTAINS` |
| Pagoden, Tor, Bambus | `templeLayer` und die `paint...()`-Funktionen |
| Drache: Aussehen | `drawDragon()` |
| Drache: Höhe und Tempo | `DRAGON_Y`, `DRAGON_SWING`, `DRAGON_SPEED` |
| Farben der Seite | CSS-Variablen in `:root` |
| Texte auf den Bannern | `banner(...)`-Aufrufe am Ende von `draw()` |

## Was zusammenhängt

- Ein voller Sprung dauert `2 * -JUMP_V / GRAVITY`, zurzeit etwa 0,73 Sekunden. Der Salto braucht 0,7 Sekunden und passt dadurch genau hinein. Wer Sprung oder Schwerkraft ändert, passt `FLIP_SPEED` mit an.
- Der Mindestabstand in `spawnPoop()` berechnet sich aus der Sprungdauer und passt sich selbst an. Die Breite eines Doppelhaufens zählt dabei nicht mit.
- Die Trefferflächen in `hits()` sind absichtlich kleiner als die Zeichnungen, damit das Spiel fair bleibt. Sie drehen sich beim Salto nicht mit. Ändert sich die Größe einer Figur, muss `hits()` auch angepasst werden.
- Browser erlauben Ton erst nach einer Eingabe. Deshalb rufen `press()` und `release()` beide `sound.unlock()` auf; auf Handys klappt es oft erst beim Loslassen.
- Alle fünf Ninjas müssen vor dem Hintergrund gut zu sehen sein. Deshalb liegt ein Farbschleier (`haze`) über den Tempeln.
- Das Spiel muss immer schaffbar sein. `snakeIsFair()` und `poopIsFair()` halten Haufen, Schlangen und Dachenden zeitlich auseinander (`FAIR_GAP`, für Boden-Schlangen `GROUND_GAP`). Boden-Schlangen kommen auch nie kurz vor oder nach einem Dachende, sonst fällt der Ninja vom Dach direkt auf sie. `FAIR_GAP` ist 0,7 Sekunden: Bei 0,5 landete der Ninja nach einem Haufen-Sprung manchmal auf einem kurzen Dach, gerade als eine tiefe Schlange kam.
- Der Drache darf nur den Doppelsprung treffen. Wer ihn tiefer fliegen lässt oder `JUMP_TOP` ändert, muss prüfen, dass einfache Sprünge unter ihm sicher bleiben.
- Ein Doppelhaufen zählt nur einen Punkt (`twin: true`).

## Prüfen

Automatische Tests gibt es nicht. Nach jeder Änderung im Browser ausprobieren:

1. Der Startbildschirm erscheint, die Leertaste startet das Spiel und der Ninja springt sofort.
2. Kurzes Tippen springt niedrig, langes Drücken hoch, nochmal Drücken in der Luft noch höher. Ein dritter Druck bewirkt nichts. Der Salto endet nach der Landung aufrecht.
3. Ein übersprungener Haufen gibt einen Punkt. Bei 20, 40, 60, 80 und 100 Punkten wechselt der Ninja mit Funkenregen die Farbe, nach einem Neustart ist er wieder weiß.
4. Nach einem Treffer kommt das Banner. Nach einer halben Sekunde geht es mit der Leertaste weiter: ein Herz weniger, 20 Punkte weniger (nie unter 0), freie Bahn. Beim dritten Treffer beginnt alles bei 0 mit drei Herzen.
5. Der Rekord ist nach dem Neuladen noch da.
6. Ab 50 Punkten: Der Ninja landet auf Dächern, fällt am Ende herunter, und eine Schlange beendet das Spiel mit „au“. Pfeil rechts zerhaut sie, Pfeil runter geht durchs Dach. Das Tempo fällt bei 50 Punkten und steigt dann wieder. Zum Testen die Seite mit `?start=50` öffnen (`TEST_START`): Jedes neue Spiel beginnt dann bei 50 Punkten, und der Rekord wird nicht gespeichert.
7. Nach fünf zerhauenen Schlangen klingt es, ein blaues Schild erscheint neben den Herzen und eine Blase um den Ninja. Der nächste Treffer kostet kein Leben, der Ninja blinkt kurz und ist 1,5 Sekunden sicher. Danach zählt es wieder von vorne.
8. Bei 100 Punkten wird es Nacht, der Ninja ist wieder weiß und trägt Rüstung und Schwerter. Nach einem Neustart ist wieder Abend. Zum Testen die Seite mit `?start=100` öffnen.
9. Bei 100 Punkten wird die Musik dunkel (tiefer Bass, Glocke), neue Schlangen sind rot und größer, der Drache dunkelgrün, und die Dächer werden bis 200 immer kürzer. Ab 150 kommen Boden-Schlangen, über die man springt oder die man zerhaut. Bei 200 Punkten blendet es in die Lava-Welt, mit eigener, düsterer Musik und schnelleren Schlangen. Es kommen dort weiter Schlangen auf allen drei Bahnen. Zum Testen `?start=200` nehmen.
10. Nach dem letzten Leben mit einem Top-5-Stand erscheint die Namenseingabe. Leertaste und Pfeiltasten tippen dort nur, das Spiel springt nicht. Nach „Eintragen“ steht die Liste da, der neue Name golden. Nach dem Neuladen ist sie noch da.
11. Fliegt der Drache über dem Ninja (zum ersten Mal nach etwa 20 Sekunden), beißt er beim Doppelsprung zu und ruft „garrrr“. Ein einfacher Sprung ist sicher.
12. Musik startet mit der Runde und hört beim Treffer auf. Kurz tippen macht plop, lang drücken zischt, der Doppelsprung zischt ohne Ruf. Die Rufe sind über der Musik gut zu hören.
13. `M` und der Knopf schalten den Ton stumm, auch nach dem Neuladen. Die Leertaste springt auch nach einem Klick auf den Knopf.
14. Die Browser-Konsole zeigt keine Fehler.

`state` und die Funktionen sind von außen nicht erreichbar. Automatische Prüfungen müssen deshalb Tasten drücken und Bildschirmfotos oder `#score` und `#best` auswerten.

- Ob man Schlangen rechtzeitig zerhauen kann, hängt an `STRIKE_SECONDS`, `STRIKE_REACH`, `STRIKE_PAUSE` und `SNAKE_MAX`. Zurzeit klappt der Hieb, wenn man zwischen etwa 0,5 Sekunden und kurz vor der Berührung drückt, und eine Schlange ist mindestens 0,87 Sekunden zu sehen, in der Lava-Welt mindestens 0,77 Sekunden. Vorher war das Fenster nur 0,3 Sekunden lang, und wer zu früh drückte, war danach zu lange gesperrt.

## Handy

- `IS_TOUCH` (Touch-Bildschirm) schaltet die Handy-Bedienung ein. Gespielt wird quer. Hochkant zeigt erst `#portrait-splash`, ein stehendes Startbild (`paintPortrait()`: goldene Kaka, Meister-Ninja im Sprung mit Schwert, Schlange, Titel und Macher). Es wird mit den normalen Zeichen-Funktionen gemalt; `drawOn()` leitet `ctx` dafür kurz auf sein Bild um und vergrößert ganzzahlig. Nach dem Antippen bekommt `body` die Klasse `splash-done`, dann erscheint `#rotate` („Bitte Handy drehen!“), und der bewegte Startbildschirm wird übersprungen.
- Quer füllt das Spielfeld den Bildschirm, Titel, Anzeige und Hinweis sind weg. `goFullscreen()` holt beim Start einer Runde den echten Vollbildmodus, wo der Browser es kann (Android). Der Knopf `#fullscreen` macht dasselbe. Safari auf dem iPhone kann für Webseiten kein Vollbild; dort zeigt der Knopf `#ios-help`, wie man das Spiel zum Home-Bildschirm hinzufügt. Von dort startet es ohne Browser-Leiste, und der Knopf verschwindet (`standalone`).
- Auf dem Handy quer kommt oben zusätzlicher Himmel dazu (`skyExtra`, höchstens `MAX_SKY_EXTRA`), bis das Bild den Bildschirm füllt. `resize()` verschiebt dafür den Nullpunkt nach unten, das Spielfeld bleibt 800 × 320, der neue Himmel liegt bei negativem `y`. `drawWorld()` füllt ihn mit der obersten Himmelsfarbe (`SKY_TOP`) und Sternen (`highStars`). Anzeigen werden in `draw()` um `skyExtra` nach oben geschoben, Banner um die Hälfte.
- Das Spielfeld reicht auf dem Handy bis unter die Kamera-Aussparung. `safeInsets()` misst mit `#safe`, wie weit sie hineinragt; Herzen, Schild und Score rücken um `insets` nach innen. Größer geht es nur mit Abschneiden, weil das Spielfeld 2,5-mal so breit wie hoch ist.
- `drawScore()` zeigt „SCORE“ oben rechts im Bild in Pixel-Schrift (`pixelText()`, `PIXEL_FONT` mit 5 × 7 Kästchen; neue Zeichen dort ergänzen, nur Großbuchstaben). Die Knöpfe `.hud-buttons` (Ton, Pause, Vollbild) werden in die Mitte oben ins Spielfeld verschoben. `drawTip()` rückt deshalb auf dem Handy etwas nach unten.
- Ab 50 Punkten teilt `touchAction()` den Bildschirm: linke Hälfte springt, rechts oben Schwert, rechts unten runter. Vorher springt man überall. `showIcons()` blendet beim Start einer Runde und beim Erreichen von 50 Punkten für `ICON_SECONDS` ein Pixel-Schwert (`SWORD_ICON`) rechts oben und einen Pfeil (`ARROW_ICON`) rechts unten ein.
- Nur der Finger, der gesprungen ist (`jumpPointer`), ruft beim Loslassen `release()` auf. Sonst würde ein Tipp auf Schwert einen langen Sprung abkürzen.
- `PRESS_WORD` ist auf Handys „Tippen“, sonst „Leertaste“; die Banner benutzen es.

## Startbildschirm

- Beim Laden zeigt `drawIntro()` für `INTRO_SECONDS` einen großen Meister-Ninja, der im Salto in die Gruselnacht springt, den Titel Buchstabe für Buchstabe und „MADE BY NICO & MATEO GÖTZ“ (`INTRO_TITLE`, `INTRO_CREDITS`). Solange `intro` läuft, ruft `frame()` kein `update()` auf. Der erste Druck oder Tipp überspringt ihn nur und startet noch nicht (automatische Tests müssen deshalb einmal mehr drücken).

## Pause

- `#pause`, die Taste `P` oder das Verlassen des Tabs halten das Spiel an (`setPaused()`, `state.paused`). `frame()` ruft dann `update()` nicht auf, `sound.hold()` hält den Ton an. Leertaste, Tippen oder der Knopf machen weiter; dieser Druck springt nicht.

## Sicherung und Online-Version

- Das Spiel liegt im öffentlichen Repo `sgoetz/ninja-goldsprung` auf GitHub. Nach Änderungen committen und pushen.
- GitHub Pages zeigt es unter https://sgoetz.github.io/ninja-goldsprung/. `index.html` leitet nur auf `ninja-sprung.html` weiter.
- Alles im Repo ist öffentlich. Die Namen von Nico und Mateo stehen auf Wunsch im Startbildschirm; sonst keine persönlichen Daten hineinschreiben.
- Ton auf dem iPhone: `playLikeVideo()` meldet den Ton als Wiedergabe (`navigator.audioSession` oder ein stilles `<audio>` mit `SILENCE`), sonst schaltet der Lautlos-Schalter das Spiel stumm.
