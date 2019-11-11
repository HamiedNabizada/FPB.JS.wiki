# Quickstart

Nach erfolgreicher Installation und dem Start von FPB.JS erhalten Sie einen leeren Startbildschirm:

***

[[images/Startbildschirm.png]]

***

Auf der linken Seite befinden sich die Symbole der formalisierten Prozessbeschreibung. Durch Anklicken des gewünschten Objektes können Sie diese an einer zulässigen Stelle platzieren. 
Zulässige Platzierungen:
- Technische Ressourcen und die Systemgrenze können an jeder freien Stelle platziert werden.
- Produkte, Energien, Informationen und Prozessoperatoren nur innerhalb der Systemgrenze.
***
[[images/Platzierungen.png]]  
***

Durch Anklicken eines Elements können Beziehungen zwischen den Elementen hergestellt werden. Dabei erscheint an der rechten Ecke eine Auswahl an möglichen Verbindungen, die auf Grundlage der bereits platzierten Elemente variiert:

- Zustände haben die Möglichkeit eine Flussverbindung mit einem Prozessoperator einzugehen, sofern bereits einer unterhalb des ausgewählten Zustands platziert worden ist. Gleiches gilt, wenn die Flussverbindung vom Prozessoperator ausgeht.

***
[[images/Flow.png]]
***

- Sobald eine Flussverbindung zwischen einem Zustand und einem Prozessoperator besteht, kann der Zustand auch mit weiteren Prozessoperatoren verbunden werden. Dazu erscheint in der oberen Ecke des ausgewählten Zustands die Möglichkeit, eine parallele oder alternative Verbindung herzustellen. Sobald der Zustand mit einer der beiden Möglichkeiten mit einem weiteren Prozessoperator verbunden wurde, wird die bereits bestehende Flussverbindung automatisch in den ausgewählten Fluss verwandelt. Weitere Verbindungen zu Prozessoperatoren sind, ausgehend von dem Zustand, nur noch in der ausgewählten Beziehung möglich.

***
[[images/alternativ.png]]
***

- Prozessoperatoren und technische Ressourcen können mittels einer Nutzungsbeziehung miteinander verbunden werden
***
[[images/Usage.png]]
***
## Dekomponieren von Prozessoperatoren

Durch Anklicken eines Prozessoperators lässt sich dieser dekomponieren, sofern er mindestens eine Inputbeziehung und eine Outputbeziehung aufweist. 
***
[[images/dekomponieren1.png]]
***
Durch das Dekomponieren wird eine Prozessansicht erstellt, bei der die In- und Outputs des dekomponierten Prozessoperators automatisch auf einer neuen Systemgrenze platziert werden. Die Systemgrenze bekommt den Namen des dekomponierten Prozessoperators. Falls gewünscht, kann diese durch ein Doppelklick beliebig umbenannt werden. Der Inhalt der Systemgrenze ist leer, somit kann der dekomponierte Prozessoperator detaillierter beschrieben werden.

***
[[images/dekomponieren2.png]]
***

Um zwischen den verschiendenen Ansichten navigieren zu können, bietet FPB.JS in der rechten oberen Ecke die Möglichkeit eine Übersicht aller Prozesse und ihrer Teilprozesse hierarchisch anzuzeigen. Dazu klicken Sie auf das Ordner Symbol. Die aktuell angezeigte Ansicht ist dabei grau hinterlegt. Außerdem haben Sie die Möglichkeit die Übersicht über die Suchfunktion zu filtern. Ein Klick auf den gewünschten (Teil-)Prozess führt dazu, dass dessen Ansicht dargestellt wird.
***
[[images/Prozessoverview.png]]
***