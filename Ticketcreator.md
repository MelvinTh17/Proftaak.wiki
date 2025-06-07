# Ticket Creator Script

Dit script (`ticketcreator.py`) is ontworpen als onderdeel van een monitoringoplossing die automatisch tickets aanmaakt in Zammad wanneer bepaalde systeemdrempels worden overschreden. Denk aan overschrijding van CPU, geheugen of opslaglimieten. Het script maakt gebruik van Prometheus als databron en draait als service op regelmatige intervallen.

---
## Inhoud

- [Doel](#doel)
- [Architectuur](#architectuur)
- [Vereisten](#vereisten)
- [Functionaliteiten](#functionaliteiten)
- [Configuratie](#Configuratie)
- [Gebruik](#gebruik)
- [Uitvoer](#Uitvoer)
- [Voorbeeldoutput](#Voorbeeldoutput)
- [Integratie](#Integratie)
- [Auteur](#Auteur)
---

## Doel
Het doel van dit script is om automatisch incidenttickets aan te maken in Zammad wanneer systeembronnen zoals CPU- of geheugenverbruik een ingestelde drempel overschrijden. Hierdoor wordt de monitoring geautomatiseerd en kunnen IT-beheerders sneller reageren op prestatieproblemen zonder handmatig in te grijpen.

Het script controleert continu de metrieken van één of meerdere servers via Prometheus en:
- Detecteert abnormale belasting (zoals hoge CPU of RAM).
- Stuurt meldingen via Pushover.
- Maakt automatisch tickets aan in het Zammad-ticketsysteem.
- Voorkomt dubbele meldingen via een ingebouwde cooldown-logica.

Deze aanpak draagt bij aan een proactieve monitoringstrategie en verkleint de kans op downtime of prestatieverlies.

---
## Architectuur
```text
Prometheus
     ↓
ticketcreator.py
     ├─> Zammad API (maakt automatisch tickets aan bij threshold-overschrijding)
     └─> Pushover (stuurt notificaties bij fouten of meldingen)
```
---
## Vereisten

Installeer eerst de benodigde modules:

```bash
pip install requests argparse tabulate
```

---

## Functionaliteit

Het script voert de volgende acties uit:

1. **Prometheus API Query**  
   Vraagt systeemstatistieken op van bijvoorbeeld CPU, RAM of schijfruimte.

2. **Evaluatie van thresholds**  
   De opgevraagde waarden worden vergeleken met ingestelde limieten (hardcoded of via config).

3. **Ticket aanmaken in Zammad**  
   Bij overschrijding wordt een melding geformatteerd en via de Zammad API als ticket ingediend.

4. **Logging**  
   Alle acties worden opgeslagen in `monitoring.log`.

---

## Configuratie

Maak een .env met de volgende inhoud:

```python
PROMETHEUS_URL=http://localhost:9090
PROMETHEUS_QUERY_CPU=100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)
PROMETHEUS_QUERY_RAM=100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes))

ZAMMAD_URL=http://localhost:8080
ZAMMAD_TOKEN=HIER_MOET_EEN_TOKEN
ZAMMAD_CUSTOMER=HIER_MOET_EEN_EMAIL

CPU_THRESHOLD=80.0
RAM_THRESHOLD=80.0
CHECK_INTERVAL=10

PUSHOVER_API_URL=https://api.pushover.net/1/messages.json
PUSHOVER_USER_KEY=HIER_MOET_EEN_KEY
PUSHOVER_TOKEN=HIER_MOET_EEN_TOKEN
```

---

## Gebruik

```bash
python3 ticketcreator.py
```

Met de debug flag zal er geen ticket worden aangemaakt en kan het script getest worden:

```bash
python3 ticketcreator.py --debug
```

---

## Uitvoer

Een ticket in Zammad bevat:

- Titel: Alerteringstype (bijv. "CPU Alert")
- Inhoud: Beschrijving van welke metric overschreden werd
- Prioriteit: Standaard 3 (medium)
- Groep: `"Users"` (kan aangepast worden)

---

## Voorbeeldoutput

```text
[2025-06-07 09:12:03] CPU-gebruik is 96.8% (threshold = 90%)
[2025-06-07 09:12:03] Ticket aangemaakt in Zammad: CPU Alert - Ubuntu-Server-2204
```


## Integratie

Dit script werkt perfect samen met tools zoals:

- **Grafana**: voor visualisatie
- **Prometheus**: als metricbron
- **Zammad**: als ticketsysteem

---

## Auteur

Gemaakt door Melvin Thijssen als onderdeel van een monitoringproject voor Fonteyn Vakantieparken.

