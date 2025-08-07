<!-- wp:heading -->
<h2>Einleitung</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Auch wenn die Bedeutung der Theorie der Aussagenlogik in der Anwendung auf das Recht von Juristen unterschiedlich eingeschätzt wird,&nbsp; kommt ihr im Kontext von Legal-Tech-Problemen eine besondere Rolle zu. Soll etwa die Funktionsweise einzelner Rechtsnormen (Tatbestand führt zu Rechtsfolge) in einem Computerprogramm abgebildet werden, so muss dieser Mechanismus, so wie alle anderen Zusammenhänge, die in einem Computerprogramm abgebildet werden sollen, zunächst in eine logische Form mit Variablen und Regelstrukturen übersetzt werden, um von einem Computer ausgeführt werden zu können.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Die Disziplin, logische Zusammenhänge einerseits in einer Formsprache zu modellieren und andererseits natursprachliche Sätze in einer logischen Fromsprache zu repräsentieren ist schon viel älter als man vielleicht denkt. Die Logik wurde nicht etwa durch die Informatik oder die moderne Mathematik begründet, sondern war bereits Forschungsobjekt antiker Philosophen, die das Feld erstmals etablierten.&nbsp;[1]</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Die Grundannahme der Logik ist, dass alle Denkvorgänge gewissen universellen Gesetzmäßigkeiten unterliegen, so dass manche Schlüsse ungültig und andere logisch gültig sind. Die Logik kann also im wesentlichen als Lehre vom gültigen Schluss verstanden werden.&nbsp;[2]</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2>Elementare Aussagesätze</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>In der Aussagenlogik werden Aussagesätze behandelt, also solche Sätze, die eine Aussage über die Wirklichkeit machen und entweder wahr oder falsch sind (Bivalenzprinzip). [3]<br>Sätze, die keine Aussagesätze sind, werden von anderen logischen Disziplinen betrachtet, etwa Fragesätze oder Imperative (Sollens-Sätze). [4] Bei Letzteren treten wiederum jeweils eigene Besonderheiten auf, deren Basis allerdings stets die Aussagenlogik ist, weshalb dieser Beitrag letzterer gewidmet ist.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>Beispiele für Aussagesätze:</strong><br>3+3 = 6.<br>Die Sonne scheint.<br>Prof. Heckmann hält am 23.11.2021 um 18:30 Uhr eine Vorlesung im Thiersch-Gebäude am Stammgelände der technischen Universität München.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Den Aussagesätzen gemeinsam ist, dass sie jeweils entweder wahr oder falsch sind. Anders als Frage- oder Befehlssätze machen Sie eine Aussage über die Wirklichkeit, die prinzipiell nur entweder wahr oder falsch sein kann. Unerheblich ist dabei, ob das tatsächlich nachgeprüft oder durch einen Menschen “gewusst” werden kann. Auch der Satz “Im inneren des Erdkerns lebt ein Drache mit vier Köpfen der täglich Juraprofessoren verschlingt.” ist ein Aussagesatz, der entweder wahr oder falsch sein könnte. (Wir hoffen falsch...)</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Ein weiteres Kriterium von elementaren oder einfachen Aussagesätzen ist, dass sie selbst nicht weiter zerlegt werden können, also keine echten Teile besitzen. Ein Beispiel:</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>“Frank-Walter Steinmeier trägt eine Brille und Bärbel Bas hat einen Hut auf.” kann in zwei aussagenlogische Teile zerlegt werden, nämlich: “Frank-Walter Steinmeier trägt eine Brille”&nbsp; und “Bärbel Bas hat einen Hut auf”. Jede dieser Aussagesätze hat einen eigenen Wahrheitswert. Jede dieser elementaren Aussagesätze hat darüber hinaus folgende (idealerweise) nicht weiter zerlegbare Form: [5]</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"center"} -->
<p class="has-text-align-center">P<sup>n</sup>(t<sub>1</sub>….t<sub>n</sub>)</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>P ist dabei der generelle Term (etwa die Eigenschaft “hat einen Hut auf”) und t<sub>n </sub>der singuläre Term, auf den sich der generelle Term bezieht (etwa “Bärbel Bas). <br>Man kann den einfachen Aussagesatz “Frank-Walter Steinmeier trägt eine Brille” also auch so darstellen:</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"center"} -->
<p class="has-text-align-center">trägt eine Brille(Frank-Walter Steinmeier)</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Relevant für die Logik ist niemals der Inhalt der Aussagesätze, also ob Frank-Walter Steinmeier nun die Eigenschaft “trägt eine Brille”, oder “trägt einen Hut” hat, sondern nur ihr Wahrheitswert und die Gesetzmäßigkeiten, die daraus folgen.&nbsp;<br>Deswegen könnte man den entweder wahren oder falschen Aussagesatz</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"center"} -->
<p class="has-text-align-center">trägt eine Brille(Frank-Walter Steinmeier),</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>der aus aussagenlogischer Perspektive nicht mehr zerlegbar ist und auf deren Wahrheitswert es ausschließlich ankommt auch einfach abkürzen, z.B. mit dem Buchstaben a.<br>Nun steht a für eine beliebige entweder wahre oder falsche einfache Aussage.&nbsp;<br>Aussagesätze, wie "3+3 = 6; Die Sonne scheint;&nbsp;Prof. Heckmann hält am 23.11.2021 um 18:30 Uhr eine Vorlesung im Thiersch-Gebäude am Stammgelände der technischen Universität München" könnten also alle mit den Kleinbuchstaben a, b, c, d … etc. abgekürzt werden.&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Verschiedene elementare Aussagesätze können auch mit aussagenlogischen Verknüpfungen, sogenannten “Junktoren” oder “aussagenlogischen Operatoren” miteinander verbunden werden. Durch Sie können nun auch komplexere aussagenlogische Zusammenhänge modelliert werden und schließlich auch ein logischer Schluss ermöglicht werden.&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2>Aussagenlogische Operatoren</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Nachfolgend werden die wichtigsten Junktoren in der Aussagenlogik vorgestellt.<br>Auch diese Operatoren können durch Symbole (etwa ￢, ˄ , ∨ ) dargestellt werden.&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Zur Illustration werden nun Wahrheitstabellen verwendet. Diese haben auf der linken Seite die elementaren Aussagesätze (abgekürzt mit kleinen Buchstaben). Darunter befindet sich für jeden Aussagesatz jeweils eine Zeile, für die der jeweilige Aussagesatz wahr ist und darunter eine weitere Zeile in der er falsch ist. Abhängig davon, ob der elementare Aussagesatz in der betrachteten Zeile wahr oder falsch ist, ist auch das Ergebnis der aussagenlogischen Verknüpfung für die betrachtete Zeile entweder wahr oder falsch. Letztere werden auf der rechten Seite der Wahrheitstabelle aufgeführt.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3><strong>NEGATION</strong></h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Ein einfacher aussagenlogischer Operator ist die Negation, also die Verneinung.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":1439,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="https://www.tum-cdps.de/wp-content/uploads/2021/11/image.png" alt="" class="wp-image-1439"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Angenommen a steht für den Aussagesatz “die Sonne scheint” und es ist nach einem Blick aus dem Fenster klar, dass die Sonne tatsächlich scheint, dann steht ￢a für “es ist nicht wahr, dass die Sonne scheint”. Stellt sich wiederum heraus, dass die Sonne in Wirklichkeit gar nicht scheint und der Satz “Die Sonne scheint” in Wahrheit falsch ist, so steht&nbsp; ￢a für “es ist nicht wahr, dass die Sonne nicht scheint”, dass Sie also in Wahrheit scheint.&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":4} -->
<h4>Ein mögliches Anwendungsbeispiel aus dem Recht</h4>
<!-- /wp:heading -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><p>Ein Verein, dessen Zweck nicht auf einen wirtschaftlichen Geschäftsbetrieb gerichtet ist, erlangt Rechtsfähigkeit in das Vereinsregister des zuständigen Amtsgerichts. </p><cite>§21 BGB (Nicht wirtschaftlicher Verein)</cite></blockquote>
<!-- /wp:quote -->

