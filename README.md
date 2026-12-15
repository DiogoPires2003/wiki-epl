# Wiki EPL

Wiki de l'assignatura Enginyeria del Programari Lliure (UdL, curs 2026/27), desplegada amb [Wiki.js](https://js.wiki) 2.5.

- **URL:** https://wiki-epl.onrender.com
- **Aplicació:** Render (Web Service, pla Free, imatge `ghcr.io/requarks/wiki:2`)
- **Base de dades:** PostgreSQL a Neon
- **Còpia del contingut:** branca `contingut` d'aquest repositori (mòdul Git Storage de Wiki.js)

## Estructura

| Fitxer | Ús |
|---|---|
| `render.yaml` | Blueprint de Render per desplegar la wiki |
| `docker-compose.yml` | Entorn local amb Wiki.js + PostgreSQL |
| `.env.example` | Variables d'entorn necessàries |

## Desplegament

### 1. Base de dades (Neon)

1. Crear un projecte a Neon (regió Frankfurt).
2. Copiar les dades de connexió **directa** (host sense `-pooler`).

### 2. Aplicació (Render)

1. A Render: *New → Blueprint* i seleccionar aquest repositori.
2. Omplir les variables `DB_HOST`, `DB_USER`, `DB_PASS` i `DB_NAME` amb les dades de Neon.
3. Esperar que el servei arrenqui i obrir la URL.
4. Crear el compte d'administrador i posar la URL pública com a *Site URL*.

### 3. Configuració inicial

- **Grups:** grup d'edició per als membres; *Guests* només lectura.
- **Storage → Git:**
  - URL: `https://github.com/<usuari>/wiki-epl.git`
  - Branca: `contingut`
  - Autenticació: *Basic*, usuari de GitHub + token amb permís `repo`
- **General:** llicència dels continguts al peu de pàgina.

Per crear la branca de contingut buida:

```bash
git switch --orphan contingut
git commit --allow-empty -m "Branca de contingut de la wiki"
git push -u origin contingut
git switch main
```

## Entorn local

```bash
docker compose up -d
```

La wiki queda disponible a http://localhost:3000.

## Limitacions del pla Free de Render

- El servei s'atura després de 15 minuts sense trànsit; el primer accés posterior tarda aproximadament un minut.
- El sistema de fitxers és efímer; per això la base de dades és externa (Neon) i el contingut es replica a Git.

## Llicència

Continguts de la wiki: CC BY-SA 4.0.
