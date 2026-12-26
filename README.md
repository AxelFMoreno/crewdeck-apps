# Tienda oficial de Crewdeck

Apps que Crewdeck ofrece de serie en **Tienda**. Crewdeck descarga este repositorio solo (al arrancar y cada 12 horas), así que publicar o actualizar una app es hacer *push* aquí.

## Formato

El mismo que la tienda de CasaOS / ZimaOS, para que sirva en los tres:

```
Apps/<App>/docker-compose.yml   # compose con el bloque x-casaos (título, lema, categoría, puertos…)
Apps/<App>/icon.png             # icono PNG (Crewdeck lo sirve desde el equipo: nada se pide a internet)
featured-apps.json              # opcional: lista de carpetas destacadas
```

- `$AppID`, `$PUID`/`$PGID` y `$TZ` los rellena Crewdeck; lo que en CasaOS es `/DATA` es la carpeta de datos que elige quien instala.
- Antes de instalar, Crewdeck enseña los permisos que pide cada app (dispositivos, `privileged`, red del equipo, `docker.sock`…).
- Cambiar el compose de una app = Crewdeck avisa en Inicio de que hay versión nueva; actualizar se puede deshacer.

## Reglas para añadir una app

1. Imagen con versión fija (no `latest`) y de su proyecto oficial o de linuxserver.io, con versión para amd64 y arm64.
2. Nada de contraseñas reales en el compose: las que haga falta, como variables con valor de ejemplo y un aviso en `tips`.
3. Título, lema y descripción en `es_ES` y `en_US`.
4. Probarla en la VM de pruebas antes de hacer *push*.

Partes de esta tienda vienen de la [tienda de CasaOS](https://github.com/IceWhaleTech/CasaOS-AppStore) (Apache 2.0): ver `NOTICE`.

## Apps y sus dueños · Apps and their owners

| App | Proyecto · Project | Licencia · License |
|---|---|---|
| Actual Budget | [actualbudget.org](https://actualbudget.org) | MIT |
| AdGuard Home | [adguard.com](https://github.com/AdguardTeam/AdGuardHome) | GPL-3.0 |
| Audiobookshelf | [audiobookshelf.org](https://www.audiobookshelf.org) | GPL-3.0 |
| Calibre-Web | [github.com/janeczku/calibre-web](https://github.com/janeczku/calibre-web) | GPL-3.0 |
| File Browser | [filebrowser.org](https://filebrowser.org) | Apache-2.0 |
| FreshRSS | [freshrss.org](https://freshrss.org) | AGPL-3.0 |
| Home Assistant | [home-assistant.io](https://www.home-assistant.io) | Apache-2.0 |
| Homepage | [gethomepage.dev](https://gethomepage.dev) | GPL-3.0 |
| Immich | [immich.app](https://immich.app) | AGPL-3.0 |
| IT-Tools | [it-tools.tech](https://it-tools.tech) | GPL-3.0 |
| Jellyfin | [jellyfin.org](https://jellyfin.org) | GPL-2.0 |
| Jellyseerr | [github.com/fallenbagel/jellyseerr](https://github.com/fallenbagel/jellyseerr) | MIT |
| Kavita | [kavitareader.com](https://www.kavitareader.com) | GPL-3.0 |
| linkding | [linkding.link](https://linkding.link) | MIT |
| Mealie | [mealie.io](https://mealie.io) | AGPL-3.0 |
| Memos | [usememos.com](https://www.usememos.com) | MIT |
| Navidrome | [navidrome.org](https://www.navidrome.org) | GPL-3.0 |
| Nextcloud | [nextcloud.com](https://nextcloud.com) | AGPL-3.0 |
| ntfy | [ntfy.sh](https://ntfy.sh) | Apache-2.0 / GPL-2.0 |
| Paperless-ngx | [docs.paperless-ngx.com](https://docs.paperless-ngx.com) | GPL-3.0 |
| Pi-hole | [pi-hole.net](https://pi-hole.net) | EUPL-1.2 |
| Prowlarr | [prowlarr.com](https://prowlarr.com) | GPL-3.0 |
| qBittorrent | [qbittorrent.org](https://www.qbittorrent.org) | GPL-2.0 |
| Radarr | [radarr.video](https://radarr.video) | GPL-3.0 |
| Sonarr | [sonarr.tv](https://sonarr.tv) | GPL-3.0 |
| Stirling-PDF | [stirlingpdf.com](https://www.stirlingpdf.com) | MIT |
| Syncthing | [syncthing.net](https://syncthing.net) | MPL-2.0 |
| Uptime Kuma | [github.com/louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) | MIT |
| Vaultwarden | [github.com/dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden) | AGPL-3.0 |

Este repositorio solo contiene recetas (`docker-compose.yml`) que descargan cada app de su registro oficial: no redistribuye sus programas. Cada app es de sus autores y conserva su licencia.

This repository only holds recipes (`docker-compose.yml`) that pull each app from its official registry: it does not redistribute their software. Each app belongs to its authors and keeps its license.

## Marcas · Trademarks

Los nombres y logos de cada app son marcas de sus dueños y se usan solo para identificarlas. Crewdeck no está afiliado, patrocinado ni respaldado por ninguno de esos proyectos. Vaultwarden es una implementación independiente compatible con Bitwarden y no está relacionada con Bitwarden, Inc.

App names and logos are trademarks of their owners and are used only to identify them. Crewdeck is not affiliated with, sponsored or endorsed by any of these projects. Vaultwarden is an independent Bitwarden-compatible implementation and is not associated with Bitwarden, Inc.

