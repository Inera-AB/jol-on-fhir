# Fasta kontakter - JoL-on-FHIR v0.1.0

## Fasta kontakter

Med **fast kontakt** avses en namngiven person inom vård eller omsorg som har tilldelats en samordnande roll för en patient eller omsorgstagare i syfte att skapa trygghet och kontinuitet. Begreppet används i informationsmodellen som ett övergripande begrepp för olika typer av fasta kontakter, till exempel fast vårdkontakt, fast läkarkontakt och fast omsorgskontakt i hemtjänsten.

### Innehåll

Informationsmängden omfattar:

* vilken typ av fast kontakt det är
* den person som är utsedd till fast kontakt, och personens befattning
* vård- eller omsorgsgivare och enhet där uppdraget som fast kontakt finns
* team som är kopplat till den fasta kontakten, när det är relevant
* kontaktvägar och kontakttider

### Profiler

| | | |
| :--- | :--- | :--- |
| [Fast kontakt](StructureDefinition-inera-care-manager.md) | CareTeam | Relationen mellan en invånare och en namngiven personal med samordnande funktion |
| [Team](StructureDefinition-inera-managing-team.md) | CareTeam | Ett vård- eller omsorgsteam, som också kan vara kontaktväg för en fast kontakt |

Invånare, personal och organisationer uttrycks med profilerna i [Inera Core](https://fhir.inera.se/ig/inera-core).

### Status

Informationsmängden är ett utkast. Den togs fram i CareTeam-IG:n (version 0.9) och har flyttats hit när Ineras FHIR-specifikationer delades upp i tjänst, klinisk domän och grunddata.

### Tjänster som använder informationsmängden

* [1177-on-FHIR](https://fhir.inera.se/ig/1177-on-fhir), för presentation av fasta kontakter för invånare (Sammanhållen planering på 1177)

