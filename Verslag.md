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

### 4.6.1 Beschrijving van de CI/CD-pipeline
Voor de ontwikkeling van de **VerySecureApp** is er gekozen voor een geautomatiseerde CI/CD-pipeline (Continuous Integration & Continuous Deployment) met behulp van **GitHub Actions**. Deze pipeline zorgt ervoor dat elke wijziging in de broncode automatisch wordt gecontroleerd op beveiligingslekken en vervolgens direct wordt uitgerold naar de productieserver.

De runner workflow wordt getriggerd bij elke `push` naar de `main` branch. De architectuur van de pipeline bestaat uit twee afhankelijke jobs:

* **Security Scan (CI):**
    * Deze stap draait op een `ubuntu-latest` runner in de cloud van GitHub.
    * Er wordt gebruikgemaakt van `actions/checkout` om de code op te halen.
    * Vervolgens wordt de **Semgrep SAST** (Static Application Security Testing) tool uitgevoerd via `semgrep-action`. Deze scant de code op basis van de *OWASP Top Ten* configuratie.
    * **Policy:** Als deze scan kritieke kwetsbaarheden vindt, faalt de pipeline en wordt het deployment-proces afgebroken om de veiligheid te garanderen.

* **Deployment (CD):**
    * Deze job heeft een expliciete afhankelijkheid (`needs: security-scan`), wat betekent dat er alleen gedeployed wordt als de security scan succesvol is afgerond.
    * Er wordt gebruikgemaakt van een **Self-hosted Runner**. Dit is een agent die op onze eigen VPS is geïnstalleerd. Hierdoor kan GitHub Actions commando's uitvoeren direct op onze server zonder dat we SSH-poorten hoeven open te stellen voor externe IP-adressen.
```
name: Deploy Docker App

on:
  push:
    branches: [ "main" ]

jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run Semgrep SAST
        uses: returntocorp/semgrep-action@v1
        with:
          config: p/owasp-top-ten
          auditOn: push

  deploy:
    needs: security-scan      
    runs-on: self-hosted       
    
    steps:
      - name: Update en Restart Docker Containers
        run: |
          cd /home/githubrunner/verysecureapp
          
        
          git fetch origin main
          git reset --hard origin/main
          
          docker compose up -d --build
          
          docker image prune -f
```

### 4.6.2 SAST-resultaten
Voor het backendgedeelte van dit project (geschreven in Python met Flask) wordt een **SAST-scan** uitgevoerd met Bandit via GitHub Actions.
De Bandit workflow wordt automatisch uitgevoerd bij:

* een push naar de `main` branch
* een pull request naar `main`
* wekelijks via een geplande cron job (zaterdag)

Tijdens de workflow wordt eerst de code uit de repository opgehaald. Daarna voert Bandit een statische analyse uit op de Python-code om mogelijke beveiligingsproblemen te detecteren, zoals onveilige functies of slechte configuraties.

De scanresultaten worden doorgestuurd naar GitHub in SARIF-formaat, zodat ze zichtbaar zijn in het **Security**-overzicht van de repository. De workflow faalt niet wanneer er issues worden gevonden (`exit_zero: true`), zodat de CI/CD-pipeline niet wordt geblokkeerd, maar de problemen wel zichtbaar blijven voor verdere opvolging.

Op deze manier is er een basiscontrole op beveiliging geïntegreerd in de DevOps-pipeline zonder het ontwikkelproces te onderbreken.


Analyse:

### 4.6.3 Automatische Deployment & Infrastructuur
De automatische deployment is succesvol opgezet en functioneert correct. De infrastructuur is zo ingericht dat de applicatie bereikbaar is via het domein **verysecureapp.com**, dat via een **Nginx Proxy Manager** wordt doorgestuurd naar de interne Docker-container.

**Het Deployment Proces:**
Zodra de runner op de server het signaal krijgt, voert deze een script uit dat de volgende stappen onderneemt:

1.  **Versiebeheer:** Het script navigeert naar de applicatiemap en haalt de laatste wijzigingen op via `git fetch` en `git reset --hard origin/main`. Dit garandeert dat de code op de server exact overeenkomt met de repository.
2.  **Container Orchestratie:** Met het commando `docker compose up -d --build` worden de containers opnieuw opgebouwd (indien nodig) en herstart in 'detached mode'. Dit zorgt ervoor dat wijzigingen in de Dockerfile of configuratie direct worden toegepast.
3.  **Opruimen:** Tot slot wordt `docker image prune -f` uitgevoerd om ongebruikte (oude) images te verwijderen en schijfruimte te besparen.

**Resultaat:**
De implementatie van de self-hosted runner in combinatie met het deployment script heeft geresulteerd in een stabiel proces waarbij codewijzigingen binnen enkele minuten live staan op `verysecureapp.com`, mits ze voldoen aan de security-eisen.
## 4.7 Pentest Resultaten (Attacker)
* Welke tests heb je uitgevoerd?
* Welke kwetsbaarheden zijn gevonden?
* zijn ze opgelost?
## 4.8 Hoe Conclusie (Projectmanager)
* Welke samenwerkingstools heb je voorgesteld?
* Wat ging goed/mis?
* Lessons learned.