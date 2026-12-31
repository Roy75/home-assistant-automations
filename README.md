<p align="center">
  <img src="images/banner.jpg" alt="Home Assistant automations van Kobra Smart Home">
</p>

<p align="center">
  <a href="https://www.youtube.com/@kobrasmarthome"><img src="https://img.shields.io/badge/YouTube-Kobra%20Smart%20Home-red?logo=youtube&logoColor=white" alt="YouTube"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/licentie-MIT-blue" alt="Licentie: MIT"></a>
  <a href="https://ko-fi.com/roy75ha"><img src="https://img.shields.io/badge/Ko--fi-Trakteer%20op%20koffie-ff5e5b?logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
</p>

Simpele Home Assistant automations bij mijn korte YouTube-filmpjes, met de YAML klaar om te kopiëren.

## Overzicht

| Automation | Wat doet hij? | Filmpje |
|---|---|---|
| [Ganglamp bij beweging](#ganglamp-bij-beweging) | Lamp aan bij beweging in het donker, daarna vanzelf uit | [Bekijk](https://youtube.com/shorts/uVq-2DZ6818) |
| [Achterdeur nog open](#achterdeur-nog-open) | Melding om 22:00 als de deur nog openstaat | Volgt |
| [Was is klaar](#was-is-klaar) | Melding zodra de wasmachine klaar is | Volgt |

## Zo gebruik je ze

1. Open het YAML-bestand en klik rechtsboven op het kopieericoon.
2. Ga in Home Assistant naar **Instellingen → Automatiseringen & scènes → Automatisering maken** en begin met een lege automatisering.
3. Klik op de drie puntjes rechtsboven en kies **Bewerken in YAML**.
4. Vervang alles door de gekopieerde YAML.
5. Pas de entiteiten aan naar die van jezelf en sla op.

Je eigen entiteiten vind je bij **Instellingen → Apparaten & diensten → Entiteiten**.

## Ganglamp bij beweging

<img src="images/ganglamp.jpg" width="200" align="right" alt="Ganglamp bij beweging">

**[Bekijk de YAML](automations/ganglamp.yaml)**

- **Wanneer:** er is beweging in de gang
- **Als:** de zon is onder
- **Dan:** de lamp gaat aan, en uit na 2 minuten zonder beweging

**Nodig:** een bewegingssensor en een slimme lamp

**Aanpassen:** `binary_sensor.gang_beweging`, `light.gang` en eventueel de tijd `00:02:00`

Is er binnen die 2 minuten opnieuw beweging, dan begint de tijd opnieuw.

<br clear="right">

## Achterdeur nog open

<img src="images/achterdeur.jpg" width="200" align="right" alt="Achterdeur nog open">

**[Bekijk de YAML](automations/achterdeur.yaml)**

- **Wanneer:** het is 22:00 uur
- **Als:** de achterdeur staat open
- **Dan:** je krijgt een melding op je telefoon

**Nodig:** een deursensor en de Home Assistant-app op je telefoon

**Aanpassen:** `binary_sensor.achterdeur`, `notify.mobile_app_telefoon` en het tijdstip

De automation kijkt één keer per avond. Gaat de deur na 22:00 open, dan krijg je geen melding. Hij werkt ook voor ramen en de garagedeur.

<br clear="right">

## Was is klaar

<img src="images/wasmachine.jpg" width="200" align="right" alt="Was is klaar">

**[Bekijk de YAML](automations/wasmachine.yaml)**

- **Wanneer:** de machine gebruikt 5 minuten lang minder dan 5 watt
- **Als:** er is iemand thuis
- **Dan:** je krijgt een melding op je telefoon

**Nodig:** een slimme stekker die stroom meet en geschikt is voor het vermogen van je wasmachine, en de Home Assistant-app op je telefoon

**Aanpassen:** `sensor.wasmachine_vermogen`, `notify.mobile_app_telefoon` en de grens van 5 watt

Elke machine is anders. Kijk in de geschiedenis van je stekker wat die van jou na het wassen nog verbruikt, en zet de grens daar net boven. Is er niemand thuis als de was klaar is, dan komt er ook later geen melding.

<br clear="right">

## Meer van Kobra

- [Kobra Glass](https://github.com/Roy75/kobra-glass): een dashboard voor je telefoon met matglas en bewegend weer.
- [Kobra Black](https://github.com/Roy75/kobra-black): een echt zwart thema voor Home Assistant.

<p align="center">
  <a href="https://youtube.com/shorts/0J3ys6CCReg"><img src="images/video-sneeuw.jpg" width="560" alt="Mijn dashboard sneeuwt mee, bekijk het filmpje op YouTube"></a>
</p>

## Vraag of idee?

Maak een [issue](https://github.com/Roy75/home-assistant-automations/issues) aan of laat een reactie achter onder het filmpje.

## Licentie

[MIT](LICENSE): je mag alles vrij gebruiken en aanpassen.
