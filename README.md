# nanobot (imagen Docker)

Imagen Docker de [HKUDS/nanobot](https://github.com/HKUDS/nanobot) construida automáticamente a partir de los releases oficiales y publicada como paquete público en GHCR.

```bash
docker pull ghcr.io/sernafa/nanobot:latest
```

## Cómo funciona

El workflow [`.github/workflows/build-image.yml`](.github/workflows/build-image.yml) se ejecuta **a diario** (cron `17 4 * * *`) y también manualmente (`workflow_dispatch`):

1. Resuelve el último tag estable de `HKUDS/nanobot` con `git ls-remote` (sin clonar nada y sin consumir cuota de la API).
2. Comprueba si `ghcr.io/sernafa/nanobot:<tag>` ya existe en GHCR (consultando el manifest de forma anónima).
3. Si no existe, construye la imagen **directamente desde el contexto remoto** `https://github.com/HKUDS/nanobot.git#<tag>` (BuildKit descarga el código, no hay checkout del upstream) y la publica.

## Qué incluye la imagen

| Parámetro | Valor |
|---|---|
| Plataforma | `linux/amd64` |
| `NANOBOT_EXTRAS` | `api,documents,langfuse,pdf` |
| `NANOBOT_CHANNELS` | `email,telegram,websocket,whatsapp` |
| Tags | `v<versión>` por cada release upstream + `latest` |

Si quieres cambiar plataformas, canales o extras, edita el paso *Build and push image* del workflow.

## Uso

La imagen ejecuta `nanobot` como usuario no-root (`nanobot`, UID 1000) y expone los puertos `18790` (WebUI) y `8765`. Monta un volumen para los datos:

```bash
docker run -d --name nanobot \
  -p 18790:18790 -p 8765:8765 \
  -v nanobot-data:/home/nanobot/.nanobot \
  ghcr.io/sernafa/nanobot:latest
```

Para el resto de la configuración (proveedores de IA, canales, gateway), sigue la documentación oficial: <https://github.com/HKUDS/nanobot>.

> **Nota**: imagen no oficial mantenida por [sernafa](https://github.com/sernafa). El software es [nanobot de HKUDS](https://github.com/HKUDS/nanobot) (MIT).
