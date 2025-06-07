# Monitoring – Fonteyn Vakantieparken

Welkom bij het centrale overzicht van het monitoringproject van Fonteyn Vakantieparken. Dit project automatiseert zowel de autoscaling van containers in Azure als de incidentregistratie via Zammad, door het combineren van real-time monitoring, intelligente thresholds en integraties met externe APIs.

Deze wiki biedt diepgaande uitleg over de gebruikte scripts, hun architectuur, configuratie en onderlinge samenhang.

---

## Inhoud

- [Autoscaler Script](wiki/Autoscaler)  
  Legt uit hoe Azure Container Instances automatisch worden opgeschaald of afgebouwd op basis van netwerkactiviteit. Inclusief GitHub-integratie, Elasticsearch logging en notificaties via Pushover.

- [Ticketcreator Script](wiki/Ticketcreator)  
  Genereert automatisch incidenttickets wanneer CPU- of RAM-gebruik drempels overschrijdt. Geïntegreerd met Prometheus, Zammad en Pushover.

---

## Beveiliging en Uitvoering

- Beide scripts gebruiken veilige .env-variabelen voor authenticatie.
- Cooldown timers en validaties voorkomen spammen of foutieve meldingen.
- Kan eenvoudig draaien als achtergrondproces via systemd of handmatig.

