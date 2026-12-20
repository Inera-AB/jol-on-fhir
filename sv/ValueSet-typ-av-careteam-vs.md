# Urval typ av CareTeam - JoL-on-FHIR v0.1.0

## ValueSet: Urval typ av CareTeam 

 **References** 

* [Fast kontakt](StructureDefinition-inera-care-manager.md)
* [Team](StructureDefinition-inera-managing-team.md)

### Logisk definition (CLD)

 

### Expansion

-------

 [Beskrivning av ovanstående tabell(er)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "typ-av-careteam-vs",
  "url" : "https://fhir.inera.se/ig/jol-on-fhir/ValueSet/typ-av-careteam-vs",
  "version" : "0.1.0",
  "name" : "TypAvCareTeamVS",
  "title" : "Urval typ av CareTeam",
  "status" : "active",
  "experimental" : false,
  "date" : "2026-12-20T10:00:43+00:00",
  "publisher" : "Inera AB",
  "contact" : [{
    "name" : "Inera AB",
    "telecom" : [{
      "system" : "url",
      "value" : "https://www.inera.se"
    }]
  }],
  "description" : "ValueSet som innehåller tillåtna typer av CareTeam.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "https://fhir.inera.se/ig/jol-on-fhir/CodeSystem/typ-av-careteam-cs"
    }]
  }
}

```
