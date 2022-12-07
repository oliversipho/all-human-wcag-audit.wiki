# Problemen webpagina AVV Swift

Zoals te zien is op de bovenstaande screenshots zijn er een aantal punten in de webpagina die verbeterd kunnen worden.
De volgende punten moeten aangepast worden:
1. De afbeeldingen hebben geen alt attribuut, dit betekend dat voor mensen die gebruik maken van een screen reader er niet duidelijk is wat er op de afbeelding te zien is of wat het doel van de afbeelding is. Hierdoor wordt er informatie gemist.
2. Niet alle links in de webpagina zijn toegankelijk, dit betekent dat gebruikers van de webpagina die op ondersteunde of alternatieve wijze gebruik maken van de pagina niet alle links zouden kunnen vinden/openen.
3. Tussen de kleuren van de achter- en voorgrond zit te weinig contrast, dit betekent dat mensen met visuele beperkingen dit mogelijk niet zouden kunnen lezen.
4. In de html staat niet in welke taal de webpagina geschreven is. Dit zorgt ervoor dat screen readers ervan uit gaan dat de webpagina is geschreven in de standaardtaal naar voorkeur van de gebruiker, als de taal dan niet overeenkomt kan de screen reader mogelijk de tekst niet correct voorlezen.

De oplossingen in code per aandachtspunt:
1. Per afbeelding een alt attribuut toevoegen <pre><code><img src="..." alt="...">.<pre><code>
2. Zelfde oplossing als voor het bovenstaande probleem (een alt toevoegen), zodat het duidelijk is wat/waarvoor deze links dienen.
3. De kleuren aanpassen zodat het contrast beter zichtbaar is.
4. Om een taal aan de pagina toe te voegen de volgende code gebruiken: html lang="nl"