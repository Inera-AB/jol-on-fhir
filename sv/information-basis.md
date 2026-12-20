# Informationsunderlag - JoL-on-FHIR v0.1.0

## Informationsunderlag

Informationsmängden bygger på det informatikarbete som genomförts för informationsmängden **Fasta kontakter** inom uppdraget Sammanhållen planering på 1177.

Det informatiska underlaget beskriver begrepp, informationsbehov och informationsstruktur för fasta kontakter. JoL-on-FHIR realiserar relevanta delar av detta underlag med HL7 FHIR.

De fullständiga begrepps- och informationsmodellerna återges inte här. I stället hänvisas till de informatiska leveranser som ligger till grund för profileringen.

| | | |
| :--- | :--- | :--- |
| **[Informationsspecifikation för fasta kontakter](https://inera.atlassian.net/wiki/spaces/KINT/pages/6147702867/Informationsspecifikation+f+r+fasta+kontakter)** | 1.0, 2026-12-10 | Specifikation av informationsmängden fasta kontakter. |
| **Fasta kontakter – Begrepps- och informationsmodell** | 1.1, 2025-12-04 | Begreppsmodell, definitioner samt informationsmodell med klasser, attribut, datatyper, identifierare och kodverk. |
| **Fasta kontakter – Sammanfattande dokument för informatikarbetet i projekt Sammanhållen planering** | 1.1, 2025-12-04 | Bakgrund, beskrivning av olika typer av fasta kontakter, informationsbehov, kartläggning av regional förmåga och övergripande teknisk inriktning. |

### Källor

Informationsspecifikationen finns publicerad på Ineras Confluence: [Informationsspecifikation för fasta kontakter](https://inera.atlassian.net/wiki/spaces/KINT/pages/6147702867/Informationsspecifikation+f+r+fasta+kontakter).

Informationsmodellen och det sammanfattande dokumentet finns publicerade på Ineras samarbetsyta för [Fasta kontakter](https://inera.atlassian.net/wiki/spaces/SP1177/pages/5323817048/Fasta+kontakter).

### Hur underlaget används

* [Mappning mot informationsmodellen](mappings.md) beskriver hur informationsmodellen har realiserats med FHIR-resurser och profiler, samt designbeslut och avvikelser.
* Hur tjänstekontraktet GetCareManagers motsvaras av profilerna beskrivs i [1177-on-FHIR](https://fhir.inera.se/ig/1177-on-fhir/mapping-getcaremanagers.html).