<!-- wp:heading {"level":4} -->
<h4>Eine Möglichkeit der logischen Repräsentierung:</h4>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Der für die Norm relevante Satzteil “nicht auf einen wirtschaftlichen Geschäftsbetrieb gerichteter Vereinszweck” könnte mit Hilfe eines elementaren Aussagesatzes und einer Negation repräsentiert werden:</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":1454,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="https://www.tum-cdps.de/wp-content/uploads/2021/11/image-1.png" alt="" class="wp-image-1454"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Der Satzteil könnte nun (trivialerweise) wie folgt logisch repräsentiert werden: </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"center"} -->
<p class="has-text-align-center">&nbsp;￢a</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Dies könnte nun auch unproblematisch analog in einem Python-Programm verwirklicht werden:</p>
<!-- /wp:paragraph -->

<!-- wp:html -->
<iframe src="https://trinket.io/embed/python3/a0420c4a4e" width="100%" height="356" frameborder="0" marginwidth="0" marginheight="0" allowfullscreen=""></iframe>
<!-- /wp:html -->

<!-- wp:spacer {"height":20} -->
<div style="height:20px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:heading {"level":3} -->
<h3><strong>KONJUNKTION</strong></h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Die Konjunktion verknüpft im Gegensatz zur Negation gleich zwei Aussagesätze. Sie steht für das umgangssprachliche “und”. Ihre Wahrheitstafel gibt an, für welche Fälle (also in denen a und b jeweils wahr oder falsch sind), das Ergebnis der daraus resultierenden Konjunktion (a˄b) wahr oder falsch ist.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":1470,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="https://www.tum-cdps.de/wp-content/uploads/2021/11/image-2.png" alt="" class="wp-image-1470"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>&nbsp;Das Ergebnis der Konjunktion ist nur wahr, wenn alle Teil-Aussagesätze ihrerseits wahr sind. In allen anderen Kombinationen ist das Ergebnis falsch.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":4} -->
<h4>Ein mögliches Anwendungsbeispiel aus dem Recht</h4>
<!-- /wp:heading -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><p>Bei der Eintragung sind der Name und der Sitz des Vereins, der Tag der Errichtung der Satzung, die Mitglieder des Vorstands und ihre Vertretungsmacht anzugeben.</p><cite>§64 BGB (Inhalt der Vereinsregistereintragung)<br></cite></blockquote>
<!-- /wp:quote -->

