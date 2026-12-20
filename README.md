# JoL-on-FHIR

Ineras kliniska domän-IG i FHIR R5: kliniska profiler och mappning mot informationsmodellen. Första informationsmängd är Fasta kontakter (CareTeam), flyttad från [CareTeam-IG:n](https://github.com/tobiasblom/Inera-FHIR-CareTeam/tree/feature/careteam).

- CI-bygge: https://inera-ab.github.io/jol-on-fhir
- Canonical: `https://fhir.inera.se/ig/jol-on-fhir`
- Paket: `inera.fhir.jol-on-fhir`
- Beroende: [Inera Core](https://github.com/Inera-AB/inera-core) (`inera.fhir.inera-core`)

## Plats i Ineras IG-struktur

| Skikt | IG | Innehåll |
|---|---|---|
| Tjänst | [1177-on-FHIR](https://github.com/Inera-AB/1177-on-fhir) | Urval av profiler, mappning mot tjänstekontrakt, tjänstens tillämpning av regelverk |
| Klinisk domän | **JoL-on-FHIR** (detta repo) | Kliniska profiler och mappning mot informationsmodell |
| Grunddata | [Inera Core](https://github.com/Inera-AB/inera-core) | Patient, Practitioner, PractitionerRole, Organization, HealthcareService |

## Bygga lokalt

Inera Core behöver finnas i paketcachen, vilket den gör när Inera Core 0.1.0 är släppt.

```sh
sushi .
java -jar input-cache/publisher.jar -ig ig.ini -tx https://tx.fhir.org/r5
```
