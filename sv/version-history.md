# Versionshistorik - JoL-on-FHIR v0.1.0

## Versionshistorik

Den här sidan beskriver vad som har ändrats i varje version. Listan över alla publicerade versioner nås via länken i bannern överst på varje sida.

-------

### [0.1.0] — ej släppt

* Fasta kontakter flyttade från CareTeam-IG:n (version 0.9): profilerna Fast kontakt och Team, extensions, kodverk, invariant och mappning mot informationsmodellen
* Profiler och extensions har bytt prefix från RIV till Inera (till exempel IneraCareManager, id inera-care-manager)
* Profilerna refererar till Inera Core i stället för till basresurserna
* Kodsystemet Typ av CareTeam har ny canonical under `https://fhir.inera.se/ig/jol-on-fhir`
* Det som rör tjänsten (mappning mot GetCareManagers, sökning, säkerhet, användningsfall) har flyttats till 1177-on-FHIR

