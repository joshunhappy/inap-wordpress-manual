# Manual del sitio INAP (WordPress)

Manual de uso del administrador de WordPress del sitio institucional del INAP, para Comunicación Social, publicado como sitio.

**En línea:** https://inap-wordpress-manual.vercel.app/

Astro + [Starlight](https://starlight.astro.build): menú lateral por partes, buscador (Pagefind), modo oscuro, accesible.

El tema está en otro repositorio: `inap-wordpress-site`. Este manual describe la versión del tema guardada en `tema.json`.

## Dónde se escribe

| Qué | Dónde |
| --- | --- |
| Texto del manual, numerado (1.1 … 12) | [`docs/manual-de-uso.md`](docs/manual-de-uso.md) |
| Capturas | [`docs/capturas/`](docs/capturas/), enlazadas en el manual |
| Versión del tema que describe | `tema.json` (se actualiza sola al compilar si el repo del tema está al lado) |

`scripts/dividir-manual.mjs` convierte el manual en páginas en cada `dev` y `build` (lo generado está en `.gitignore`):
una página por parte, enlaces internos reescritos, citas «> …» como notas.

## Comandos

Requiere Node 24 (`nvm use`).

```bash
npm install
npm run dev        # http://localhost:4321
npm run build      # → dist/
npm run capturas   # rehace las capturas desde el WordPress local del tema
npm run capturas -- 9-1 9-2   # solo las que empiezan así
```

`npm run build` avisa si un enlace interno del manual no tiene destino y falla si falta una captura.

## Capturas

`scripts/capturas.mjs` usa el WordPress local del repositorio del tema: por defecto `../wordpress`, o la carpeta de `INAP_WP`.
Antes: `docker compose up -d` en ese repositorio.

Abre el sitio con Chrome como el usuario Editor `comunicacion` (lo crea si no existe; entra con una cookie generada por wp-cli,
sin contraseña), toma cada pantalla de su lista y la guarda en `docs/capturas/`. Los recuadros naranjas marcan lo que explica el texto.
Crea un mensaje de contacto y una solicitud de muestra (datos ficticios), solo en el WordPress local.

Para agregar una: súmala a la lista `CAPTURAS` del script y enlázala en el manual, debajo de la parte que ilustra:

```md
![Texto alternativo](capturas/9-1-buscador-sitio.png)
*Pie de foto.*
```

## Cuando cambia el tema

Cada cambio del tema que se vea en el administrador o en el sitio lleva su cambio aquí:

1. La parte del manual actualizada (o una nueva, con su número, en el índice y en «Buscar por tarea»).
2. Las capturas nuevas o rehechas.
3. `npm run build` sin errores (actualiza `tema.json`).

Ramas (git flow): `main` = publicado (Vercel publica desde aquí); `develop` = lo que sigue; cada cambio en `feature/<nombre>`.

## Vercel

| Ajuste | Valor |
| --- | --- |
| Repositorio | `inap-wordpress-manual` |
| Root Directory | `./` |
| Framework | Astro (lo detecta solo) |
| Production Branch | `main` |
| Node.js | 24.x (de `package.json`) |

El sitio lleva `noindex`: es un manual interno. Para limitar quién lo ve, activar **Deployment Protection** en Vercel.
