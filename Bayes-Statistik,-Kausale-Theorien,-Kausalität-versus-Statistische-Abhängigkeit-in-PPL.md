[Tom Rainforth: I have written a tutorial (masquerading as my thesis) on probabilistic programming and Monte Carlo inference. It starts with the absolute basics and takes you all the way through to some cutting edge developments.](https://www.robots.ox.ac.uk/~twgr/assets/pdf/rainforth2017thesis.pdf)

# Bayes Statistik

## Bayes Regel

Die Bayes Regel ist eine einfache Beziehung zwischen "reziproken" bedingten Wahrscheinlichkeiten: P(A|B) und P(B|A). 
Beide bedingten Wahrscheinlichkeiten sind offensichtlich proportional zu P(A und B)

> P(A|B) ~ P (A und B) ~ P(B|A)

genauer

> P(A|B) * P(B) = P(A und B) = P(B|A) * P(A)

also

> P(B|A) = P(A|B) * P(B) / P(A)


## Bayes Statistik

Das Wissen über Systemparameter wird als Zufallsvariable modelliert. Je mehr man weiss, desto konzentrierter ist die Wahrscheinlichkeitsverteilung. Die bekannten Daten beeinflussen das Wissen, also die Wahrscheinlichkeitsverteilung der Zufallsvariable (H für Hypothese).

> P( H | Daten) = P (Daten | H) * P(H) / P(Daten)

Wissen nach Daten = Posterior = (Likelihood der Daten) * (Wissen vor Daten) / Evidenz der Daten

### Vergleich mit Frequentistischer Statistik

Systemparameter selbst sind keine Zufallsvariablen, sondern werden als festgelegt aber unbekannt betrachtet. Die Aussagen der FS beziehen sich auf beliebig wiederholbare Zufallsexperimente. 

Schätzverfahren: 

Was ist der Erwartungswert/Varianz der Anzahl Kopf für das Zufallsexperiment Münzwurf.
(Bayes: wie sieht die Wahrscheinlichkeitsverteilung für den Parameter p (Wahrscheinlichkeit von Kopf) aus)

Intervallschätzung: das Zufallsexperiment liefert ein Intervall mit der Eigenschaft: der echte Wert des Parameters liegt so und so **häufig** in dem Intervall
(Bayes: wie sieht die Wahrscheinlichkeitsverteilung des Parameters aus, in welchem Bereich ist so und so viel Prozent der Wahrscheinlichkeitsmasse enthalten)


* [Jake Vanderplas: Frequentism and Bayesianism: A Python-driven Primer](https://arxiv.org/abs/1411.5018)

# Kausale Theorien (Pearl)
``
The  vocabulary of  probability calculus,  with  its
powerful operators of conditionalization and  marginalization, is  simply insuffi-
cient for expressing causal information.
``

[Michael Nielsen über kausale Theorien](http://www.michaelnielsen.org/ddi/if-correlation-doesnt-imply-causation-then-what-does/)

[JUDEA PEARL BAYESIANISM AND CAUSALITY, OR, WHY I AM ONLY A HALF-BAYESIAN](http://ftp.cs.ucla.edu/pub/stat_ser/r284-reprint.pdf)

## Bayes Netze - Kausale Netze

### Simpsons Paradox

Therapieergebnis: unwirksam für Männer und unwirksam für Frauen, aber wirksam für Gesamtheit von Männern und Frauen

Arithmetik, b: behandelt , u: unbehandelt, m: Mann, f: Frau, g: gesund, k:krank 
bmg/bmk > umg/umk  (wirksam Männer)
und 
bfg/bfk > ufg/ufk  (wirksam Frauen)
folgt nicht 
(bmg + bfg)/(bmk + bfk) > (umg + ufg)/(umk + ufk)  (wirksam Gesamt)

Beispiel: 
18/12 < 7/3  (relativ viele Männer behandelt)
und 
2/8 < 9/21   (relativ wenige Frauen) behandelt)
aber
20/20 > 16/24  (Barber)



[Pearl: Understanding Simpson’s Paradox](http://ftp.cs.ucla.edu/pub/stat_ser/r414.pdf)

Murphy 26.6 Learning Causal DAGs

[Bayesian Reasoning and Machine Learning 3.4.1 Simpson’s paradox](http://web4.cs.ucl.ac.uk/staff/D.Barber/textbook/091117.pdf)

[R UCBAdmissions Dataset](https://stat.ethz.ch/R-manual/R-patched/library/datasets/html/UCBAdmissions.html)
[Inferring causal structure: a quantum advantage](https://arxiv.org/pdf/1406.5036.pdf)
 


## Statistische Abhängigkeit und Kausalität in PPL

Der Datenfluss bestimmt die Kausalität. Variablenzuweisung in WebPPL entspricht dem Pearlschen do-operator .

Bei statistischer Abhängigkeit ändert die Beobachtung der einen Variable, die Verteilung der anderen Variable.
Konditionierung (Beobachtung) ist als Funktion implementiert:

> condition(A == Aval) //condition on new information about A (WebPPL) 

[Probabilistic Models of Cognition](https://probmods.org/chapters/04-patterns-of-inference.html)

### Kausale und statistiche Verbindungen von Neuronen

Das bezieht sich direkt auf Pearl: 

[From correlation to causation: Estimating effective connectivity from zero-lag covariances of brain signals](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1006056)