# Hem - JoL-on-FHIR v0.1.0

## Hem

### JoL-on-FHIR

JoL-on-FHIR är Ineras kliniska domän-IG. Den beskriver klinisk information med FHIR-profiler och visar hur profilerna motsvarar informationsmodellen. IG:n beskriver informationen, inte hur en viss tjänst utbyter den. Det beskrivs i tjänste-IG:er som [1177-on-FHIR](https://fhir.inera.se/ig/1177-on-fhir), som väljer vilka profiler de stöder.

-------

### Informationsmängder

| | | |
| :--- | :--- | :--- |
| [Fasta kontakter](fasta-kontakter.md) | [Fast kontakt](StructureDefinition-inera-care-manager.md),[Team](StructureDefinition-inera-managing-team.md) | Utkast |

Fler informationsmängder, till exempel Condition och Observation, läggs till efter hand.

-------

### Plats i Ineras IG-struktur

* **Tjänste-IG:er** (till exempel 1177-on-FHIR) plockar de profiler som ska stödjas och beskriver mappning mot tjänstekontrakt och tjänstens tillämpning av regelverk.
* **JoL-on-FHIR** (denna IG) beskriver klinisk information och mappningen mot informationsmodellen.
* **[Inera Core](https://fhir.inera.se/ig/inera-core)** beskriver grunddata: Patient, Practitioner, PractitionerRole, Organization och HealthcareService. Profilerna i JoL-on-FHIR refererar till Inera Core.

-------

### Terminologi

IG:n använder följande kodverk:

* **Kv typ av fast kontakt** (OID 1.2.752.129.5.1.69), som förvaltas av Inera och finns i [Ineras terminologitjänst](https://www.inera.se/tjanster/alla-tjanster-a-o/terminologitjanst-for-nationell-e-halsa/).
* **Typ av CareTeam**, som definieras i denna IG och skiljer en fast kontakt från ett team.

-------

### Beroenden

* HL7 FHIR R5 (5.0.0)
* [Inera Core](https://fhir.inera.se/ig/inera-core) (`inera.fhir.inera-core`)

