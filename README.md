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

1. Imagen con versión fija (no `latest`) y de su proyecto oficial o de linuxserver.io.
2. Nada de contraseñas reales en el compose: las que haga falta, como variables con valor de ejemplo y un aviso en `tips`.
3. Título, lema y descripción en `es_ES` y `en_US`.
4. Probarla en la VM de pruebas antes de hacer *push*.

Partes de esta tienda vienen de la [tienda de CasaOS](https://github.com/IceWhaleTech/CasaOS-AppStore) (Apache 2.0): ver `NOTICE`.

## Apps y sus dueños · Apps and their owners

| App | Proyecto · Project | Licencia · License |
|---|---|---|
| Home Assistant | [home-assistant.io](https://www.home-assistant.io) | Apache-2.0 |
| Immich | [immich.app](https://immich.app) | AGPL-3.0 |
| Jellyfin | [jellyfin.org](https://jellyfin.org) | GPL-2.0 |
| Navidrome | [navidrome.org](https://www.navidrome.org) | GPL-3.0 |
| Nextcloud | [nextcloud.com](https://nextcloud.com) | AGPL-3.0 |
| Pi-hole | [pi-hole.net](https://pi-hole.net) | EUPL-1.2 |
| Syncthing | [syncthing.net](https://syncthing.net) | MPL-2.0 |
| Uptime Kuma | [github.com/louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) | MIT |
| Vaultwarden | [github.com/dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden) | AGPL-3.0 |

Este repositorio solo contiene recetas (`docker-compose.yml`) que descargan cada app de su registro oficial: no redistribuye sus programas. Cada app es de sus autores y conserva su licencia.

This repository only holds recipes (`docker-compose.yml`) that pull each app from its official registry: it does not redistribute their software. Each app belongs to its authors and keeps its license.

## Marcas · Trademarks

Los nombres y logos de cada app son marcas de sus dueños y se usan solo para identificarlas. Crewdeck no está afiliado, patrocinado ni respaldado por ninguno de esos proyectos. Vaultwarden es una implementación independiente compatible con Bitwarden y no está relacionada con Bitwarden, Inc.

App names and logos are trademarks of their owners and are used only to identify them. Crewdeck is not affiliated with, sponsored or endorsed by any of these projects. Vaultwarden is an independent Bitwarden-compatible implementation and is not associated with Bitwarden, Inc.

