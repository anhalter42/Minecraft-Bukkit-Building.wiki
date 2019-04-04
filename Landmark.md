# Landmarke

Landmarken können benutzt werden um Punkte, Wegstrecken oder Gebiete zu markieren. Diese werden dann auf der Karte (Dynmap) angezeigt.

Eine Landmarke wird mit zwei übereinanderstehenden gemeiselten Mauersteinen und am oberen Stein ein Schild gebaut. Die ersten zwei Zeilen im Schild bilden den Namen der Markierung. In der dritten Zeile können Zusatzdaten die das Aussehen der Markierung bestimmen gemacht werden. Hier kann der Name eines Icons stehen:
<br/>
![](https://github.com/Mahn42/mahn42.github.com/blob/master/images/Iconlist.png)
<br/><br/>
Hier kann auch eines der Schlüsselwörter (nur bei der ersten Landmarke):
- `line` oder `path` um eine Wegstrecke zu definieren
- `circle` um einen Kreis um die Markierung zu definieren

Landmarken mit dem selben Namen werden zusammengefasst. Dadurch können Wegstrecken oder Gebiete definiert werden. Per default sind es Gebiete. Wird das Schlüsselwort `line` oder `path` benutzt ist es eine Wegstrecke. 

In der vierten Zeile kann die Farbe definiert werden. Ist der Wert 0 bis 9 ist eine vordefinierte Farbe. Andere Zahlen werden als RRGGBB Farbwert interpretiert.

### Beispiel
![Landmarke](http://img692.imageshack.us/img692/7296/landmarkn.jpg)