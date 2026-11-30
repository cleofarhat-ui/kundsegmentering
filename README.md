# Kundsegmentering av en banks kreditkortskunder

Individuellt projekt – Cleopas Farhat

En bank har tusentals kreditkortskunder som använder kortet på olika sätt. Med K-means delar jag in ca 9 000 kunder i grupper utifrån hur de handlar, tar ut kontanter och betalar av sin skuld, så att banken kan ge rätt erbjudande till rätt kund.

**Resultat i korthet:** Fyra segment.

| Segment | Andel | Kännetecken |
|---|---|---|
| Aktiva kreditanvändare | 28 % | Handlar mycket, hög skuld, betalar sällan av allt |
| Kontantuttagare | 28 % | Tar ut kontanter på kredit, hög skuld – högst risk |
| Sällananvändare | 29 % | Låg aktivitet och låg skuld |
| Fullbetalare | 15 % | Handlar ofta och betalar nästan alltid hela skulden |

## Innehåll

| Fil | Beskrivning |
|---|---|
| `kundsegmentering.ipynb` | Hela analysen: EDA, statistiska tester, städning, K-means, tolkning och slutsats |
| `CC GENERAL.csv` | Datasetet |
| `requirements.txt` | Python-paket som behövs |

## Data

[Credit Card Dataset for Clustering](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata) från Kaggle

## Metod

1. **EDA:** fördelningar, frekvenser och korrelationer (Spearman)
2. **Statistiska tester:** Mann-Whitney U, Spearman och Kruskal-Wallis
3. **Städning:** saknade värden, orimliga frekvenser, val av 10 kolumner, log-transformering och standardisering
4. **Modell:** K-means, där antalet kluster väljs med elbow-metoden och silhouette score (k = 4)
5. **Tolkning:** klusterprofiler (median per kluster), PCA för visualisering och förslag till banken

## Köra notebooken

Kräver Python 3.10 eller senare.

```bash
pip install -r requirements.txt
```

Öppna `kundsegmentering.ipynb` i VS Code eller Jupyter, se till att `CC GENERAL.csv` ligger i samma mapp och kör alla celler (**Run All**). Det tar under en minut.
