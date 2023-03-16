# Technisch Ontwerp
Ons technisch design bestaat uit beschrijvende teksten en ondersteunende images, schetsen of (UML)diagrammen waarop wij de verschillende technische oplossingen uitlegt. Het doel van dit project is het creëren van meerdere Augmented Reality (AR) games voor Android-gebruikers. Het spel moet gebruikmaken van de AR-functionaliteit op mobiele apparaten, moet worden ontwikkeld in Unity & maakt gebruik van GPS voor User Location.

## Release
Voor de klant wordt er een apparte map aan .zip file aan gemaakt met alle files die hun nodig hebben voor het gebruik en desnoods het Uploaden naar de playstore. Zoals een .ABB file, .zip file met alles symbols/images en een APK file. Ook wordt er hierbij een document bijgeleverd over hoe je een game op de playstore krijgt.

## GPS System

De variabelen ```RealInit```, ```RealCurrentPosition``` en ```FakeCurrentPosition``` zijn allemaal Vector2 variabelen die de locatie van de speler op verschillende manieren opslaan. ```RealInit``` slaat de initiële GPS-coördinaten op van waar de speler zich bevond toen de app werd gestart. ```RealCurrentPosition``` slaat de huidige GPS-coördinaten van de speler op en ```FakeCurrentPosition``` bevat de coördinaten die gebruikt worden om de positie van de speler in de virtuele omgeving te bepalen.

De ```Scale``` variabele wordt gebruikt om de afstand tussen de werkelijke locatie van de speler en de locatie in de virtuele omgeving te verkleinen of vergroten.

Er zijn ook variabelen zoals ```isFakingLocation```, ```FailedText``` en ```PositionText``` die dienen om het testen van de app te ondersteunen en te rapporteren over de locatiegegevens.

In de ```Start()``` methode wordt de GPS-functionaliteit van het apparaat geactiveerd en wordt het kompas geactiveerd.

De ```UpdatePosition()``` methode bevat failsafes die ervoor zorgen dat de locatiegegevens correct worden weergegeven. Als de app de GPS-locatie van het apparaat gebruikt, controleert de methode of GPS is ingeschakeld en of de locatie wordt geïnitialiseerd. Als er geen locatie is, of als de initialisatie mislukt, wordt de juiste tekst in het ```FailedText``` object weergegeven. Als de GPS-locatie correct is geïnitialiseerd, wordt de huidige locatie van de speler bepaald en bijgehouden. Als ```isFakingLocation``` ```true``` is, worden de locatiegegevens nep gemaakt voor het testen.

De ```SetLocation()``` methode wordt gebruikt om de positie van de speler in de virtuele omgeving te bepalen. De GPS-coördinaten van de speler worden omgezet in Vector2 objecten, en vervolgens wordt de ```FakeCurrentPosition``` bepaald aan de hand van de initiële locatie en de huidige locatie van de speler, met behulp van de ```Scale``` variabele. Tot slot wordt de ```transform.position``` van het ```GameObject``` waarop het script is bevestigd, ingesteld op de virtuele locatie van de speler.

In de ```Update()``` methode wordt de ```UpdatePosition()``` methode opgeroepen om de locatiegegevens te actualiseren.

```mermaid
---
title: GPS System
---
classDiagram
    class GPSSystem
    GPSSystem : +Vector2 RealInit
    GPSSystem : +Vector2 RealCurrentPostion
    GPSSystem : +Vector2 FakeCurrentPostion
    GPSSystem : +float Scale
    GPSSystem : +bool isFakingLocation
    GPSSystem : +Text FailedText
    GPSSystem : +Text PositionText
    GPSSystem : +Start()
    GPSSystem : +UpdatePosition()
    GPSSystem : +SetLocation(float latitude, float longitude)
    GPSSystem : +Update()
```