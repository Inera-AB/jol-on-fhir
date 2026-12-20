# Exempel fast kontakt - JoL-on-FHIR v0.1.0

## Exempel CareTeam: Exempel fast kontakt

Profil: [Fast kontakt](StructureDefinition-inera-care-manager.md)

**status**: Active

**category**: Fast kontakt

**subject**: [Anna Andersson](file:///home/runner/work/inera-core/inera-core/output/Patient-ExamplePatient.html)

**period**: 2026-01-15 --> (pågående)

### Participants

| | | | |
| :--- | :--- | :--- | :--- |
| - | **Extension** | **Role** | **Member** |
| * |  | fast vårdkontakt | [Eva Svensson, sjuksköterska](file:///home/runner/work/inera-core/inera-core/output/PractitionerRole-ExamplePractitionerRole.html) |

**note**: 

> 

Eva Svensson är Annas fasta vårdkontakt och nås via Norra teamet.




## Resource Content

```json
{
  "resourceType" : "CareTeam",
  "id" : "ExampleCareManager",
  "meta" : {
    "profile" : ["https://fhir.inera.se/ig/jol-on-fhir/StructureDefinition/inera-care-manager"]
  },
  "status" : "active",
  "category" : [{
    "coding" : [{
      "system" : "https://fhir.inera.se/ig/jol-on-fhir/CodeSystem/typ-av-careteam-cs",
      "code" : "fast-kontakt"
    }]
  }],
  "subject" : {
    "reference" : "Patient/ExamplePatient",
    "display" : "Anna Andersson"
  },
  "period" : {
    "start" : "2026-01-15"
  },
  "participant" : [{
    "extension" : [{
      "url" : "https://fhir.inera.se/ig/jol-on-fhir/StructureDefinition/contact-via-team",
      "valueReference" : {
        "reference" : "CareTeam/ExampleManagingTeam",
        "display" : "Norra teamet"
      }
    }],
    "role" : {
      "coding" : [{
        "system" : "https://terminologitjansten.inera.se/inera-kodverksforvaltning/kodverk/kv_typ_av_fast_kontakt",
        "code" : "1",
        "display" : "fast vårdkontakt"
      }]
    },
    "member" : {
      "reference" : "PractitionerRole/ExamplePractitionerRole",
      "display" : "Eva Svensson, sjuksköterska"
    }
  }],
  "note" : [{
    "text" : "Eva Svensson är Annas fasta vårdkontakt och nås via Norra teamet."
  }]
}

```
