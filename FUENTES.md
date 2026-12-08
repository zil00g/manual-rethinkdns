# Fuentes de los indicadores

En este documento se recoge de dónde sale cada lista, en qué formato se publica, qué se extrae de ella y con qué licencia se puede reutilizar. Las licencias se revisaron el 29-11-2026.

## Resumen por tipo

| Tipo | Fuente | Formato | Qué se extrae | Licencia | En `listas/` |
|------|--------|---------|---------------|----------|--------------|
| Spyware mercenario | [mvt-project/mvt-indicators](https://github.com/mvt-project/mvt-indicators) | YAML con el índice, y un STIX2 por campaña | Dominios, IPv4 y nombres de paquete | MIT el índice, CC-BY cada autor | Sí |
| Pegasus (informe original) | [AmnestyTech/investigations](https://github.com/AmnestyTech/investigations) | STIX2 | Dominios | CC-BY 2.0 | Sí, dentro de la lista de mercenario |
| Stalkerware y control parental | [AssoEchap/stalkerware-indicators](https://github.com/AssoEchap/stalkerware-indicators) | CSV, YAML, STIX2, hosts | Dominios, IPv4 y nombres de paquete | CC-BY 4.0 | Sí |
| Botnets | [abuse.ch Feodo Tracker](https://feodotracker.abuse.ch/blocklist/) | Texto, una IP por línea | IPv4 | CC0 | Sí |
| Redes criminales | [Spamhaus DROP](https://www.spamhaus.org/blocklists/do-not-route-or-peer/) | JSON | Rangos IPv4 e IPv6 | Copyright, no se concede licencia de redistribución | No, se descarga con el comando del tema 6 del manual |
| Telemetría de fabricantes | [HaGeZi dns-blocklists](https://github.com/hagezi/dns-blocklists) | Texto, un dominio por línea | Dominios | GPL-3.0 | No, se descarga con el comando del tema 6 del manual |
| Rastreadores en apps | [Exodus Privacy](https://reports.exodus-privacy.eu.org/) | JSON (API `trackers`) | Expresiones de red y de código | Código AGPL-3.0, licencia de los datos no encontrada | No, se descarga con el comando del tema 6 del manual |

## Archivos de origen

| Fuente | URL |
|--------|-----|
| Índice MVT | `https://raw.githubusercontent.com/mvt-project/mvt-indicators/main/indicators.yaml` |
| STIX2 de cada campaña | Se obtienen del índice, ver el apartado 6.1 del manual |
| Echap, red | `https://raw.githubusercontent.com/AssoEchap/stalkerware-indicators/master/generated/network.csv` |
| Echap, apps | `https://raw.githubusercontent.com/AssoEchap/stalkerware-indicators/master/ioc.yaml` |
| Feodo | `https://feodotracker.abuse.ch/downloads/ipblocklist.txt` |
| Spamhaus DROP | `https://www.spamhaus.org/drop/drop_v4.json` y `drop_v6.json` |
| Exodus | `https://reports.exodus-privacy.eu.org/api/trackers` |

## Campañas incluidas en la lista de mercenario

Las 18 campañas del índice MVT en la fecha de generación, sin contar la de stalkerware, que va en su propia lista:

NSO Group Pegasus, Intellexa Predator, RCS Lab, campaña de vigilancia ligada a una empresa de spyware mercenario (Amnesty 2023), Quadream KingSpawn, Operation Triangulation, WyrmSpy y DragonEgg, Wintego Helios, NoviSpy (Serbia), EagleMsgSpy, Candiru DevilsTongue, ResidentBat, Cellebrite, DarkSword, Coruna, Morpheus, BTMOB y Spyrtacus.

Los autores de cada STIX se citan en el propio `indicators.yaml`. Entre ellos están Amnesty International, Citizen Lab, Kaspersky, Google, Meta, Cisco Talos, Lookout e iVerify.

## Tratamiento aplicado

- Los dominios se pasan a minúsculas, se les quita el punto final y se descartan los que no tienen forma de dominio válido.
- Se comprobó que ninguna lista incluye el dominio raíz de una plataforma compartida, por ejemplo `appspot.com`, `firebaseio.com` o `duckdns.org`. Sí aparecen subdominios concretos de esas plataformas, que es lo correcto.
- De las listas de IP se quitan las direcciones privadas y las que pertenecen a rangos de CDN compartidos de Cloudflare, Google, Amazon CloudFront y Fastly. En la generación del 29-11-2026 se quitaron 8 IP de la lista de mercenario y 12 de la de stalkerware. Bloquearlas dejaría sin funcionar webs y apps legítimas que comparten esas direcciones.
- Las listas de paquetes no sirven para bloquear. Se usan para buscar con ADB si alguna de esas apps está instalada, como se explica en el apartado 7.2 del manual.

Las huellas SHA-256 de los archivos de origen usados están en `listas/HUELLAS_FUENTES_<fecha>.txt`.
