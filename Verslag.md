# 4 Verslag
Iedereen werkt samen in het verslag, en elke voorbeeld rol schrijft hun eigen sectie. De projectmanager voorziet de template, een voobeeld vind je hieronder. Als er zaken niet gelukt zijn, beschrijf je ook wat je geprobeerd hebt en waar je denkt dat de oorzaak van het probleem ligt.

[Inleiding](#41-inleiding)<br/>
[Architectuur](#42-architectuur-en-threat-model-architect)<br/>
[Infrastructuur](#43-infrastructuur-setup-infrastructure-engineer)<br/>
[Development](#44-development-developer)<br/>
[Security](#45-security-validatie-security-expert)<br/>
[DevOps](#46-devops-pipeline-devops-expert)<br/>
[Red Team](#47-is-pentest-resultaten-attacker)<br/>
[Conclusie](#48-hoe-conclusie-projectmanager)


## 4.1 Inleiding
* Doel van het project
* Teamleden en rollen

### Doel van het project
Samen werken aan een uiterst veilige web messaging applicatie waarmee gebruikers berichten kunnen uitwisselen die worden versleuteld met onbreekbare One-Time-Pad encryptie. Naast de hoge mate van beveiliging biedt de app de mogelijkheid dat verschillende gebruikers kunnen inloggen en eenvoudig met elkaar kunnen communiceren via een overzichtelijke interface. Elke gebruiker kan een account aanmaken, veilig inloggen en versleutelde berichten sturen en ontvangen naar andere geregistreerde gebruikers.

### Aanpak
In deze opdracht passen we op een holistische manier toe wat we geleerd hebben in de cursus Software Security, met uitschieters naar cryptografie.<br/>
De focus ligt op:
* secure development
* defensieve beveiliging
* het praktisch toepassen van ASVS L3.

Hierbij is het belangrijk dat de functionaliteit bewust zeer simpel mag blijven: het draait vooral om veiligheid, niet om gebruiksvriendelijkheid.

### Rolverdeling
| team | verantwoordelijkheid | leden |
| --- | --- | --- |
| Project manager | Coördineert het team, zorgt voor tijdsplanning, rapportage, en communicatie met de docent. Beheert een shared document (bijv. Notion, Google Drive, of GitHub Wiki) waar alle teamdocumenten, bestanden, en de structuur van het verslag worden gedeeld. Zorgt voor een duidelijke mappenstructuur voor code, screenshots, en rapporten. | Backslash, rxkz |
| Aanvaller | Probeert de applicatie te hacken (pentesting) en rapporteert kwetsbaarheden | BMW, steakfriet, sysgerm |
| Architect | Bepaalt de architectuur, technologiekeuzes, en maakt een threat model. Samen met de projectmanager moet de architect ervoor zorgen dat het project haalbaar is (er zijn tijds- en budgetrestricties), en mag deze in samenspraak met de docent vereiste laten vallen indien dat niet het geval is. | MM443, adb_04 (**verantwoordelijke**) |
| Ontwikkelaar | Bouwt de applicatie zodat die functioneel doet wat ze moet doen. | Hamid2077, Ilyas, Smix4444, raja, xruby, BMW (**verantwoordelijke**) |
| Security expert | Zorgt, in samenwerking met de developer en de infrastructure engineer, dat de applicatie voldoet aan ASVS L3 waar mogelijk. Deze persoon documenteert ook eventuele uitzonderingen. Assisteerd bij gevondne issues. De security expert is eindverantwoordelijk voor de veiligheid van de applicatie. | Nick, Marnix, steakfrit, sysgerm, magma (**verantwoordelijke**) |
| Infrastructure engineer | Beheert de server, zet de applicatie live, en configureert de omgeving. Deze rol communiceert met de docent om de infrastructuur opgezet te krijgen. | SnuifDuif, (**verantwoordelijke**) Koffierombouts, ItsMrJason, Michiel |
| DevOps Expert | Zorgt voor de CI/CD-pipeline, SAST-scanning, en automatisering. Onderzoekt of automatische deployments naar de server mogelijk zijn, in samenwerking met de infrastructure engineer. | Michiel, itsmrcjason_, koffierombouts, SnuifDuif (**verantwoordelijke**) |
| Docent | Zorgt voor een server en zet samen met de infrastructuur engineer een VM of LXC-container op. Plaatst het HTTPS-certificaat op een afgesproken locatie. Fungeert als eindklant en kan vereisten verduidelijken waar nodig. | md_ap |

## 4.2 Architectuur en Threat Model (Architect)
* Architectuurdiagram + uitleg.
* Threat model (screenshots+ uitleg)

### architectuur
<img src="info/Architectuurdiagram_v1.drawio.png" width=75% height=75% />

## 4.3 Infrastructuur Setup (Infrastructure Engineer)
* Hoe is de server/VM geconfigureerd?
* Hoe is HTTPS opgezet?
* Screenshots SSH-toegang, firewall-regels, etc.
## 4.4 Development (Developer)
* Gebruikte technologieën
* Korte uitleg van de structuur van de code
## 4.5 Security Validatie (Security Expert)
* ASVS L3 checklist (wat is wel/niet gehaald?).
* Uitzonderingen
## 4.6 DevOps Pipeline (DevOps Expert)
* Beschrijving van de CI/CD-pipeline.
* SAST-resultaten (screenshots + uitleg)
* is automatische deployment gelukt? Zo nee, waarom niet?
## 4.7 Pentest Resultaten (Attacker)
* Welke tests heb je uitgevoerd?
* Welke kwetsbaarheden zijn gevonden?
* zijn ze opgelost?
## 4.8 Hoe Conclusie (Projectmanager)
* Welke samenwerkingstools heb je voorgesteld?
* Wat ging goed/mis?
* Lessons learned.