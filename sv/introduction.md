# Inledning - JoL-on-FHIR v0.1.0

## Inledning

JoL-on-FHIR är en kravspecifikation för hur klinisk information uttrycks med HL7 FHIR. Kraven uttrycks både genom maskintolkbara FHIR-artefakter, såsom profiler, ValueSets och CodeSystems, och genom kompletterande dokumentation. En implementation behöver följa båda.

### Läsanvisning

Varje informationsmängd har en egen meny med:

* en översikt över informationsmängden
* **Informationsunderlag**, det informatiska underlag som ligger till grund för profileringen
* **Mappning mot informationsmodellen**, hur informationsmodellen har realiserats med FHIR-resurser och profiler
* **Regler för informationen**, regler som inte kan uttryckas i profilerna

Under **Artefakter** finns profiler, extensioner, kodverk och exempel.

Hur informationen hämtas, vilka sökparametrar som gäller, säkerhet och felhantering beskrivs i respektive tjänste-IG, till exempel [1177-on-FHIR](https://fhir.inera.se/ig/1177-on-fhir).

### Kravnivåer

* **SKA** anger ett krav som måste uppfyllas.
* **BÖR** anger en rekommendation. Avsteg kan göras om det finns goda skäl.
* **KAN** anger något som är tillåtet men inte krävs.

### Must Support

För element som är markerade med flaggan **S** (Must Support) i profilerna gäller följande:

* **Producenten** SKA skicka elementet om informationen finns i källsystemet.
* **Mottagaren** SKA kunna ta emot elementet och använda det enligt sitt syfte.

En tjänste-IG kan precisera vad Must Support innebär i tjänsten.

Element som saknar markeringen Must Support KAN förekomma i en instans, men mottagaren får bortse från dem. Element med minsta kardinalitet 1 SKA alltid finnas, oavsett markering.

