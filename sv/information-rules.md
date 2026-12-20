# Regler för informationen - JoL-on-FHIR v0.1.0

## Regler för informationen

Följande regler gäller informationen om fasta kontakter men kan inte uttryckas i profilerna. De gäller oavsett vilken tjänst som utbyter informationen.

### Fasta kontakter

* **Fast läkarkontakt:** En patient SKA ha högst en fast läkarkontakt i svaret från en producent.
* **Sammanlänkade identiteter:** Om producenten har information om samma person under flera sammanlänkade identiteter, till exempel personnummer och reservnummer, SKA informationen sammanställas för personen.
* **Skyddade personuppgifter:** Information om medarbetare med skyddade personuppgifter SKA inte lämnas ut när det inte är tillåtet.
* **Kommentarer:** Endast kommentarer som får visas för invånaren anges i `note`. Interna kommentarer som bara är avsedda för vård- och omsorgspersonal förmedlas inte.

### Organisation

`PractitionerRole.organization` SKA referera till den mest specifika organisation där uppdraget som fast kontakt finns, i ordningen vårdutförande enhet, vård- eller omsorgsenhet och vård- eller omsorgsgivare. Överordnade organisationer anges med `Organization.partOf`.

### Kontaktvägar och kontakttider

* **Kontakttider:** Tider som har en angiven period gäller före tider utan period. Angivna perioder för samma kontaktväg SKA inte överlappa.
* **Kontaktvägar:** Det är frivilligt att förmedla kontaktvägar för den fasta kontakten, teamet och organisationerna, men informationen BÖR innehålla minst en kontaktväg på någon av dessa nivåer. Kontaktvägen BÖR anges direkt på den fasta kontakten (`CareTeam.telecom`), även när den går till ett team, till exempel ett gemensamt telefonnummer för teamet. Bara när det inte är möjligt BÖR kontaktvägen anges på teamet och den fasta kontakten kopplas till teamet med extensionen [Kontakt via team](StructureDefinition-contact-via-team.md).