<!-- wp:heading {"level":4} -->
<h4>Eine Möglichkeit der logischen Repräsentierung:</h4>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Der Satzteil der Aufzählung der Dinge, die als Inhalte der Vereinsregistereintragung anzugeben sind, könnte wie folgt repräsentiert werden:</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":1474,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="https://www.tum-cdps.de/wp-content/uploads/2021/11/image-3.png" alt="" class="wp-image-1474"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Mögliche logische Repräsentation:</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"center"} -->
<p class="has-text-align-center">( a ∧ b ∧ c ∧ d ∧ e )</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Eine mögliche Python Implementierung:</p>
<!-- /wp:paragraph -->

<!-- wp:html -->
<iframe src="https://trinket.io/embed/python3/f28e6e1cbf" width="100%" height="356" frameborder="0" marginwidth="0" marginheight="0" allowfullscreen=""></iframe>
<!-- /wp:html -->

<!-- wp:spacer {"height":20} -->
<div style="height:20px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:heading {"level":3} -->
<h3><strong>DISJUNKTION</strong></h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Die Disjunktion entspricht dem umgangssprachlichen “oder”. Für die Wahrheit der Disjunktion im Ergebnis genügt bereits eine wahre Teil-Aussage, die Disjunktion ist nur falsch, wenn beide Teilaussagen falsch sind:</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":1486,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="https://www.tum-cdps.de/wp-content/uploads/2021/11/image-4.png" alt="" class="wp-image-1486"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>VORSICHT: Nicht gemeint ist das “ausschließende oder”, in der also das Ergebnis nur wahr wäre, wenn jeweils nur eine Teil-Aussage wahr und die andere falsch ist, aber nicht beide gleichzeitig wahr oder gleichzeitig falsch sind.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":4} -->
<h4>Ein mögliches Anwendungsbeispiel aus dem Recht</h4>
<!-- /wp:heading -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><p>Wer vorsätzlich oder fahrlässig das Leben, den Körper, die Gesundheit, die Freiheit, das Eigentum oder ein sonstiges Recht eines anderen widerrechtlich verletzt, ist dem anderen zum Ersatz des daraus entstehenden Schadens verpflichtet.</p><cite>§823 Abs. 1 BGB (Schadensersatzpflicht)</cite></blockquote>
<!-- /wp:quote -->

