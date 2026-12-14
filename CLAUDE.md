# CLAUDE.md – Agenda Sacchetto (web app)

Web app dell'agenda digitale del Ristorante Sacchetto. Fa parte del progetto "agente email":
il contesto completo (persone, regole, infrastruttura) è nel `CLAUDE.md` del repository privato
`filippozanetti06/agente-email-sacchetto` – leggilo prima di lavorare qui, se è clonato accanto a questo.

- Scrivi a Filippo in italiano, con passaggi numerati quando deve fare qualcosa lui.
- **Questo repository è pubblico**: niente segreti, token, password o dati di clienti nei file.
  La chiave Supabase in `index.html` è quella pubblica ("publishable"): i dati sono protetti dalle regole RLS.
- Tutto sta in `index.html` (HTML + CSS + JavaScript, senza build), più `manifest.json` e le icone.
- Pubblicazione: push su `main` → GitHub Pages (https://filippozanetti06.github.io/agenda-sacchetto/).
  Sui telefoni la versione nuova si vede dopo 5-10 minuti, chiudendo del tutto l'app sulla Home e riaprendola.
- Dati: progetto Supabase "Agenda Sacchetto" (`vagmodfsifgnkcpbfnup`), tabelle `eventi`, `richieste`, `membri`;
  funzione edge `agenda` (sorgente nel repository dell'agente, cartella `agenda/`).
  Non toccare il progetto Supabase "Assegnazione Tavoli".
- Prima di pubblicare controlla l'aspetto con uno screenshot a 390×844 (iPhone), usando dati finti al posto di Supabase.
  Filippo tiene molto all'aspetto: alto contrasto, parte in alto compatta, barra in basso sempre in fondo,
  niente testi tagliati, tutto in italiano.
- Annota i cambiamenti importanti nel `DIARIO.md` del repository dell'agente.
