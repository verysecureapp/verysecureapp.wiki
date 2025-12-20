# 4 Verslag
Iedereen werkt samen in het verslag, en elke voorbeeld rol schrijft hun eigen sectie. De projectmanager voorziet de template, een voobeeld vind je hieronder. Als er zaken niet gelukt zijn, beschrijf je ook wat je geprobeerd hebt en waar je denkt dat de oorzaak van het probleem ligt.

[Inleiding](#41-inleiding)<br/>
[Architectuur](#42-architectuur-en-threat-model-architect)<br/>
[Infrastructuur](#43-infrastructuur-setup-infrastructure-engineer)<br/>
[Development](#44-development-developer)<br/>
[Security](#45-security-validatie-security-expert)<br/>
[DevOps](#46-devops-pipeline-devops-expert)<br/>
[Red Team](#47-pentest-resultaten-attacker)<br/>
[Conclusie](#48-hoe-conclusie-projectmanager)


## 4.1 Inleiding
* Doel van het project
* Teamleden en rollen

### 4.1.1 Doel van het project
Samen werken aan een uiterst veilige web messaging applicatie waarmee gebruikers berichten kunnen uitwisselen die worden versleuteld met onbreekbare One-Time-Pad encryptie. Naast de hoge mate van beveiliging biedt de app de mogelijkheid dat verschillende gebruikers kunnen inloggen en eenvoudig met elkaar kunnen communiceren via een overzichtelijke interface. Elke gebruiker kan een account aanmaken, veilig inloggen en versleutelde berichten sturen en ontvangen naar andere geregistreerde gebruikers.

### 4.1.2 Aanpak
In deze opdracht passen we op een holistische manier toe wat we geleerd hebben in de cursus Software Security, met uitschieters naar cryptografie.<br/>
De focus ligt op:
* secure development
* defensieve beveiliging
* het praktisch toepassen van ASVS L3.

Hierbij is het belangrijk dat de functionaliteit bewust zeer simpel mag blijven: het draait vooral om veiligheid, niet om gebruiksvriendelijkheid.

### 4.1.3 Rolverdeling
| team | verantwoordelijkheid | leden |
| --- | --- | --- |
| Project manager | Coördineert het team, zorgt voor tijdsplanning, rapportage, en communicatie met de docent. Beheert een shared document (bijv. Notion, Google Drive, of GitHub Wiki) waar alle teamdocumenten, bestanden, en de structuur van het verslag worden gedeeld. Zorgt voor een duidelijke mappenstructuur voor code, screenshots, en rapporten. | Backslash, rxkz, AstraNova |
| Aanvaller | Probeert de applicatie te hacken (pentesting) en rapporteert kwetsbaarheden | steakfriet, sysgerm, rxkz, AstraNova |
| Architect | Bepaalt de architectuur, technologiekeuzes, en maakt een threat model. Samen met de projectmanager moet de architect ervoor zorgen dat het project haalbaar is (er zijn tijds- en budgetrestricties), en mag deze in samenspraak met de docent vereiste laten vallen indien dat niet het geval is. | adb_04 (**verantwoordelijke**) |
| Ontwikkelaar | Bouwt de applicatie zodat die functioneel doet wat ze moet doen. | Hamid2077, Ilyas, Smix4444, xruby (**verantwoordelijke**) |
| Security expert | Zorgt, in samenwerking met de developer en de infrastructure engineer, dat de applicatie voldoet aan ASVS L3 waar mogelijk. Deze persoon documenteert ook eventuele uitzonderingen. Assisteerd bij gevondne issues. De security expert is eindverantwoordelijk voor de veiligheid van de applicatie. | Nick, Marnix, steakfrit, sysgerm, magma (**verantwoordelijke**) |
| Infrastructure engineer | Beheert de server, zet de applicatie live, en configureert de omgeving. Deze rol communiceert met de docent om de infrastructuur opgezet te krijgen. | SnuifDuif, (**verantwoordelijke**) Koffierombouts, ItsMrJason, Michiel |
| DevOps Expert | Zorgt voor de CI/CD-pipeline, SAST-scanning, en automatisering. Onderzoekt of automatische deployments naar de server mogelijk zijn, in samenwerking met de infrastructure engineer. | Michiel, itsmrcjason_, koffierombouts, SnuifDuif (**verantwoordelijke**) |
| Docent | Zorgt voor een server en zet samen met de infrastructuur engineer een VM of LXC-container op. Plaatst het HTTPS-certificaat op een afgesproken locatie. Fungeert als eindklant en kan vereisten verduidelijken waar nodig. | md_ap |

## 4.2 Architectuur en Threat Model (Architect)
* Architectuurdiagram + uitleg.
* Threat model (screenshots+ uitleg)

### 4.2.1 architectuur
<img src="info/Architectuurdiagram_v3.drawio.png" width=75% height=75% />

### 4.2.2 Threat model
<img src="info/threat-model_v2.png" width=75% height=75% />

### 4.2.3 Use cases
<img src="info/use_case_app.png" width=75% height=75% />


## 4.3 Infrastructuur Setup (Infrastructure Engineer)
* Hoe is de server/VM geconfigureerd?
* Hoe is HTTPS opgezet?
* Screenshots SSH-toegang, firewall-regels, etc.

### 4.3.1 Configuratie VM

### 4.3.3 Screenshots
`/etc/ssh/sshd_config`<br/>
<img src="info/ssh-toegang_sshd_config.png" />

## 4.4 Development (Developer)
* Gebruikte technologieën
* Korte uitleg van de structuur van de code

### 4.4.1 Gebruikte technologiën
* Angular voor de frontend
* SDK voor integratie van Angular met Auth0
* FastAPI/Flask voor de backend
* MariaDB voor de database
* Docker om de verschillende elementen in aparte containers te draaien

### 4.4.2 Structuur code

## 4.5 Security Validatie (Security Expert)
* ASVS L3 checklist (wat is wel/niet gehaald?).
* Uitzonderingen

### 4.5.1 ASVS L3 Beoordeling
#### 4.5.1.1 V2: Authenticatie
**V2.2.1: Anti-automation voor login**
* Rate limiting aanwezig op login endpoints (max. pogingen per IP/account)
* Gebruik van middleware zoals `express-rate-limit` of eigen rate-limit middleware
* Login pogingen worden geblokkeerd na overschrijding limiet

**V2.4.1: Wachtwoord strength requirements**
* ~~Minimale wachtwoordlengte ≥ 12 karakters~~
* ~~Complexiteit vereist (hoofdletters, cijfers, speciale tekens)~~<br/>
Wachtwoordvalidatie aanwezig bij registratie

**V2.7.1: Session management**
* ~~Sessions cryptografisch veilig gegenereerd~~
* ~~JWT met sterke secret of server-side sessions gebruikt~~
* ~~Session tokens zijn niet voorspelbaar~~<br/>
Auth0 doet dit allemaal automatisch<br/>
Check wel token signing alogrithm in OAuth settings

#### 4.5.1.2 V3: Session management
**V3.2.1: Session tokens cryptografisch sterk**
* ~~Session tokens hebben ≥ 128-bit entropie~~<br/>
Auth0 genereert tokens met een cryptografisch veilige random number generator,<br/>
waardoor de effectieve entropie ruim boven 128 bit ligt.
* ~~Tokens gegenereerd via `crypto.randomBytes()`~~<br/>
Tokens worden gegenereerd door Auth0 via cryptografisch veilige random<br/>
number generators (CSPRNG), functioneel equivalent aan `crypto.randomBytes()`
* Geen voorspelbare input (timestamps, user IDs)<br/>
Er zit wel een timestamp, userID en andere voorspelbare informatie in

**V3.3.1: Logout functionaliteit**
* ~~Logout endpoint aanwezig~~<br/>
Aanwezig in code
* ~~Session/token wordt server-side geïnvalideerd~~<br/>
Wordt gechecked in `security.py`<br/>
Oude token werkt niet meer na logout (getest)

**V3.5.1: Session timeout**
* Timeout bij inactiviteit (±15–30 minuten)<br/>
Geen timeout functionaliteit toegepast
* ~~Maximale sessieduur ingesteld (±24 uur)~~
* JWT expiry correct geconfigureerd (indien van toepassing)<br/>
NIet continu gechecked

#### 4.5.1.3 V6: Cryptografie (kritiek op OTP)
**V6.2.1: Sterke cryptografische algoritmes**
* One-Time-Pad correct geïmplementeerd (XOR)
* ~~OTP keys even lang als het bericht~~
* ~~Geen zwakke hashing (MD5, SHA1)~~

**V6.2.2: Random number generation (OTP keys)**
* OTP keys gegenereerd met `crypto.randomBytes()` of `secrets`
* **GEEN** gebruik van `Math.random()`
* Cryptografisch veilige randomness gegarandeerd

**V6.2.5: Veilige key opslag**
* OTP keys encrypted at rest opgeslagen<br/>
Geen encryption at rest
* Geen plaintext opslag in database
* ~~Master key via environment variables (niet in code)~~

**V6.2.6: Key rotation**
* OTP keys worden na éénmalig gebruik verwijderd
* Key hergebruik is onmogelijk
* Key lifecycle volgt OTP-principe

#### 4.5.1.4 V8: Data Protection
**V8.2.2: Data encryptie at rest**
* Berichten encrypted opgeslagen in database<br/>
Berichten worden als plaintext in de database opgeslagen.
* Encryptie niet enkel tijdens transport<br/>
Er is geen encryptie at rest, alles staat plaintext in database
* Gevoelige velden (message content, OTP keys) encrypted<br/>
Geen veld-level encryptie geïmplementeerd voor berichten of sleutels

**V8.3.4: Gevoelige data niet in logs**
* Geen logging van gevoelige data<br/>
E-mailadressen worden gelogd in `messages.py` (regels 61 & 68) en API-responses in `auth0_client.py` (regels 38 & 60).
* Wachtwoorden, tokens, keys niet gelogd<br/>
Wachtwoorden zijn niet direct gelogd, maar traceback.print_exc() en error responses kunnen gevoelige API data exposen.
* Logging getest tijdens login en messaging flows

#### 4.5.1.5 V9: Communications
**V9.1.1: TLS voor alle connecties**
* Applicatie alleen bereikbaar via HTTPS
* HTTP → HTTPS redirect actief
* TLS certificaten correct geconfigureerd<br/>
Er worden nog geen certificates aangevraagd

**V9.2.1: TLS configuratie (sterke ciphers)**
* Alleen TLS 1.2+ toegestaan
* Zwakke ciphers uitgeschakeld
* Geen self-signed certificaten in productie<br/>
Er worden nog geen certificates aangevraagd

## 4.6 DevOps Pipeline (DevOps Expert)

### 4.6.1 Beschrijving van de CI/CD-pipeline
Voor de ontwikkeling van de VerySecureApp is er gekozen voor een geautomatiseerde CI/CD-pipeline met behulp van GitHub Actions. Deze pipeline zorgt ervoor dat elke wijziging in de broncode eerst wordt gevalideerd, gecontroleerd op beveiligingslekken en vervolgens direct wordt uitgerold naar de productieserver.

De runner workflow wordt getriggerd bij elke `push` naar de `main` branch of kan handmatig worden gestart via een `workflow_dispatch`. De architectuur van de pipeline bestaat uit drie opeenvolgende, afhankelijke jobs:

* **Build and Validate (CI):**
    * Deze eerste stap draait op een runner in de cloud van GitHub. 
    * Voordat er security-scans plaatsvinden, wordt eerst gecontroleerd of de applicatie succesvol kan builden. De docker compose configuratie wordt gevalideerd en de services worden opgebouwd. 
    * Hierbij worden noodzakelijke omgevingsvariabelen uit GitHub Secrets ingeladen. Dit voorkomt dat code die niet functioneert onnodig door de rest van de pipeline gaat.

* **Security Scan (SAST):**
    * Deze job heeft een afhankelijkheid (`needs: build-and-validate`) en start pas als de build-fase succesvol is afgerond.
    * Er wordt gebruikgemaakt van de Semgrep SAST (Static Application Security Testing). Deze scant de broncode op basis van de *OWASP Top Ten* configuratie om kwetsbaarheden vroegtijdig te detecteren.
    * **Policy:** Als deze scan kritieke kwetsbaarheden vindt, faalt de pipeline en wordt het deployment-proces afgebroken om de veiligheid te garanderen.

* **Deployment (CD):**
    * De laatste job heeft een expliciete afhankelijkheid (`needs: security-scan`), wat betekent dat er alleen gedeployed wordt als de security scan succesvol is afgerond.
    * Er wordt gebruikgemaakt van een `self-hosted Runner`. Dit is een agent die op de eigen VPS is geïnstalleerd. Hierdoor kan GitHub Actions commando's uitvoeren direct op onze server zonder dat we SSH-poorten hoeven open te stellen voor externe IP-adressen.
    * Tijdens de deployment worden de nieuwste wijzigingen opgehaald via Git, de Docker containers opnieuw opgebouwd en gestart, en ongebruikte images opgeruimd.

```yaml
name: Production CI/CD Pipeline

on:
  push:
    branches: [ "main" ]
  workflow_dispatch: 

jobs:
  # JOB 1: Bouwen en Valideren (CI)
  build-and-validate:
    name: Build and Validate
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Validate Docker Compose Config
        run: docker compose config
        env:
          DB_NAME: ${{ secrets.DB_NAME }}
          DB_USER: ${{ secrets.DB_USER }}
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
          DB_HOST: ${{ secrets.DB_HOST }}
          DB_ROOT_PASSWORD: ${{ secrets.DB_ROOT_PASSWORD }}
          AUTH0_DOMAIN: ${{ secrets.AUTH0_DOMAIN }}
          AUTH0_API_IDENTIFIER: ${{ secrets.AUTH0_API_IDENTIFIER }}
          AUTH0_CLIENT_ID_BACKEND: ${{ secrets.AUTH0_CLIENT_ID_BACKEND }}
          AUTH0_CLIENT_ID_FRONTEND: ${{ secrets.AUTH0_CLIENT_ID_FRONTEND }}
          AUTH0_CLIENT_SECRET: ${{ secrets.AUTH0_CLIENT_SECRET }}
          API_URI: ${{ secrets.API_URI }}

      - name: Build Services
        run: docker compose build
        env:
          DB_NAME: ${{ secrets.DB_NAME }}
          DB_USER: ${{ secrets.DB_USER }}
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
          DB_HOST: ${{ secrets.DB_HOST }}
          DB_ROOT_PASSWORD: ${{ secrets.DB_ROOT_PASSWORD }}
          AUTH0_DOMAIN: ${{ secrets.AUTH0_DOMAIN }}
          AUTH0_API_IDENTIFIER: ${{ secrets.AUTH0_API_IDENTIFIER }}
          AUTH0_CLIENT_ID_BACKEND: ${{ secrets.AUTH0_CLIENT_ID_BACKEND }}
          AUTH0_CLIENT_ID_FRONTEND: ${{ secrets.AUTH0_CLIENT_ID_FRONTEND }}
          AUTH0_CLIENT_SECRET: ${{ secrets.AUTH0_CLIENT_SECRET }}
          API_URI: ${{ secrets.API_URI }}
          
  # JOB 2: Security Scan (SAST)
  security-scan:
    name: Security Scan
    needs: build-and-validate 
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      - name: Run Semgrep SAST
        uses: returntocorp/semgrep-action@v1
        with:
          config: p/owasp-top-ten

  # JOB 3: Deploy naar eigen server (CD)
  deploy:
    name: Deploy to Production
    needs: security-scan 
    runs-on: self-hosted
    env:
      DB_NAME: ${{ secrets.DB_NAME }}
      DB_USER: ${{ secrets.DB_USER }}
      DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
      DB_HOST: ${{ secrets.DB_HOST }}
      DB_ROOT_PASSWORD: ${{ secrets.DB_ROOT_PASSWORD }}
      AUTH0_DOMAIN: ${{ secrets.AUTH0_DOMAIN }}
      AUTH0_API_IDENTIFIER: ${{ secrets.AUTH0_API_IDENTIFIER }}
      AUTH0_CLIENT_ID_BACKEND: ${{ secrets.AUTH0_CLIENT_ID_BACKEND }}
      AUTH0_CLIENT_ID_FRONTEND: ${{ secrets.AUTH0_CLIENT_ID_FRONTEND }}
      AUTH0_CLIENT_SECRET: ${{ secrets.AUTH0_CLIENT_SECRET }}
      API_URI: ${{ secrets.API_URI }}
    
    steps:
      - name: Allow Git to use current directory
        run: git config --global --add safe.directory /home/githubrunner/verysecureapp
      - name: Update en Restart Docker Containers
        run: |
          cd /home/githubrunner/verysecureapp
          git fetch origin main
          git reset --hard origin/main
          docker compose up -d --build
          docker image prune -f
```

### 4.6.2 SAST
Voor het backendgedeelte van dit project (geschreven in Python met Flask) wordt een **SAST-scan** uitgevoerd met Bandit via GitHub Actions.
De Bandit workflow wordt automatisch uitgevoerd bij:

* een push naar de `main` branch
* een pull request naar `main`
* wekelijks via een geplande cron job (zaterdag)

Tijdens de workflow wordt eerst de code uit de repository opgehaald. Daarna voert Bandit een statische analyse uit op de Python-code om mogelijke beveiligingsproblemen te detecteren, zoals onveilige functies of slechte configuraties.

De scanresultaten worden doorgestuurd naar GitHub in SARIF-formaat, zodat ze zichtbaar zijn in het **Security**-overzicht van de repository. De workflow faalt niet wanneer er issues worden gevonden (`exit_zero: true`), zodat de CI/CD-pipeline niet wordt geblokkeerd, maar de problemen wel zichtbaar blijven voor verdere opvolging.

Op deze manier is er een basiscontrole op beveiliging geïntegreerd in de DevOps-pipeline zonder het ontwikkelproces te onderbreken.

### 4.6.3 Automatische Deployment & Infrastructuur
Na een succesvolle deployment is de applicatie direct bereikbaar via de domeinnaam `verysecureapp.com`. Om dit op een veilige en efficiënte manier te beheren, wordt er gebruikgemaakt van Nginx Proxy Manager (NPM) als reverse proxy.

De inzet van NPM biedt de volgende voordelen binnen onze architectuur:

* **Container-routing:** NPM fungeert als centrale toegangspoort die inkomend verkeer doorstuurt naar de juiste Docker-containers. Hierdoor kunnen verschillende diensten eenvoudig op specifieke (sub)domeinen worden ontsloten zonder complexe handmatige Nginx-configuraties.
* **Geautomatiseerd SSL-beheer:** De proxy manager handelt de TLS-terminatie volledig af. Via integratie met Let's Encrypt worden SSL-certificaten automatisch aangevraagd en vernieuwd. Hierdoor is het mogelijk om HTTPS af te dwingen voor al het inkomende verkeer, wat de integriteit en vertrouwelijkheid van de data waarborgt.
* **Efficiënte Workflow:** Door deze proxy-laag te combineren met de geautomatiseerde CI/CD-pipeline en een optimaal geconfigureerde Docker Compose-omgeving, ontstaat een naadloos proces. 

**Conclusie:**<br/>
Het resultaat is een volledig geautomatiseerde flow waarbij wijzigingen, na een succesvolle review en acceptatie van de Pull Request, binnen enkele minuten veilig en versleuteld in productie staan.

## 4.7 Pentest Resultaten (Attacker)
* Welke tests heb je uitgevoerd?
* Welke kwetsbaarheden zijn gevonden?
* zijn ze opgelost?

### 4.7.1 Uitvoerde tests
#### 4.7.1.1 port scan
Gebruikte tool: nmap

**wat hebben we getest**<br/>
We hebben een Nmap scan uitgevoerd om te kijken:
* welke poorten openstaan
* welke services daarop draaien
* of er verouderde of onveilige software zichtbaar is

**Wat was het resultaat**<br/>
Uit de scan bleek dat er maar enkele poorten open stonden:
```
PORT STATE SERVICE VERSION
22/tcp open ssh OpenSSH 9.6p1 Ubuntu 3ubuntu13.14 (Ubuntu Linux;
protocol 2.0)
| ssh-hostkey:
| 256 3b:30:27:24:13:d0:d3:f3:b0:e3:43:d2:c9:64:d1:b3 (ECDSA)
|_ 256 5b:65:74:ff:ad:23:8b:d4:da:7d:52:69:b7:e7:be:80 (ED25519)
80/tcp open http OpenResty web app server
|_http-title: Default Site
|_http-server-header: openresty
443/tcp open ssl/https openresty
|_http-title: 400 The plain HTTP request was sent to HTTPS port
|_http-server-header: openresty
8443/tcp closed https-alt
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
Service detection performed. Please report any incorrect results at
https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 639.19 seconds
```

* poort 22 (ssh)<br/>
Er draait OpenSSH 9.6p1 op Ubuntu. Dit is een recente versie en tijdens het testen vonden we geen gekende exploits voor deze versie

* poort 80 (http)<br/>
HTTP is bereikbaar, maar wordt automatisch doorgestuurd naar HTTPS. Dit zorgt ervoor dat alle communicatie versleuteld gebeurt

* Poort 443 (HTTPS)<br/>
De webapplicatie draait correct op HTTPS. Wanneer we HTTP verkeer naar deze poort stuurden, kregen we een foutmelding. Dat toont aan dat de server strikt HTTPS afdwingt

* Poort 8443<br/>
Deze poort stond gesloten en was niet toegankelijk

**Conclusie**<br/>
Op basis van deze test kunnen we zeggen dat:
* er geen onnodige poorten openstaan
* HTTP automatisch wordt doorgestuurd naar 
* geen default credentials gebruikt worden
* de gebruikte software up-to-date is. Versies zijn nieuw en er zijn geen gekende exploits voor gevonden
* de server goed is afgeschermd


#### 4.7.1.2 JWT token
Gebruikte tool: JWT Debugger (https://www.jwt.io/)

**Wat hebben we getest**<br/>
We hebben een JWT token bekeken om te controleren:
* of de token correct gesigneerd is
* of we de inhoud konden aanpassen
* welke informatie erin zit

**Wat was het resultaat**<br/>
Toen we de token decodeerden:
* was de handtekening geldig
* Konden we de payload niet aanpassen zonder dat de token ongeldig werd

<img src="info/aanval-analyse_jwt-debugger1.png" width=75% height=75% /><br/>
Op de screenshot zie je links de gecodeerde JWT en rechts de gedecodeerde
inhoud. De tool geeft ook aan dat de signature succesvol geverifieerd is.

**Conclusie**<br/>
Dit toont aan dat:
* de JWT niet kan worden getampered
* authenticatie correct is opgezet
* de applicatie geen vertrouwen stelt in aangepaste tokens

#### 4.7.1.3 Cross Site Scripting (XSS)
**Wat hebben we getest**<br/>
We hebben geprobeerd om HTML-code te injecteren in invoervelden (bijvoorbeeld `<h1>Test</h1>`) om te kijken of deze code uitgevoerd wordt.

**Wat was het resultaat**<br/>
De ingevoerde HTML:
* werd niet uitgevoerd
* werd gewoon als tekst weergegeven

<img src="info/aanval-analyse_jwt-test1.png" width=50% height=50% /><br/>
In de screenshot zie je dat de HTML tags zichtbaar blijven en niet geïnterpreteerd worden door de browser.

**Conclusie**<br/>
Dit betekent dat:
* invoer correct gesanitized wordt
* XSS-aanvallen via deze velden niet mogelijk zijn

#### 4.7.1.4 endpoint discovery
Gebruikte tool: fuff (op API)

**Wat hebben we getest**<br/>
We hebben ffuf gebruikt om te proberen API endpoints te ontdekken door veel mogelijke paden te testen.

**Wat was het resultaat**<br/>
Tijdens de test:
* vonden we geen gevoelige endpoints
* kregen veel requests een 403 (Forbidden) of 405 (Method Not Allowed)

<img src="info/aanval-analyse_api_1.png" width=50% height=50% /><br/>
De screenshot toont dat de gevonden endpoints beveiligd zijn en niet zomaar toegankelijk.

**Conclusie**<br/>
De API is goed afgeschermd en laat geen eenvoudige enumeratie toe zonder juiste rechten.

#### 4.7.1.5 object discovery
Gebruikte tool: fuff (op domein)

**Wat hebben we getest**<br/>
We hebben ook het hoofddomein getest met ffuf om te kijken of er verborgen mappen of admin pagina’s bestaan.

**Wat was het resultaat**<br/>
De test leverde:
* weinig resultaten op
* geen gevoelige of misbruikbare paden

<img src="info/aanval-analyse_domein1.png" width=50% height=50% /><br/>

De screenshot bevestigt dat directory enumeratie bijna niets oplevert.

**Conclusie**<br/>
Het hoofddomein is netjes geconfigureerd en geeft weinig prijs aan een aanvaller

### 4.7.2 Gevonden kwetsbaarheden
**Geen rate limiting**<br/>
Er werd geen rate limiting vastgesteld op bepaalde endpoints. Dit betekent dat er momenteel geen limiet is op het aantal requests dat een gebruiker kan versturen, wat in theorie misbruikt zou kunnen worden voor brute force of spam aanvallen.

### 4.7.3 Extra
**grote berichten niet verstuurd**<br/>
Wanneer we probeerden een bericht te versturen met een te grote payload, werd dit automatisch geweigerd. Dit toont aan dat er input limieten zijn ingesteld om misbruik of performance problemen te voorkomen.

## 4.8 Hoe Conclusie (Projectmanager)
* Welke samenwerkingstools heb je voorgesteld?
* Wat ging goed/mis?
* Lessons learned

### 4.8.1 Tools
Communicatie    Discord server<br/>
Versiebeheer    Github<br/>
Documentatie    Github wiki<br/>
Planning        Trello

### 4.8.2 Verloop
**Wat ging er goed**
* app is in productie geraakt
* alle teams hebben hun bijdrage kunnen leveren
* standup gehouden

**Wat ging er mis**
* planning is te laat opgestart
* communicatie verliep te veel naast aangeboden platform

### 4.8.3 Lessons learned
* voorbereidingen vroeger in orde brengen
* vaker standups houden
* regelmatig aftoesten bij teamleden of er moeilijkheden zijn
* communicatie eenvoudig houden