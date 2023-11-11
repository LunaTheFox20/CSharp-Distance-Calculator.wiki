# **Die Manhattan Distanz Methode:**

Stellen Sie sich vor, Sie sind in Manhattan, wo die Straßen wie ein Gitter angeordnet sind. Um von einem Ort zum anderen zu gelangen, können Sie nur entlang der Straßen gehen, nicht diagonal oder über die Blöcke. Die Manhattan-Distanzmethode sagt Ihnen, wie weit Sie gehen müssen, indem Sie die Anzahl der Blöcke, die Sie nach Osten oder Westen gehen müssen, und die Anzahl der Blöcke, die Sie nach Norden oder Süden gehen müssen, addieren.

Zum Beispiel nehmen Sie an, Sie sind an Punkt A(3, 5) und wollen zu Punkt B(7, 9) gehen. Sie können nicht einfach eine gerade Linie zwischen ihnen ziehen und messen. Sie müssen entlang der Straßen gehen. Eine Möglichkeit, das zu tun, ist, 4 Blöcke nach Osten und dann 4 Blöcke nach Norden zu gehen. Die Gesamtzahl der Blöcke, die Sie gehen müssen, ist 4 + 4 = 8. Das ist die Manhattan-Distanz zwischen den Punkten A und B.

Sie können das auch als Formel schreiben:

$$|x1 - x2| + |y1 - y2|$$

Hier sind x1 und x2 die Ost-West-Koordinaten der Punkte, und y1 und y2 sind die Nord-Süd-Koordinaten der Punkte. Die senkrechten Striche bedeuten, dass Sie den Absolutwert nehmen, das heißt, dass Sie das Vorzeichen ignorieren und nur darauf achten, wie groß die Zahl ist. So bekommen Sie immer einen positiven Abstand, egal in welche Richtung Sie gehen.

Die Manhattan-Distanzmethode funktioniert nicht nur in zwei Dimensionen, sondern auch in höheren Dimensionen. Zum Beispiel, wenn Sie drei Koordinaten für jeden Punkt haben, wie (x1, y1, z1) und (x2, y2, z2), können Sie die gleiche Formel verwenden, aber einen weiteren Term hinzufügen:

$$|x1 - x2| + |y1 - y2| + |z1 - z2|$$

Das bedeutet, dass Sie auch berücksichtigen, wie weit Sie nach oben oder unten zusätzlich zu Ost-West und Nord-Süd gehen müssen.

Die Manhattan-Distanzmethode hat einige schöne Eigenschaften, die sie für viele Zwecke nützlich machen. Zum Beispiel ist sie immer positiv, sie ist gleich, egal in welche Richtung Sie gehen, und sie überschätzt nie den Abstand.