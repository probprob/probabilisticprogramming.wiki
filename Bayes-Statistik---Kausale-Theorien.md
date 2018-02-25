
# Bayes Statistik

## Bayes Regel

Die Bayes Regel ist eine einfache Beziehung zwischen "reziproken" bedingten Wahrscheinlichkeiten: P(A|B) und P(B|A). 
Beide bedingten Wahrscheinlichkeiten sind offensichtlich proportional zu P(A und B)

`` P(A|B) ~ P (A und B) ~ P(B|A)

genauer

`` P(A|B) * P(B) = P(A und B) = P(B|A) * P(A)

also

`` P(B|A) = P(A|B) / P(A)

## Bayes Statistik

Das Wissen über Systemparameter wird als Zufallsvariable modelliert. Je mehr man weiss, desto konzentrierter ist die Wahrscheinlichkeitsverteilung. Die bekannten Daten beeinflussen das Wissen, also die Wahrscheinlichkeitsverteilung der Zufallsvariable (H für Hypothese).

`` P( H | Daten) = P (Daten | H) / P(Daten)

Wissen nach Daten = Posterior = Likelihood der Daten / Evidenz der Daten

### Vergleich mit Frequentistischer Statistik



* [Jake Vanderplas: Frequentism and Bayesianism: A Python-driven Primer](https://arxiv.org/abs/1411.5018)
