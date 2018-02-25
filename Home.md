
# Probabilistisches Programmieren in Haskell

## Orientierung
#### Beispiel (Hakaru10):  

 das definiert die joint distribution von x (Bernoulli) und y (Mixture Normalverteilung)
```
p1 =do x←dist bern 0.5
     y←if x then dist norm 10 1 else dist norm 11 1
     return (x,y)
```

### Probabilistic Programming Languages


PP vereinfacht die Spezifikation und Auswertung probabilistischer Modelle. Die Modelle werden programmiert, Compiler und Runtime ermöglichen unterschiedliche Auswertungsstrategien. Die ganze Bandbreite probabilistischer Modelle kann möglich sein: lineare Regression, Bayes Netze, Neuronale Netze, Gauss Prozesse ...


Es gibt keine klare Abgrenzung zu Frameworks wie scikit-learn oder Tensorflow. scikit-learns API ist modular aufgebaut. Man kann das durchaus als Shallow Embedding einer DSL verstehen. Der Unterschied ist, dass die Wahrscheinlichkeitsverteilungen implizit sind (Beispiel Bayes Linear Regression).

Tensorflow trennt schon immer Spezifikation und Auswertung der Modelle. Hier gibt es aber auch explizite Verteilungen (Tensorflow Distributions). Edward ist eine PPL aufbauend auf Tensorflow Distributions.


Viele Implementierungsvarianten sind möglich: Shallow Embedding, Tagless Final, Deep Embedding, self-contained.

### Haskell

Haskell war im DSL Bereich schon immer stark und bietet sich als Einbettungssprache an. Die eingebetteten probabilistischen Programme können einfach transformiert und optimiert werden. Die Semantik soll dabei natürlich erhalten bleiben.


## Basics Wahrscheinlichkeitstheorie

### Beispiel: zusammengesetztes Zufallsexperiment
Der Ausgang des ersten Experiments (Münzwurf) ist relevant für das zweite Experiment (Anzahl Kopf in mehreren Münzwurfen). Kopf legt fest, dass eine Münze im zweiten Experiment geworfen wird, Zahl legt fest, dass 2 Münzen geworfen werden. 

* Joint Distribution
* Marginale Distribution
* Conditional Distribution
* Bayes Netze
* Rechnen mit Conditional Distributions 

### Wahrscheinlichkeitsmonade

Zusammengesetzte Zufallsexperimente stellen eine monadische Verkettung auf Wahrscheinlichkeitsverteilungen (Dist) dar.
Man nimmt den Ausgang des ersten Experiments und ermittelt die resultierende Wahrscheinlichkeitsverteilung der zweiten 
Zufallsvariable.

> a -> Dist b  >=> b -> Dist b = a -> Dist C 

(>=> ist die Kleisli Verkettung, die Kleisli Monade hier hat den Träger Zufallsvariable (Dist) und die Morphismen: bedingte Wahrscheinlichkeitsverteilungen: a -> Dist b)

Im Beispiel oben ist a Unit (der Münzwurf hat keine Eingangsabhängigkeit), b ist der Münzwurf. c sind die natürlichen Zahlen. Das Resultat der Verkettung ist eine bedingte Wahrscheinlichkeitsverteilung von Unit in die natürlichen Zahlen, also letztlich eine Wahrscheinlichkeitsverteilung auf den natürlichen Zahlen.

Die Kleisli Verkettung kann auf das monadische Bind und dieses auf join o fmap zurückgeführt werden.
Das Join "multipliziert" die geschachtelte Wahrscheinlichkeitsverteilung aus (Produktregel und Summenregel).

```
P(0|K) = 0.5
P(1|K) = 0.5
P(0|Z) = 0.25
P(1|Z) = 0.5
P(2|Z) = 0.25

P(0)=0.5*0.5 + 0.5*0.25  = 3/8
P(1)=0.5*0.5 + 0.5*0.5   = 4/8
P(2)=0.5*0.25            = 1/8
```
Das ist die Joint Distribution:
```
    0    1    2
K   0.25  0.25  0
Z   0.125 0.25  0.125
```

(das Hackage probability Package normiert die Produktverteilung nicht)


Die Verkettung bedingter Wahrscheinlichkeiten ist bei zusammengesetzten Zufallsexperimenten unmittelbar einleuchtend, ist aber grundsätzlich in allen Probabilistischen Modellen mit mehreren Zufallsvariablen möglich. Die Wahrscheinlichkeitsmonade ist einfach ein Rechenkalkül für bedingte Wahrscheinlichkeiten.

 

## Links
* [PPS 2018 Probabilistic Programming Languages, Semantics, and Systems (PPS 2018)](https://popl18.sigplan.org/track/pps-2018)
* [Probabilistic programming language - Wikipedia](https://en.wikipedia.org/wiki/Probabilistic_programming_language)
* [API design for machine learning software: experiences from the scikit-learn project](https://arxiv.org/pdf/1309.0238.pdf)

