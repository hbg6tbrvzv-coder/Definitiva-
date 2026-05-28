G12 Money — Rebuilt Fineco v1.5 Saldo Conto Nascosto

Correzione principale:
- “Riserva” diventa “Saldo conto nascosto”.
- Saldo conto iniziale default = 3600 €.
- I 3600 € includono già lo stipendio di maggio.
- Da lì il saldo si aggiorna così:
  saldo conto nascosto =
    3600 €
    + stipendi futuri dal 23/06/2026 in poi
    - spese contabilizzate
    - spese fisse contabilizzate

Carta credito:
- non scala dal saldo alla data acquisto.
- scala solo alla data contabile: 10 del mese successivo.

Spese fisse:
- frequenza: mensile, bimestrale, trimestrale, semestrale, annuale.
- fine opzionale: fino al giorno/mese/anno.
- logica a mese, non a giorno rigido.

Default:
- Saldo conto iniziale: 3600 €
- Data saldo iniziale: 28/05/2026
- Primo stipendio futuro: 23/06/2026
- Stipendio ciclo: impostabile, default 3100 €
- Password default saldo: G12
