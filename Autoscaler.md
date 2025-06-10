
# Azure Autoscaler & Monitor

Dit script beheert automatisch je Azure Container Instances op basis van netwerkactiviteit. Het schaalt containers op of af, logt metrieken naar Elasticsearch en stuurt meldingen via Pushover.

## Inhoud

- [Doel](#doel)
- [Architectuur](#architectuur)
- [Vereisten](#vereisten)
- [Configuratie](#configuratie)
- [Gebruik](#gebruik)
- [Code-uitleg per onderdeel](#code-uitleg-per-onderdeel)
- [Data logging](#data-logging)
- [Notificatiesysteem](#notificatiesysteem)
- [Logging](#logging)
- [Debug- en monitormodi](#debug--en-monitormodi)
- [Toekomstige uitbreidingen](#toekomstige-uitbreidingen)

## Doel

Dit script monitort de netwerkactiviteit van je container instances in Azure en:

- **Maakt automatisch nieuwe containers aan** als er veel netwerkactiviteit is.
- **Verwijdert containers** als de netwerkactiviteit langdurig laag is.
- **Stuurt meldingen** via Pushover.
- **Logt metrieken** naar Elasticsearch.
- **Beheert alles via GitHub Workflows.**

## Architectuur

```text
Azure Container Instances
     ↓
Azure Monitor (REST API)
     ↓
autoscaler.py
     ├─> Elasticsearch (logt metrics)
     ├─> GitHub Actions (deploy/destroy workflows)
     └─> Pushover (notificaties)
```

## Vereisten

Installeer de dependencies met pip:

```bash
pip install -r requirements.txt
```

`requirements.txt` inhoud:
```txt
requests
python-dotenv
```

## Configuratie

Maak een `.env`-bestand aan met de volgende inhoud:

```ini
# Azure API
AZURE_TENANT_ID=...
AZURE_CLIENT_ID=...
AZURE_CLIENT_SECRET=...
AZURE_SUBSCRIPTION_ID=...

# Elasticsearch
ELASTICSEARCH_URL=http://localhost:9200
ELASTICSEARCH_USER=elastic
ELASTICSEARCH_PASSWORD=...

# GitHub Workflows
GITHUB_TOKEN=...
GITHUB_API_URL=https://api.github.com/repos/.../deploy.yml/dispatches
GITHUB_DESTROY_URL=https://api.github.com/repos/.../destroy.yml/dispatches

# Pushover (meerdere configs mogelijk)
PUSHOVER_API_URL=https://api.pushover.net/1/messages.json
PUSHOVER_CONFIG_1_USER_KEY=...
PUSHOVER_CONFIG_1_TOKEN=...
PUSHOVER_CONFIG_2_USER_KEY=...
PUSHOVER_CONFIG_2_TOKEN=...

# Thresholds
NETWORK_TRAFFIC_THRESHOLD=768000
NETWORK_TRAFFIC_MINIMUM=133120
DEPLOY_COOLDOWN=300
DESTROY_COOLDOWN=300
NOTIFICATION_COOLDOWN=60
```

## Gebruik

```bash
python autoscaler.py
```

Optioneel:

- `-m` of `--monitor`: alleen monitoren, geen acties uitvoeren.
- `-d` of `--debug`: gebruik fake containers en fake metrics (voor demo’s en testen).

## Code-uitleg per onderdeel

### `load_config()` en `.env`

Laadt alle gevoelige gegevens en thresholds uit je `.env`. Dit maakt het script flexibel en veilig.

### `get_azure_token()`

Haalt een OAuth2-token op van Azure. Hergebruikt het token 1 uur lang voor performance.

### `send_pushover_notification()`

Stuurt meldingen naar meerdere Pushover gebruikers, met een cooldown van 60 seconden tussen meldingen.

### `send_github_workflow_dispatch()`

Start een GitHub Workflow:
- **Deploy workflow** bij hoge netwerkactiviteit.
- **Destroy workflow** bij lage netwerkactiviteit.
- Maakt gebruik van `cooldown` en `monitor-only` flags.
- Stuurt ook notificaties voor elke actie.

### `send_to_elasticsearch()` & `send_container_count_to_elasticsearch()`

Logt:
- Netwerkverkeer
- CPU-gebruik
- Aantal containers

Naar twee aparte indices in Elasticsearch:
- `metrics-azure.container_instance`
- `metrics-azure.container_count`

### Hoofdloop: `main()`

Elke 10 seconden:
1. Haalt containers op via Azure REST API.
2. Haalt per container de laatste 1 minuut aan metrics op.
3. Berekent gemiddelden.
4. Beslist op basis van thresholds:
   - Deploy extra container?
   - Destroy oudste container?
5. Stuurt alles naar Elasticsearch.
6. Logt alles en stuurt notificaties.

## Data Logging

Voorbeeld JSON:
```json
{
  "@timestamp": "2025-06-07T12:34:56Z",
  "azure": {
    "container_instance": {
      "network_bytes_received_per_second": { "avg": 123456 }
    }
  }
}
```

## Notificatiesysteem

Bij een actie (zoals deploy/destroy) wordt een **Pushover-melding** gestuurd naar alle geconfigureerde users.

## Logging

Logt alles naar `container_actions.log`:

```txt
[2025-06-07 12:00:00] Nieuwe container gestart vanwege hoge netwerkactiviteit
```

## Debug- en monitormodi

- `--debug`: maakt gebruik van fake containers en metrics.
- `--monitor`: voert geen acties uit, alleen logging en analyse.

## Toekomstige uitbreidingen

- Ondersteuning voor CPU/Memory thresholds
- Logging naar Elastic Common Schema (ECS)
- Grafana dashboards per container

## Demo

### Automatisch een container uitrollen
![DeployContainer.gif](https://github.com/MelvinTh17/Proftaak/blob/main/autoscaler/demo/DeployContainer.gif)
### Automatisch een container destroyen
![DestroyContainer.gif](https://github.com/MelvinTh17/Proftaak/blob/main/autoscaler/demo/DestroyContainer.gif)

### Container overzicht
![ContainerStats.png](https://github.com/MelvinTh17/Proftaak/blob/main/autoscaler/demo/ContainerStats.png)