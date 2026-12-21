TOMS GARAGE v1.10.16 - INSTALLATION (GitHub Pages)

VIGTIGT: Udgiv ikke appen, før adgangskontrollen er konfigureret og testet.

1. Tag backup af din Supabase-database (inkl. alle relevante tabeller).
2. Supabase > Authentication > Users: Opret din ENESTE bruger med e-mail og adgangskode.
   Deaktiver selvregistrering (Allow new users to sign up) under Auth-indstillinger.
3. Åbn toms_garage_security.sql og erstat EJER_EMAIL_HER med brugerens præcise e-mail.
4. Kør SQL-scriptet i Supabase SQL Editor. Det stopper, hvis en forventet tabel mangler.
   Det erstatter eksisterende policies på syv tabeller og ændrer deres adgangsrettigheder.
5. Kontrollér at cars har kolonnerne internal_no og box (fra tidligere SQL-migration).
6. Test login og alle funktioner i appen samt at anonym adgang til Supabase Data API afvises.
   Kontrollér også eventuelle øvrige tabeller, views, funktioner og Storage-buckets.
7. Opret et public GitHub-repository, upload index.html til roden.
8. Settings > Pages > Deploy from a branch > main > /(root) > Save.
9. Åbn https://DIT-BRUGERNAVN.github.io/DIT-REPOSITORY/

Ingen service_role/secret-key må placeres i HTML eller GitHub.
Den eksisterende Supabase publishable key i HTML er offentlig og kræver korrekt RLS.
SQL-scriptet er lavet til én bestemt Auth-bruger, ikke alle registrerede brugere.
Hvis du senere tilføjer tabeller eller RPC-funktioner, skal adgangskontrollen vurderes igen.
JSON-backup indeholder ikke internal_no eller box efter dit tidligere ønske.

Version 1.10.15: Status kan igen vælges i Produktdata. Solgt kræver Registrer salg.

Version 1.10.16: Placering fjernet fra UI og Supabase-payload. Kolonnen kan slettes separat.