<!-- wp:heading {"level":4} -->
<h4>Eine Möglichkeit der logischen Repräsentierung:</h4>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Der Satzteil “das Leben, den Körper, die Gesundheit, die Freiheit, das Eigentum oder ein sonstiges Recht” könnte bereits mit einer einfachen Disjunktion repräsentiert werden:</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":1494,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="https://www.tum-cdps.de/wp-content/uploads/2021/11/image-5.png" alt="" class="wp-image-1494"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Mögliche logische Repräsentation:</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"center"} -->
<p class="has-text-align-center">( a ∨ b ∨ c ∨ d ∨ e ∨ f )</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Eine mögliche Python Implementierung:</p>
<!-- /wp:paragraph -->

<!-- wp:html -->
<iframe src="https://trinket.io/embed/python3/74dc443bb9" width="100%" height="356" frameborder="0" marginwidth="0" marginheight="0" allowfullscreen=""></iframe>
<!-- /wp:html -->

<!-- wp:paragraph -->
<p>Die logische Repräsentierung des gesamten Absatzes wäre nun ein leicht komplexeres Gebilde. Hierfür benötigen wir noch die materielle Implikation, sodass also erst im folgenden Abschnitt&nbsp; zusammen mit der Konjunktion ein Versuch angestellt werden kann, den vollständigen §823 Abs. 1 logisch zu repräsentieren.&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3><strong>MATERIALE IMPLIKATION</strong></h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Die materiale Implikation, auch Konditional oder Subjunktion genannt ist die Beschreibung einer “hinreichenden” Bedingung. Die Wahrheit eines elementaren Aussagesatzes impliziert die Wahrheit eines anderen elementaren Aussagesatzes. Ein einfaches Beispiel:</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"center"} -->
<p class="has-text-align-center">Wenn es regnet, ist die Straße nass.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Dabei könnte <strong>a </strong>für “es regnet” und <strong>b </strong>für “ist die Straße nass” stehen.&nbsp;Die Wahrheit, dass es regnet, hat die notwendige Folge, dass es auch wahr ist, dass die Straße nass ist (Wenn a, dann b).&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>WICHTIG: Die materiale Implikation trifft keine Aussage über einen möglichen Kausalzusammenhang. Es geht hier nur um die Beziehung der Wahrheitswerte untereinander. Ob nun das Ereignis “es regnet” tatsächlich kausal verursacht, dass die Straße nass ist, ist eine empirische Frage (die hier aber natürlich zu bejahen wäre). Aus Sicht der Aussagenlogik lässt sich nur sagen, dass die Wahrheitswerte der beiden Aussagen (aus welchen Gründen auch immer) gleichzeitig (einseitig bedingt) auftreten.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":1507,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="https://www.tum-cdps.de/wp-content/uploads/2021/11/image-7.png" alt="" class="wp-image-1507"/></figure>
<!-- /wp:image -->

<!-- wp:heading {"level":4} -->
<h4>Ein mögliches Anwendungsbeispiel aus dem Recht</h4>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Als Anwendungsbeispiel wollen wir nun versuchen, ob wir den, im Abschnitt zur Disjunktion aufgegriffenen §823 Abs. 1 BGB mit Hilfe der materialen Implikation nun als Ganzes sinnvoll repräsentieren können.</p>
<!-- /wp:paragraph -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><p>Wer vorsätzlich oder fahrlässig das Leben, den Körper, die Gesundheit, die Freiheit, das Eigentum oder ein sonstiges Recht eines anderen widerrechtlich verletzt, ist dem anderen zum Ersatz des daraus entstehenden Schadens verpflichtet.</p><cite>§823 Abs. 1 BGB (Schadensersatzpflicht)</cite></blockquote>
<!-- /wp:quote -->

