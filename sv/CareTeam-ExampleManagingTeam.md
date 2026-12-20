# Exempelteam - JoL-on-FHIR v0.1.0

## Exempel CareTeam: Exempelteam

Profil: [Team](StructureDefinition-inera-managing-team.md)

**identifier**: `https://example.org/fhir/sid/team-id`/TEAM-SOLROSEN-NORRA

**status**: Active

**category**: Team

**name**: Norra teamet

### Participants

| | |
| :--- | :--- |
| - | **Member** |
| * | [Eva Svensson, sjuksköterska](file:///home/runner/work/inera-core/inera-core/output/PractitionerRole-ExamplePractitionerRole.html) |

**managingOrganization**: [Vårdcentralen Solrosen (urn:oid:1.2.752.29.4.19#SE2321000016-VC123)](file:///home/runner/work/inera-core/inera-core/output/Organization-ExampleOrganization.html)

**telecom**: ph: 010-123 45 67

**note**: 

> 

Teamets telefonnummer används för kontakt med medarbetare i teamet.




## Resource Content

```json
{
  "resourceType" : "CareTeam",
  "id" : "ExampleManagingTeam",
  "meta" : {
    "profile" : ["https://fhir.inera.se/ig/jol-on-fhir/StructureDefinition/inera-managing-team"]
  },
  "identifier" : [{
    "system" : "https://example.org/fhir/sid/team-id",
    "value" : "TEAM-SOLROSEN-NORRA"
  }],
  "status" : "active",
  "category" : [{
    "coding" : [{
      "system" : "https://fhir.inera.se/ig/jol-on-fhir/CodeSystem/typ-av-careteam-cs",
      "code" : "team"
    }]
  }],
  "name" : "Norra teamet",
  "participant" : [{
    "member" : {
      "reference" : "PractitionerRole/ExamplePractitionerRole",
      "display" : "Eva Svensson, sjuksköterska"
    }
  }],
  "managingOrganization" : [{
    "reference" : "Organization/ExampleOrganization"
  }],
  "telecom" : [{
    "extension" : [{
      "url" : "https://fhir.inera.se/ig/jol-on-fhir/StructureDefinition/contact-point-availability",
      "valueAvailability" : {
        "availableTime" : [{
          "daysOfWeek" : ["mon", "tue", "wed", "thu", "fri"],
          "availableStartTime" : "08:00:00",
          "availableEndTime" : "16:00:00"
        }]
      }
    }],
    "system" : "phone",
    "value" : "010-123 45 67"
  }],
  "note" : [{
    "text" : "Teamets telefonnummer används för kontakt med medarbetare i teamet."
  }]
}

```
