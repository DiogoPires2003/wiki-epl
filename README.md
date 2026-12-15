# Wiki EPL

Wiki de l'assignatura Enginyeria del Programari Lliure (UdL, curs 2026/27) — BlocV-Actv-4.

## 1. URL d'accés

**https://wiki-epl.onrender.com**

## 2. Servidor / hosting

| Component | Servei | Detalls |
|---|---|---|
| Aplicació | [Render](https://render.com) — Web Service | Pla Free, regió Frankfurt, HTTPS gestionat per Render |
| Base de dades | [Neon](https://neon.tech) — PostgreSQL serverless | Pla Free, regió eu-central-1 (Frankfurt), connexió amb SSL |

Les dues peces són a la mateixa regió per reduir la latència entre l'aplicació i la base de dades.

## 3. Tecnologia i procediment de desplegament

### Tecnologia

```
Navegador ──HTTPS──▶ Render (contenidor Docker amb Wiki.js) ──SSL──▶ Neon (PostgreSQL)
```

- **Docker:** s'ha fet servir la imatge oficial `ghcr.io/requarks/wiki:2` (Wiki.js 2.5.317), sense cap Dockerfile propi.
- **Infraestructura com a codi:** el servei està definit al fitxer `render.yaml` (Blueprint de Render), versionat en aquest repositori.
- **Variables d'entorn:** la connexió a la base de dades es configura amb `DB_TYPE`, `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASS`, `DB_NAME` i `DB_SSL`. Les credencials s'han introduït al panell de Render i no es guarden al repositori (`.env.example` només en mostra l'estructura).

### Procediment seguit

1. **Prova en local.** Amb `docker-compose.yml` es va aixecar Wiki.js amb un PostgreSQL 17 local per validar la imatge i l'assistent d'instal·lació.
2. **Base de dades.** Es va crear un projecte a Neon i se'n van extreure les dades de connexió directa (sense el *pooler*, perquè Wiki.js manté connexions persistents).
3. **Repositori.** Es va publicar aquest repositori a GitHub amb el `render.yaml`.
4. **Desplegament.** A Render es va crear un *Blueprint* a partir del repositori i es van omplir les credencials de Neon. Render va descarregar la imatge i va arrencar el contenidor.
5. **Instal·lació de Wiki.js.** Des del navegador es va completar l'assistent: compte d'administrador i *Site URL* pública.

### Decisions d'arquitectura

- **Base de dades externa a Render.** El sistema de fitxers dels serveis gratuïts de Render és efímer i el PostgreSQL gratuït de Render caduca als 30 dies. Com que Wiki.js 2 desa pàgines i fitxers pujats a la base de dades, tenir-la a Neon garanteix que el contingut persisteix durant tot el curs (incloent-hi l'Actv-5).
- **Versió 2.5 en lloc de la 3.x.** Wiki.js 3.0 va sortir com a estable l'1 de novembre de 2026 i és una reescriptura completa. Per a un desplegament amb termini curt s'ha preferit la branca 2.5, madura i àmpliament documentada.

### Limitacions conegudes

- El pla Free de Render atura el servei després de 15 minuts sense trànsit; el primer accés posterior tarda aproximadament un minut.
- La instància disposa de 512 MB de RAM.

## 4. Característiques destacades de Wiki.js

- **Programari lliure:** llicència AGPL-3.0, codi a [github.com/requarks/wiki](https://github.com/requarks/wiki).
- **Diversos editors:** Markdown amb vista prèvia, editor visual (WYSIWYG) i HTML.
- **Control d'accés granular:** grups amb permisos per a seccions concretes de la wiki; accés de lectura per a convidats.
- **Autenticació flexible:** comptes locals i proveïdors externs (Google, GitHub, Microsoft, LDAP…).
- **Sincronització amb Git:** el contingut es pot replicar com a fitxers `.md` en un repositori Git, cosa que dona còpia de seguretat i un historial fora de la wiki.
- **Historial de versions:** cada pàgina guarda les revisions i permet comparar-les i restaurar-les.
- **Gestió de fitxers multimèdia**, cerca integrada, comentaris a les pàgines i navegació personalitzable.
- **Internacionalització:** interfície traduïda a desenes d'idiomes, amb suport UTF-8.
- **Desplegament senzill amb Docker**, amb imatge oficial mantinguda pel projecte.

## 5. Justificació de l'elecció

Es van comparar els tres motors proposats a l'assignatura:

| | DokuWiki | MediaWiki | Wiki.js |
|---|---|---|---|
| Llicència | GPL-2.0 | GPL-2.0 | AGPL-3.0 |
| Tecnologia | PHP, fitxers plans | PHP + BD SQL | Node.js + PostgreSQL |
| Sintaxi | Pròpia | Wikitext propi | Markdown |
| Control d'accés | ACL integrades | Bàsic, complex de restringir | Grups i permisos per secció |
| Escala pensada | Petita / mitjana | Molt gran (Wikipedia) | Petita / mitjana |

**Per què Wiki.js:**

- **Markdown.** És la sintaxi que ja fem servir en repositoris i documentació; no cal aprendre'n una de nova com passa amb DokuWiki o MediaWiki.
- **Integració amb Git.** Encaixa amb la manera de treballar d'un grup d'enginyeria i facilita conservar el contingut fora de la plataforma.
- **Permisos per grups.** Permet que el grup editi i que el professorat només llegeixi, sense configuracions complexes.
- **Desplegament contenidoritzat.** Una imatge oficial i variables d'entorn: el desplegament és reproduïble i es pot descriure com a codi.

**Per què no les altres:**

- **MediaWiki** està dissenyada per a projectes enormes. Per a un grup de 2–3 persones és sobredimensionada, i restringir-ne l'accés no és trivial.
- **DokuWiki** és molt lleugera i no necessita base de dades, cosa que la fa ideal per a un hosting PHP gratuït. Però la sintaxi pròpia, la interfície més antiquada i l'absència de sincronització amb Git van pesar més.

**Punts febles de Wiki.js (esperit crític):**

- Necessita un servidor amb Node.js i una base de dades: no es pot allotjar en un hosting estàtic ni en un hosting PHP gratuït. Això ens ha obligat a combinar dos serveis (Render + Neon).
- L'ecosistema de connectors és molt més petit que el de DokuWiki o MediaWiki.
- La transició a la versió 3.0 no permet actualitzar directament des de la 2.x (cal exportar i importar) i la 3.0 només admet PostgreSQL. Si la wiki tingués llarga durada, caldria planificar aquesta migració.
- La comparativa de l'assignatura indica com a darrera versió estable una del 2022; la informació està desfasada, ja que la 3.0 estable va sortir el novembre de 2026.

## 6. Llicència dels continguts

Els continguts de la wiki es publiquen sota **[Creative Commons Reconeixement-CompartirIgual 4.0 (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.ca)**.

**Justificació:**

- **És una llicència lliure** segons la Free Software Foundation i la definició de *Free Cultural Works*: permet usar, estudiar, modificar i redistribuir el contingut.
- **És *copyleft*.** Les obres derivades s'han de distribuir amb la mateixa llicència, de la mateixa manera que l'AGPL ho exigeix al codi de Wiki.js. Així el contingut no es pot tancar.
- **Exigeix reconeixement.** Es conserva l'autoria del grup sobre la feina feta.
- **És l'estàndard de les wikis.** És la llicència de Wikipedia, de manera que el contingut es pot intercanviar amb altres wikis lliures.

**Alternatives descartades:**

- **CC BY:** permet que tercers publiquin versions modificades amb una llicència tancada.
- **CC0 / domini públic:** renuncia al reconeixement de l'autoria.
- **GNU FDL:** pensada per a manuals de programari; és més feixuga (seccions invariants, obligació d'incloure el text complet de la llicència) i Wikipedia mateixa l'ha substituït per CC BY-SA.
- **Llicències amb clàusula NC o ND:** no són lliures, perquè restringeixen l'ús comercial o la modificació.

Nota: la llicència dels continguts (CC BY-SA 4.0) és independent de la del programari (AGPL-3.0). Les llicències de programari no són adequades per a textos.