<!-- wp:paragraph -->
<p>Aufgrund der größeren Komplexität dieses Absatzes gäbe es nun sicherlich einige verschiedene Möglichkeiten, wie genau der Satz aussagenlogisch repräsentiert werden könnte. Dies müsste also durchaus kontrovers diskutiert werden und in Wirklichkeit müssten natürlich auch juristische Einwände (z.B. über implizite Tatbestände, hier etwa “Kausalität bei der Verletzung” ) erörtert werden. Eine mögliche (hier dem Wortlaut entsprechende) Repräsentation wäre die folgende:</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":1513,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="https://www.tum-cdps.de/wp-content/uploads/2021/11/image-8.png" alt="" class="wp-image-1513"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Der Satz könnte in die farbig hervorgehobenen Einzelteile zerlegt werden und in die folgenden elementaren Aussagesätze überführt werden:</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":1514,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="https://www.tum-cdps.de/wp-content/uploads/2021/11/image-9.png" alt="" class="wp-image-1514"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Durch die Kombination einer Disjunktion (Vorsatz/Fahrlässigkeit) mit den weiteren Voraussetzungen (Disjunktion der Rechtsgüter und die weiteren Tatbestände) über eine Konjunktion und einer abschließenden Implikation ergibt sich folgende logische Repräsentation:</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"center"} -->
<p class="has-text-align-center">( ( a ∨ b ) ∧ ( c ∨ d ∨ e ∨ f ∨ g ∨ h ) ∧ i ∧ j ∧ k&nbsp; ) → l</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Auch dies kann in einem Python-Programm implementiert werden:</p>
<!-- /wp:paragraph -->

<!-- wp:html -->
<iframe src="https://trinket.io/embed/python3/587a46025d" width="100%" height="356" frameborder="0" marginwidth="0" marginheight="0" allowfullscreen=""></iframe>
<!-- /wp:html -->

<!-- wp:spacer {"height":35} -->
<div style="height:35px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:heading -->
<h2>Literaturhinweise</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>[1] van Riel R., Vosgerau G. (2018) Aristotelische Syllogistik. In: Aussagen- und Prädikatenlogik. J.B. Metzler, Stuttgart. https://doi.org/10.1007/978-3-476-04565-2_14<br>[2] <a href="https://plato.stanford.edu/entries/logic-classical/">Classical Logic (Stanford Encyclopedia of Philosophy)</a><br>[3] Leitgeb H. (2016) Vorlesungsskript - Logik 1, Eine Einführung in die klassische Aussagen- und Prädikatenlogik (Ludwig-Maximilians-Universität München), Kapitel 2.1 <a rel="noreferrer noopener" href="https://www.mcmp.philosophie.uni-muenchen.de/students/math/logik_skript.pdf" target="_blank">(abrufbar auf der Internetseite des MCMP)</a><br>[4] Weiterführende Informationen zur <a rel="noreferrer noopener" href="https://d-nb.info/780215672" target="_blank">Prädikatenlogik</a>, <a rel="noreferrer noopener" href="https://link.springer.com/chapter/10.1007/978-3-662-41928-1_3" target="_blank">Klassen-</a> und <a rel="noreferrer noopener" href="http://wwwbayer.in.tum.de/lehre/WS2002/DBS-bayer/kap5-RelKalkuel.pdf" target="_blank">Relationenlogik</a>, <a rel="noreferrer noopener" href="https://plato.stanford.edu/entries/logic-deontic/" target="_blank">deontische Logik</a> und <a rel="noreferrer noopener" href="https://plato.stanford.edu/entries/logic-fuzzy/" target="_blank">Fuzzy-Logik </a><br>[5] Leitgeb H. (2016) Vorlesungsskript - Logik 1, Eine Einführung in die klassische Aussagen- und Prädikatenlogik (Ludwig-Maximilians-Universität München), Kapitel 2.1 <a rel="noreferrer noopener" href="https://www.mcmp.philosophie.uni-muenchen.de/students/math/logik_skript.pdf" target="_blank">(abrufbar auf der Internetseite des MCMP)</a></p>
<!-- /wp:paragraph -->