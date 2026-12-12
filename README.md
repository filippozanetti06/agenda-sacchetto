# Agenda Sacchetto

Pagina della web app "Agenda Sacchetto": l'agenda digitale delle prenotazioni confermate del
Ristorante Sacchetto (Zevio, VR), riempita in automatico dall'agente email.

Questo repository contiene **solo la pagina**: nessun dato e nessuna password.
I dati sono su Supabase e si vedono solo dopo l'accesso (email e password degli utenti autorizzati).
La chiave che si legge in `index.html` è la chiave pubblica di Supabase, fatta apposta per stare nelle pagine web:
la protezione dei dati è data dalle regole di accesso del database.
