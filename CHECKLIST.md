# Thesis Checklist

[ITA]

---

## 1. Paper-review (ottobre 2026) - FASE 1

- [ ] fondamenti e definizioni teoria dei giochi (equilibri, payoff ecc)
- [ ] introduzione quantum game theory e paper fondativi (ad es. Meyer, EWL, ...)
- [ ] formalismo "quantum information" e proprietà matematiche (q. operators <-> q. strategies)
- [ ] formulazione classica giochi base e variante quantistica
- [ ] lettura paper di critica al modello EWL -> non effettivo vantaggio quantistico

### Incontro con G. Ferrannini per definire più precisamente l'obiettivo della tesi, focalizzandoci su giochi a informazione incompleta e scelta BoS game da implementare

## 2. Studio e implementazione 2-players game (novembre 2026) - FASE 2

- [ ] ripasso disuguaglianza di Bell, relazione tra non-località e gioco Bayesiano
- [ ] studio preliminare gioco CHSH (da piattaforma IBM)
- [ ] studio di 3 paper fondamentali: *Brunner-Linden 2012*, *Pappa et al. 2015*, *Kaur-Kumar 2020*
- [ ] implementazione su AER di: CHSH, Bayesian BoS 2-players (versione Pappa et al.), Bayesian BoS 2-players al variare del grado di entanglement
- [ ] implementazione su IQM Lagrange di: Bayesian BoS 2-players (versione Pappa et al.), Bayesian BoS 2-players al variare del grado di entanglement

## 3. Estensione a 3-players, design circuito e implementazione (dicembre 2026) - FASE 3

- [ ] studio paper *Situ-Zhang 2016*, *Bolonek-Lason 2017*
- [ ] design circuito 3-players BoS game
- [ ] implementazione su AER
- [ ] implementazione su IQM Lagrange, mappando su più coppie di qubit e valutando migliore fidelity
- [ ] eventuale confronto con altri paper che implementano giochi simili

## 4. Analisi, discussione, considerazioni (dicembre 2026 - gennaio 2027) - FASE 4

- [ ] valutazione differenze tra: teoria vs simulatore ideale vs hardware reale (potrebbe essere interessante soprattutto al variare del grado di entanglement)
- [ ] valutazione sul numero di shots necessari su Lagrange, robustezza al rumore etc.
- [ ] analisi tipo: RMSD, eventuali variazioni di equilibri, fidelity, error correction(?)
- [ ] conferma che gli equilibri trovati siano equilibri con SDP(?)
- [ ] altre considerazioni, rimandi ad altri paper, applicazioni, etc.

## 5. Scrittura tesi (gennaio 2027 - febbraio 2027) - FASE 5

- [ ] poco da spiegare, qui bisogna scrivere

## 6. Conclusioni e revisione finale (entro 18/02/2027) - FASE CONCLUSIVA

- [ ] ...

---

## Note

- la fidelity dello stato GHZ e quindi il gioco 3-players è sicuramente inferiore rispetto allo stato di Bell che serve nel gioco 2-players
- nel paper di Kaur-Kumar ci sono più variazioni del gioco (ad es. BoS+Chicken, ...), valutare se implementare e analizzare anche queste
- ...
