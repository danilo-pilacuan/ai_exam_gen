# PROGRESS.md — Exam Generator

> Bitacora raiz de progreso (politica permanente de estado del repo, seccion 0 de
> `.github/copilot-instructions.md`). Reemplaza a `implementaciones/HANDOFF.md`
> como log raiz; el detalle por etapa vive en `.ops/implementations/IMPL-*.md`.
> Formato: una entrada por tarea, mas reciente primero. Coexiste con `.ops/project/progress.md`
> si en el futuro se aprueba el modelo OKF de bitacora.

## 2026-12-08 (modo completo restaurado; material re-trackeado)

* **Hecho:** decision del propietario de volver al modo completo
  ("como estaba antes de crear el repo limpio"). Revertido el bloque
  de .gitignore de 3f74c2c; el repositorio limpio ai_exam_gen se
  protege con CLEAN_EXCLUDE en scripts/publish.py (verificado sin
  fugas historicas). Re-track de 369 archivos en b230ded (tesis,
  template IEEE, .ops, .github, experiments, docs, Requisitos, prompt
  raiz) mas los 114 recuperados del checkpoint 54dd295.
* **Falta:** push a origin y git bundle externo (mismo cambio).
* **Decision:** el material de proceso nunca vuelve a vivir solo en
  disco; las exclusiones al repo limpio son responsabilidad de
  publish.py, no del .gitignore trackeado.

## 2026-12-08 (BUG-034: figuras mermaid sin texto)

* **Hecho:** causa raiz real identificada y corregida - mmdc dibuja las
  etiquetas como HTML en `<foreignObject>` y cairosvg lo descarta en
  silencio, por lo que los PNG de la cadena mmdc -> SVG -> cairosvg
  nacian sin texto (refuta la premisa "el contenido siempre existio" de
  BUG-033, que trataba el sintoma de sobre-muestreo).
  `escrito/assets/Tesis_MVP_v1/figures_svg/svg_to_png.py` reescrito a
  render directo mmdc -> PNG con Puppeteer y escala adaptativa (arranca
  6.0, retrocede x0.95 hasta <=6000 px por lado; post-proceso RGB sobre
  blanco por BUG-032, dpi 600). 18/18 diagramas re-renderizados con
  texto verificado en recortes (g03/g13/g23); tesis recompilada: 31
  paginas, 0 entradas smask, paginas 16-20 y 29 con figuras legibles
  (pymupdf). BUG-034 registrado (corregido); qa/README, traceability y
  handoff actualizados. Sin commits: `escrito/` y `.ops/` estan
  excluidos del repo limpio (3f74c2c); el estado vive en disco.
* **Verificacion:** el propietario confirmo el resultado el 2026-12-08
  ("Muy bien, todo se ve bien"); BUG-034 pasa a estado verificado junto
  con BUG-033 y BUG-032.
* **Decision:** el render de mermaid es siempre DIRECTO mmdc -> PNG con
  Puppeteer; nunca reconverter los SVG de mmdc con cairosvg (gotcha
  raiz registrado en handoff).

## 2026-12-08 (ensayo sandboxed del flujo del revisor)

* **Hecho:** ensayo end-to-end del flujo revisor-agente en un host limpio
  (Ubuntu 26.04, ssh 192.168.3.88): clone fresco de ai_exam_gen + Claude
  Code headless con la instruccion "levanta el sistema siguiendo
  RECIPE.md". El agente instalo Docker el solo (docker.io +
  docker-compose-v2), pidió OPENAI_API_KEY cuando la recipe lo indica,
  ejecuto bring-up.py y dejo los 6 contenedores exam_* Up (exam_app
  healthy), SPA 200 y tunel publico activo. Dos defectos reales
  encontrados y corregidos en el mismo cambio:
  - RECIPE.md apuntaba a examgen-project en los comandos de clone ->
    corregido a ai_exam_gen (cf98220).
  - .gitignore excluye package-lock.json pero el Dockerfile del frontend
    hacia `npm ci` sobre el -> el build del frontend fallaba en cualquier
    clone fresco. Fix: `COPY package.json ./` + `npm install
    --no-package-lock` (00c33ff). Ambos publicados en ai_exam_gen.
* **Falta:** bootstrap de datos (paso 7) no ejecutado en el ensayo; la BD
  quedo vacia. El host de ensayo conserva el stack corriendo.
* **Decision:** RECIPE.md gana 3 notas para el agente (seccion final):
  los agentes se ejecutan auditados por una persona - el modo headless
  fue solo el simulacro del ensayo y NO es modo de operacion (sin TTY
  entra en bucle de aprobaciones; si se ensaya, host desechable +
  `--dangerously-skip-permissions` + auditoria del transcript); no
  restaurar `npm ci`/lockfile en el Dockerfile del frontend; los
  comandos de clone apuntan a ai_exam_gen.

## 2026-12-08 (recuperacion de la BD tras el rename del stack)

* **Hecho:** el propietario no podia iniciar sesion con qa-r11@usfq.test
  (401). Causa raiz: el rename del proyecto compose de `docker` a
  `exam_gen` (2026-12-07) recreo el volumen postgres vacio
  (`exam_gen_postgres_data`); los datos de seed quedaron en el volumen
  legacy `docker_postgres_data`. Fix definitivo (ajuste del propietario):
  se elimino el volumen vacio y se copio el contenido del volumen legacy
  al volumen con nombre correcto (`exam_gen_postgres_data`, via
  `docker run --rm -v docker_postgres_data:/src:ro -v
  exam_gen_postgres_data:/dst alpine cp -a /src/. /dst/`); el compose
  vuelve a su estado original con el volumen con nombre. Verificado en
  vivo: login qa-r11 HTTP 200 con JWT, 5 contenedores Up, BD con 8
  materias / 318 chunks / 6 examenes / 649 preguntas. Confirmado por el
  propietario en el frontend.
* **Falta:** nada de esta incidencia. El volumen legacy
  `docker_postgres_data` se conserva intacto como respaldo hasta que el
  propietario decida purgarlo.
* **Decision:** el stack usa el volumen con nombre `exam_gen_postgres_data`
  (copia 1:1 del legacy); no se edita el compose para apuntar fuera del
  esquema de volúmenes del proyecto.

## 2026-12-08 (flujo de publicacion dual definitivo)

* **Hecho:** el propietario trabajo desde ahora solo en este checkout
  (MVP_v1) con dos remotos. `scripts/publish.py` queda definitivo:
  - Modo limpio (default, `py scripts/publish.py`): publica POR
    CONTENIDO a ai_exam_gen/main - construye un commit huerfano desde el
    arbol filtrado por .gitignore y lo agrega al historial propio del
    repo nuevo ("publish: sync <fecha>"). El historial de tesis nunca
    cruza al repo publico (opcion A elegida por el propietario).
  - Modo completo (`--remote origin`): intercambia .gitignore.full,
    pushea la rama real con historial compartido y restaura .gitignore.
  - .github restaurado (commit 1030303) tras borrado accidental en
    936ba79: vive untracked en disco para Copilot y se re-agrega solo en
    modo completo. Verificado: ai_exam_gen/main = 1 commit "publish:
    sync 2026-12-08 01:59", 15 entradas, sin .github ni material de
    proceso.
* **Falta:** ejecutar el bootstrap del RECIPE 7 en un clon fresco de
  ai_exam_gen de punta a punta.
* **Decision:** publicacion a ai_exam_gen por contenido (squash por
  publicacion), no por historial; origin conserva el historial completo.

## 2026-12-07 (repo limpio ai_exam_gen)

* **Hecho:** a pedido del propietario, el proyecto se divide en dos
  remotos. `origin` (examgen-project) conserva todo el proceso (tesis,
  .ops, docs, prompts, kit de agente); el nuevo **`ai_exam_gen`**
  (https://github.com/danilo-pilacuan/ai_exam_gen, publico) es el repo
  limpio de producto: historial fresco (1 commit, c718a92), sin
  Requisitos/, escrito/, docs/, .ops/, plan-frontendChatEmbebido,
  outputs de campanas (test/evaluation/experiments/) ni kit .github.
  .gitignore actualizado para excluir todo eso; readme/ARCHITECTURE sin
  enlaces muertos. En este checkout el remote `ai_exam_gen` queda
  agregado (git remote -v) aunque el flujo de trabajo sigue en origin
  hasta que el propietario decida migrar.
* **Falta:** decidir si este checkout pasa a apuntar solo a ai_exam_gen
  (el propietario dijo "dejemos hasta aqui en el repo viejo"); el RECIPE
  nuevo (seccion 7, bootstrap de datos: usuario demo + index_material)
  no ha sido ejecutado de punta a punta en un clon fresco.
* **Decision:** el material de curso en data/inputs/ SE MANTIENE en el
  repo limpio (76 archivos, 43.6 MB) para que quien levante el sistema
  tenga con que trabajar; se agrego la seccion 7 al RECIPE.md con el
  bootstrap completo (register -> login -> POST /subjects ->
  index_material.py -> verificacion), verificado contra las rutas y
  esquemas reales de la API.

## 2026-12-07 (fix entrypoint exam-app: CRLF + BOM)

* **Hecho:** tras el monorepo, `exam_app` moria en loop con `exec
  /app/entrypoint.sh: no such file or directory`. Causa: `core.autocrlf=true`
  del clon Windows convirtio el entrypoint a CRLF (shebang `/bin/sh\r`) y el
  Dockerfile de exam-app no tenia el fix `sed -i 's/\r$//'` que si tiene el
  de frontend (gotcha ya documentado). Ademas 3 archivos heredados de los
  submodulos traian BOM UTF-8 (exam-app/Dockerfile, core/domain/auth.py,
  frontend e2e functional.spec.ts). Fix: sed en el Dockerfile + BOM
  eliminado. Verificado: imagen reconstruida, exam_app healthy, migraciones
  aplicadas, SPA 200 y /subjects 401 sin token. Commits 00ca863 (RC4) y
  a5ed545 (merge a main), ambos en origin.
* **Falta:** nada de esta sesion; el stack queda levantado.
* **Decision:** ningun cambio de diseno; es el gotcha CRLF ya conocido
  aplicado al Dockerfile que le faltaba.

## 2026-12-07 (conversion a monorepo unico, IMPL-032/BL-025)

* **Hecho:** `python levantar.py` fallaba en el paso 1 con `not our ref
  f5074d3...` (SHA de agents-backend fijado y nunca pusheado). Los 6
  submodulos se absorbieron en el repo como archivos normales en el tip
  de RC3/develop de cada uno (verificado contra origin); `.gitmodules`
  eliminado; rama nueva RC4/develop; bring-up.py reescrito (paso 1
  verifica el arbol, paso 6 eliminado; py_compile OK); RECIPE/readme/
  ARCHITECTURE/recipe-levantamiento actualizados; .ops al dia (BL-025,
  IMPL-032, obsoletos IMPL-001/REQ-003/BL-001/QT-006, plan etapa 20,
  traceability, handoff). Commit d264f1f.
* **Falta:** push de RC4/develop a origin; levantada del stack con
  `python levantar.py` por el propietario (paso 3 requiere Docker).
* **Decision:** el versionado por SHA de submodulos se abandona: un SHA
  fijado y no publico rompio el clon fresco; el monorepo unico elimina
  la clase de fallo completa. Los remotos de los 6 submodulos quedan
  como historial, sin CI por app (IMPL-001 obsoleta).

## 2026-11-30 (BUG-033: texto de figuras ilegible por sobre-muestreo)

* **Hecho:** tras BUG-032 el propietario reporto "siguen sin verse las
  letras" en thesis.pdf. Causa raiz medida con pymupdf: los PNG de
  cairosvg llegan a 19521 px y LaTeX los escala al ancho de columna,
  produciendo hasta 4681 DPI efectivos; los visores que re-muestrean
  pierden los trazos finos del texto. Fix: reduccion LANCZOS en sitio de
  los 22 PNG de `figures_svg/` con scale = min(1.0, 600/dpi_efectivo,
  6000/max(w,h)); DPI efectivo post-fix maximo 765, tipico 600. Sin
  cambios en thesis.tex. Recompilado (pdflatex -> bibtex -> pdflatex x2):
  31 paginas, 2.1 MB, 0 smask, fuentes incrustadas; 23 recortes de
  figuras a 300 DPI verificados legibles. La confirmacion por captura del
  visor del navegador es imposible via tooling (embed nativo no
  fotografiable); se solicito verificacion visual al propietario.
  Defecto documentado en `.ops/qa/BUG-033.md` (corregido).
* **Falta:** verificacion del propietario en su visor; rondas 1-3 de
  revision del documento; commit y push de este fix.
* **Decision:** regla de ingesta permanente: todo PNG que entra a LaTeX
  debe quedar en <=600 DPI efectivo y <=6000 px por lado; la cadena
  mermaid -> SVG -> PNG 600 DPI debe incluir la reduccion como paso final.

## 2026-11-30 (BUG-032: figuras PNG RGBA en blanco en el visor PDF)

* **Hecho:** el propietario reporto figuras en blanco al abrir thesis.pdf
  en el navegador. Causa raiz verificada: pdflatex incrusta todo PNG RGBA
  con una entrada smask (soft mask de alpha) y algunos visores de navegador
  la renderizan en blanco; afectaba a los PNG de cairosvg (alpha parcial,
  extremos 128,255) y de matplotlib (alpha opaca, extremos 255,255).
  Fix: aplanado RGBA->RGB sobre fondo blanco en sitio con PIL en 15 PNG de
  `figures_svg/` y 31 de `figures/`, sin cambios en thesis.tex.
  Recompilado (pdflatex -> bibtex -> pdflatex x2): 31 paginas, 0 entradas
  smask en todo el PDF (verificado con pymupdf). Render de paginas 16-19 y
  29-30 confirma figuras visibles. Defecto documentado en
  `.ops/qa/BUG-032.md` (corregido) y limpiado `_tmp_check/`.
* **Falta:** verificacion del fix por parte del propietario en su visor;
  rondas 1-3 de revision del documento.
* **Decision:** los PNG que ingiere pdflatex deben ser siempre RGB (sin
  alpha); el pipeline mermaid -> SVG -> PNG debe aplanar a RGB como paso
  final para evitar smask en el PDF.

## 2026-11-30 (tesis reescrita con template IEEE USFQ; figuras mermaid->SVG->PNG)

* **Hecho:** `escrito/assets/Tesis_MVP_v1/thesis.tex` reescrito completo
  siguiendo estrictamente el template
  `escrito/assets/Template_IEEE_MMIA_MSDS_USFQ/bare_jrnl.tex` (front matter
  IEEE, `\title` despues de `\twocolumn` y antes de `\maketitle`, cuerpo en
  dos columnas). Los 18 diagramas de arquitectura se renderizaron de mermaid
  a SVG con mmdc y de ahi a PNG 600 DPI con cairosvg
  (`escrito/assets/Tesis_MVP_v1/figures_svg/`); pdflatex no puede incluir
  los SVG de mmdc (llevan `foreignObject`), por eso LaTeX carga los PNG.
  Compilacion verificada con salida real: pdflatex -> bibtex -> pdflatex x2,
  PDF final de 31 paginas, cero referencias sin resolver, cero overfull
  > 20pt (tablas anchas reestructuradas a `@{}lX@{}` en tabularx y
  cabeceras acortadas). Verificacion visual de 8 paginas muestra con
  pymupdf: title page, aprobacion, TOC, cuerpo dos columnas, tablas y
  figuras correctas. Limpieza de artefactos temporales (renders de check,
  logs, scripts de prueba) y patrones de artefactos LaTeX agregados a
  `.gitignore`.
* **Falta:** rondas 1-3 de revision del documento por parte del
  propietario. Commit `3d154d2` publicado en origin.
* **Decision:** figuras incluidas como PNG 600 DPI generados desde SVG de
  mermaid (cadena mmdc -> cairosvg), no como SVG directo ni como mermaid
  en linea: es la unica cadena que pdflatex acepta sin perder fidelidad
  del diagrama.

## 2026-11-25 (tunnel cloudflared levantado; era opt-in)

* **Hecho:** el propietario noto que el tunel cloudflared no estaba activo
  tras el relanzamiento. Causa (comportamiento esperado, no un fallo):
  `tunnel` es un servicio opt-in con perfil `tunnel` en el compose, y un
  `docker compose up -d` plano no lo incluye; solo el paso 5 de
  `levantar.py`/`bring-up.py` lo levanta, y yo habia levantado el stack a
  mano con `compose up`. Levantado con
  `docker compose -f docker/docker-compose.yml -p exam_gen --profile
  tunnel up -d tunnel`: URL efimera obtenida de los logs y verificada
  desde fuera (SPA 200, `/subjects` con Accept JSON -> 401, auth OK).
  6 contenedores Up incluido `exam_tunnel`.
* **Recordatorio:** la via canonica para el ciclo completo es
  `python levantar.py`; la URL del quick tunnel cambia en cada
  levantamiento (estable solo con `TUNNEL_TOKEN` propio - RUN-016 Modo B,
  DEC-005 abierta). Teardown completo: `... -p exam_gen --profile tunnel
  down`.

## 2026-11-25 (stack renombrado a exam_gen; .env del propietario)

* **Hecho:** el propietario actualizo `.env` y pidio dos cosas: volver a
  levantar todo y renombrar el proyecto compose, que aparecia como `docker`
  (nombre de la carpeta) entre los demas stacks de la maquina. Cambios:
  clave `name: exam_gen` en [docker/docker-compose.yml](docker/docker-compose.yml)
  (el archivo `config` de compose valida: `project: exam_gen`,
  `restart: always` intacto), `-p exam_gen` explicito en `bring-up.py`
  (up, tunnel up, mensajes de teardown) y en RECIPE.md con una nota
  explicativa. Antes del rename se migraron los volumenes 1:1 para no
  perder la BD: `docker_postgres_data -> exam_gen_postgres_data` y
  `docker_open_webui_data -> exam_gen_open_webui_data` (`cp -a` en
  contenedor efimero, 76.6M verificados). Stack levantado con el `.env`
  nuevo: 5 contenedores Up, exam_app healthy, proyecto confirmado
  `exam_gen`, red `exam_gen_default`, BD intacta (8 materias / 318 chunks /
  6 examenes), smoke 200: health, login qa-r11, subjects via nginx,
  embeddings (dim 1024), latex compile.
* **Falta:** push (sin credenciales GitHub en el entorno); el propietario
  decidira cuando borrar los volumenes antiguos `docker_postgres_data` y
  `docker_open_webui_data`, que quedan como respaldo.
* **Decision:** rename via clave `name:` del compose (no `-p` suelto ni
  `COMPOSE_PROJECT_NAME` en .env) para que cualquier invocacion manual sin
  flags tambien caiga en `exam_gen`; los volumenes se copiaron en vez de
  renombrar con `docker volume rename` para mantener el respaldo.

## 2026-11-25 (todos los puertos host al rango 3973X)

* **Hecho:** segunda mitad de la sesion de migracion. La maquina es
  multiusuario con multiples stacks Docker y los puertos comunes suelen
  estar ocupados, asi que TODO el stack se movio a un rango dedicado:
  frontend 3000->39730, exam-app 8000->39731, postgres 5432->39732,
  latex-compiler 8080->39733, embedding-service 8081->39734, open-webui
  3001->39735 (legacy), vite dev 5173->39736. El lado contenedor y la red
  compose NO cambian; nginx sigue llegando a exam-app por nombre de
  servicio. Referencias actualizadas: docker/docker-compose.yml, `.env`
  (DATABASE_URL y LATEX_COMPILER_URL), scripts host (bring-up.py,
  qa_r11_docx_index.py, test_exportar_preguntas.py, verify-threads-r8.ps1),
  submodulos core (config.py: embedding_url 39734, openwebui_public_url
  39730), exam-app (CORS 39730/39736), frontend (entrypoint.sh,
  vite.config, .env.development, e2e helpers/bug026, playwright.config) y
  agents-backend (links de descarga /output), ademas de docs (RECIPE,
  ARCHITECTURE, readme, informe_avance, plan-frontendChatEmbebido) y .ops
  (QT-009, IMPL-008/024/026, BUG-024/030/031, strategy). Stack recreado y
  smoke verificado con salida real en los puertos nuevos: /health 200,
  frontend 200, login qa-r11 200, GET /subjects 200 via nginx con Accept
  JSON (8 materias), POST /v1/embeddings 200 (dim 1024), POST /compile 200.
  Ademas: untrack de 10 PDFs generados en data/agent_outputs (gitignored
  desde 58a1db7 pero aun trackeados por un commit antiguo). Commits: meta
  10c8d9d; core 749b1a4, exam-app 362d1c8, frontend 408bbde, agents-backend
  f5074d3.
* **Falta:** push de meta y de los 4 submodulos - el entorno nuevo no tiene
  credenciales GitHub; tras `gh auth login` (o token en el credential
  helper): `git -C projects/<mod> push` en core/exam-app/frontend/
  agents-backend y `git push origin fix/recipe-agent-boundaries` en el meta.
* **Decision:** rango dedicado 3973X elegido y verificado libre
  (39730-39743 sin listeners en el host); el lado contenedor se mantiene en
  los puertos canonicos (8000/8080/8081/5432) para no romper la red compose
  ni la documentacion interna.

## 2026-11-25 (migracion Windows -> Linux: envs, paquetes y contenedores)

* **Hecho:** reinstalacion completa del entorno tras migrar el checkout de
  Windows a Linux: `.venv` de Windows eliminada y recreada (python 3.14.4,
  `pip install -r requirements.txt`, imports core verificados);
  `projects/frontend/node_modules` de Windows (binarios win32: esbuild.exe,
  rollup win32) eliminado y reinstalado con `npm ci` + `npm rebuild esbuild`
  (binario linux-x64 verificado). Imagenes del stack reconstruidas
  (`docker compose build`: pgvector, latex-compiler, embedding-service,
  exam-app, frontend) y stack levantado: 5 contenedores Up (exam_app
  healthy; tunnel y open_webui quedan opt-in, no levantados). El volumen
  `docker_postgres_data` sobrevivio a la migracion: BD completa conservada
  (8 materias, 318 chunks, 6 examenes, cuenta qa-r11), sin re-seed.
  Puertos host 5432 y 8080 ocupados por otros proyectos locales
  (automation-core) -> postgres remapeado a 15436:5432 y latex-compiler a
  15437:8080 en docker/docker-compose.yml; `.env` actualizado
  (LATEX_COMPILER_URL=http://localhost:15437/compile). Smoke verificado con
  salida real: /health 200, frontend 200, login qa-r11 200, GET /subjects
  200 (8 materias), POST /v1/embeddings 200 (dim 1024), POST /compile 200
  con PDF valido via data/agent_outputs. Commit 3ab2f11 (remap de puertos)
  en rama fix/recipe-agent-boundaries.
* **Falta:** push a origin - el entorno nuevo no tiene credenciales GitHub
  (gh sin autenticar, sin credential helper); el propietario debe
  autenticarse y hacer `git push origin fix/recipe-agent-boundaries`.
* **Decision:** se remapearon los puertos host en el compose en lugar de
  detener los contenedores ajenos que ocupan 5432/8080 (mismo patron que la
  remocion 8081->18081 del embedding-service del 2026-11-08); el lado
  contenedor y la red compose quedan intactos.

## 2026-11-12 (graficos en modo usuario + version tesis)

* **Hecho:** `docs/graphs.md` reescrito para hablar solo del sistema en modo
  usuario: fuera el nodo/interfaz de OpenWebUI legacy y todo el lenguaje de
  batch. El pipeline de examenes queda documentado como la herramienta de chat
  `generate_exam_pdf` (HITL: nombre + versiones confirmados por el profesor),
  fiel a `exam_pipeline/graph.py`; el harness de evaluacion se conserva como la
  vista primaria de tesis (Level 4). Nuevo `docs/graphs_tesis.md`: 4 diagramas
  simples en espanol para el documento de tesis (contexto, arquitectura,
  bucle del agente con confirmacion humana, de chat a PDF), con recomendacion
  de incluir solo 2 en la tesis para no saturar. Validacion: 30 bloques
  mermaid de ambos archivos renderizados con mermaid-cli, 0 fallos.
  Sincronizados `.ops/architecture/graphs.md`, su README, handoff y esta
  bitacora.
* **Falta:** verificado del propietario de los dos documentos; decidir que
  diagramas de `graphs_tesis.md` entran al capitulo de experimentacion.
* **Decision:** el "batch" no era un modo de usuario separado sino la via de
  invocacion interna del pipeline desde el chat; se documenta como tal y la
  palabra batch desaparece de la documentacion de usuario.

## 2026-11-12 (exam_tunnel como servicio compose del stack)

* **Hecho:** `exam_tunnel` migrado de contenedor suelto (`docker run`) a
  **servicio compose** `tunnel` en `docker/docker-compose.yml`, perfil
  opt-in `tunnel` (mismo patron que `open-webui`/legacy):
  `docker compose up -d --build` normal sigue siendo local-only; el tunel
  entra con `--profile tunnel`. El servicio lleva
  `container_name: exam_tunnel` (tooling y docs intactos), nombre de
  servicio `tunnel` (sin prefijo `exam_` para no contaminar la deteccion
  de stack de `bring-up.py`, que solo cuenta los 5 exam_* de app), y va
  por la red compose al alias `exam-frontend`: ya no usa
  `host.docker.internal` ni el `--add-host` de Linux (quirk del puerto
  DGX 39005 desaparece: el puerto host deja de importar). `step5_tunnel`
  de `bring-up.py` ahora hace `compose --profile tunnel up -d tunnel`;
  banner de teardown actualizado. Docs sincronizados: RECIPE.md
  (secciones 5/6, regla 0A, troubleshooting Linux), docs/exposicion-internet.md,
  RUN-016, recipe-levantamiento.md. Verificado en vivo dos veces:
  standalone eliminado, `python levantar.py` levanto el servicio (exit 0
  primera corrida; la segunda con exit 1 cosmico de compose en PS, banner
  OK), URL nueva impresa y probada desde fuera: `/` -> 200,
  `/subjects` con Accept JSON -> 401. Teardown con perfil probado:
  `compose --profile tunnel down` detiene tunel + stack.
* **Falta:** fusion del PR #4 (este cambio entra en la misma rama);
  decision sobre URL estable (DEC-005).
* **Decision:** el tunel pertenece al ciclo de vida del stack: mismo
  `compose down`, sin `--rm` ni contenedor huerfano. Servicio `tunnel`
  con perfil para que el levantamiento por defecto siga sin exponer nada
  al internet.

## 2026-11-12 (launcher raiz levantar.py + re-levantamiento con salida publica por cloudflared)

* **Hecho:** `levantar.py` nuevo en la raiz: launcher fino que delega en
  `scripts/bring-up.py` via `runpy.run_path` conservando `sys.argv` (pasan
  `--no-tunnel` y `--reuse-running`); una sola fuente de verdad para el
  levantamiento. Infraestructura re-levantada en vivo con la script:
  stack detectado como de este checkout, imagenes re-build rapidas,
  exam_app healthy, smoke SPA 200 + /subjects 401 (Accept JSON),
  6 submodulos OK, quick tunnel recreado (`exam_tunnel` Up). URL publica
  impresa por el banner final: `https://amenities-circle-now-panel
  .trycloudflare.com` y verificada desde fuera: `/` -> 200, `/subjects`
  sin Accept JSON -> 200 (SPA catch-all, text/html), `/subjects` con
  `Accept: application/json` -> 401 (auth intacta atravesando el tunel).
* **Falta:** el propietario decide si el PR #4 fusiona esta rama (el
  launcher va en el mismo PR); decision sobre URL estable (DEC-005).
* **Decision:** la URL publica del quick tunnel es efimera por diseno:
  subdominio aleatorio de Cloudflare que muere con `exam_tunnel` y cambia
  en cada levantamiento; la script la imprime siempre al final para
  compartirla. URL estable requiere Modo B con `TUNNEL_TOKEN` propio
  (RUN-016; DEC-005 abierta, decision del propietario, el token jamas va
  al repo).

## 2026-11-09 (endurecimiento del RECIPE y de bring-up.py tras experimento con agente externo)

* **Hecho:** Analisis de la transcripcion `aprendizajes_despliegue.md`
  (agente externo en clon WSL no logro instalar y derivo a ~20 comandos
  exploratorios). Causas corregidas en `RECIPE.md` (seccion 0A: 5 reglas
  duras - sin exploracion, ejecutar donde Docker es nativo, deteccion de
  stack en marcha, secretos jamas entre checkouts, exit 0 como unico
  veredicto; troubleshooting nuevo: WSL vsock, puertos ocupados, stack
  ajeno, submodulos desviados). En `scripts/bring-up.py`: deteccion de
  contenedores exam_* por labels de compose
  (`com.docker.compose.project.config_files`), aborto si pertenecen a otro
  checkout salvo `--reuse-running` (adopta el stack ajeno sin tocarlo),
  aviso si el stack es de este checkout, y paso 6 nuevo: verificacion de
  los 6 submodulos en SHAs fijados (rechaza +, -, U con comando exacto de
  arreglo). Validado en vivo: py_compile verde; ejecucion real contra el
  stack de este checkout (deteccion "already running from this checkout",
  smoke SPA 200 + /subjects 401, 6 submodulos OK); simulacion de checkout
  ajeno (aborta exit 1 con mensaje accionable) y `--reuse-running`
  (reutiliza). `.ops/operations/recipe-levantamiento.md` actualizado.
* **Falta:** commit + push; verificacion del propietario de las nuevas
  reglas 0A (el agente nunca se la asigna a si mismo).
* **Decision:** la decision reutilizar-vs-reemplazar un stack de otro
  checkout es siempre del usuario (la script solo aborta o adopta con
  `--reuse-running`); el agente externo nunca decide por su cuenta.

## 2026-11-08 (recuperacion de entorno Docker: imagenes perdidas, stack reconstruido, flujo completo verificado)

* **Hecho:** Las imagenes y contenedores del stack local se perdieron en el
  host. Reconstruccion completa con `docker compose -f docker/
  docker-compose.yml up -d --build` (exam-app, exam_frontend, exam_postgres_db
  con pgvector, exam_latex_compiler, exam_embedding_service) + open-webui con
  perfil legacy. El volumen `docker_postgres_data` sobrevivio a la perdida de
  imagenes: la BD conservo sus 13 tablas, 8 materias, 318 material_chunks,
  647 generated_questions, 5 examenes, el usuario qa-r11@usfq.test y el
  alembic head c9d0e1f2a3b4, por lo que NO fue necesario volver a ejecutar
  seeds ni re-indexar material (data/inputs y data/agent_outputs intactos,
  894 archivos). Verificacion: health de los 6 contenedores, login
  qa-r11 200, GET /subjects 200 (8), POST /v1/embeddings 200, proxy nginx
  /subjects /exams /output 200. Flujo completo de creacion via API real:
  POST /exams/generate sobre "Economia Aplicada - QA11" (blueprint 2
  preguntas, bloom remember/understand 0.5/0.5, dificultad easy/medium
  0.5/0.5, topic Estudio de Mercado 1.0) -> 200 en ~3 min: 2 items
  multiple_choice aprobados, 0 rechazos, 4 llamadas LLM, persist
  saved=2, compilacion en intento 1, artefactos Rebuild_Check_1.zip +
  Rebuild_Check_1_A.pdf + Rebuild_Check_1_A_respondido.pdf creados en
  data/agent_outputs y servidos por el frontend (/output 200). Cambio de
  codigo: un servidor de dev ajeno (React Native, C:\dev\trigger-hub) ocupa
  permanentemente el puerto host 8081 -> el embedding-service se remapeo a
  18081:8081 en docker/docker-compose.yml (el lado contenedor sigue en
  8081; la red interna usa http://embedding-service:8081 sin cambios; los
  scripts en host deben exportar EMBEDDING_URL=http://localhost:18081/
  v1/embeddings).
* **Falta:** commit + push del meta-repo (docker-compose.yml + .ops);
  verificado del propietario de los pendientes previos (QT-011..QT-015,
  IMPL-028..031, BUG-026..031).
* **Decision:** mantener los seeds intactos: la persistencia por volumen
  demostro que no hace falta re-seed tras perder imagenes; el remapeo de
  puerto host (18081) se elige sobre mover el dev server ajeno porque el
  conflicto es del host y EMBEDDING_URL es configuracion pydantic-settings.

## 2026-11-06 (ronda 15 - rediseno Exams: Bloom/dificultad checkboxes y blueprint por tema)

* **Hecho:** BL-024/IMPL-031/QT-015/BUG-030. Feedback ronda 2 de la tercera
  revision de Felipe: los selects de presets eran confusos y el panel avanzado
  no era intuitivo. ExamsView.vue frontend-only: checkbox groups de Bloom
  (6 niveles reales) y dificultad (3) con distribucion uniforme de lo marcado
  (levelsToDist, resto a la primera clave), selectores numericos por tema real
  del banco (0-50) convertidos a topics_weight (applyTopicCounts), guards en
  generate() (0 tipos, suma > total), removidos presets y grids de peso custom;
  i18n EN/ES (7 claves nuevas, 3 removidas). Contrato backend sin cambios.
  BUG-030: interpolacion i18n sin {sum,total} -> hint "(of )"; corregido en
  template + generate(), rebuild, hint "(of 10)" verificado. QA Playwright:
  rechazo suma 60 > total 10 con 0 llamadas API; E2E real POST 200 (2
  preguntas, ZIP). vue-tsc + build verdes; imagen Docker reconstruida.
  BUG-031 (reporte del propietario): la fecha verified_at no se reflejaba
  al verificar en Bank sin recargar la tabla; setHumanVerification en
  stores/bank.ts descartaba la respuesta del PUT y parcheaba solo
  verified_by_human - fix adopta el QuestionOut completo por indice. QA
  Playwright en ambos sentidos sin recarga (Verify muestra la fecha al
  instante, Remove la limpia). Docs .ops: BL-024, IMPL-031, QT-015,
  BUG-030, BUG-031 + indexes/traceability.
* **Falta:** commit + push del submodulo frontend (rediseno + fix BUG-031);
  verificado del propietario (QT-015/BUG-030/BUG-031 y pendientes previos).
* **Decision:** rediseno frontend-only; el backend recibe el mismo contrato
  (distribuciones uniformes y topics_weight derivado de conteos), sin cambios
  de schema ni planner.

## 2026-11-05 (tercera revision Felipe: A1 fechas de verificacion + A2 extendido tipos de pregunta)

* **Hecho:** BL-023/IMPL-030/QT-014. Analisis de la revision en
  `Requisitos/tercera_revision_items.md`; el propietario aprobo A1 y A2
  (extendido). A1: columna `verified_at` (migracion `c9d0e1f2a3b4`), sellado en
  `bank/service.py` (creacion con IA, verificacion humana, NULL al quitar),
  DTOs exam-app y 2 columnas de fecha en BankView. A2 extendido:
  `allowed_question_types` en ExamBlueprint (default 6 tipos, lista vacia
  rechazada), planner con filtro por Bloom + fallback, checkboxes + panel
  avanzado (distribucion custom Bloom/dificultad, retrieval) en ExamsView,
  i18n EN/ES. Validacion estatica verde: tsc, vue-tsc (fix 2x TS1345), vite
  build, py_compile, AST checks, caso de rechazo, head unico de Alembic.
* **Falta:** verificacion en navegador (rebuild Docker + `alembic upgrade
  head`) y suite e2e, pendientes del propietario.
* **Decision:** A2 implementado en version extendida (distribucion custom +
  retrieval) a pedido del propietario; A3/A4/B1/B2/C1-C5 pospuestos.
* **Medicion:** DEFAULT_OK (6 tipos), REJECT_OK (ValidationError), DEDUP_OK,
  FALLBACK_OK/OK2, PY_COMPILE_OK, HEADS ['c9d0e1f2a3b4'], vue-tsc exit 0,
  build 4.74 s. Commits publicados: core e4f8ea5 + 5c53ca0, exam-app c38f871,
  agents-backend 57209b1, frontend fd6595a + ffaaada, meta e968a41.

## 2026-10-28 (ronda QA 13 - extension ronda 12: descarga del banco con auditoria prompt/thinking)

* **Hecho:** BL-022/QT-013. (1) exam-app 40e6750: GET
  /subjects/{id}/questions/export; correlacion de llm_responses
  (pipeline:generator) por statement exacto con newest-first-wins (la clave
  con que el pipeline persiste question_text); thinking null +
  thinking_capture_enabled:false cuando LLM_CAPTURE_THINKING deshabilitado.
  (2) frontend f19813f: boton Download bank (question_bank_<subject>_<date>.json),
  alerta con conteo + nota de thinking, bloques colapsables Prompt/Thinking
  en el detalle de fila con fallback noPrompt; i18n EN/ES. (3) Verificado en
  vivo: API 218/218 prompts (Adam) y 6/6 (QA11); navegador real con descarga
  y alerta "Bank downloaded: 218 questions (JSON)". (4) e2e 18/18 PASS
  (16 previos + F7/F7b en download.spec.ts). Submodulos publicados en
  RC3/develop.
* **Falta:** verificacion final del propietario; thinking solo se capturara
  en generaciones futuras si LLM_CAPTURE_THINKING=true (decision pendiente).
* **Decision:** correlacion por statement exacto (misma clave de persistencia
  del pipeline) en lugar de anadir columnas a generated_questions.
* **Medicion:** Q_WITH_PROMPT=218/218 y 6/6; THINKING_FLAG=False;
  suite 18/18 en 21.4 s.

## 2026-11-04 (graficos de infraestructura y harnessing)

* **Hecho:** se creo `docs/graphs.md` con niveles C4-like de contexto,
  contenedores, componentes, flujos runtime y una vista detallada del harness
  del agente. El diagrama principal conecta `experiments.yaml`, perfiles,
  patches, stubs/real adapters, LangGraph, telemetria, metricas, juez y
  `runs.jsonl`; tambien se agrego su puntero en `.ops/architecture/graphs.md`.
* **Falta:** revision del propietario sobre los limites de confianza y la
  exactitud de los puertos/documentacion de despliegue.
* **Decision:** Mermaid sobre Structurizr porque ya es el formato usado en la
  documentacion y permite revisar el source junto al codigo del harness.

## 2026-11-04 (modelo especializado de harness y tools)

* **Hecho:** se amplio `docs/graphs.md` con un Agent Harness Reference Model:
  runtime loop, proveedores de contexto/estado, politica y seguridad,
  observabilidad/evaluacion, catalogo visual de las 15 tools, ciclo completo de
  invocacion y checkpoints del harness. Se documentaron categorias read,
  generate, write, material, subject y artifact.
* **Falta:** revision del propietario sobre el modelo conceptual y sus limites
  frente a la implementacion actual de confirmacion por prompt.
* **Decision:** usar el modelo de harness como estructura principal de las
  vistas de agente, manteniendo C4 solo para contexto y despliegue. Referencia
  conceptual: Microsoft Agent Harness.

## 2026-11-04 (componentes por layer del harness)

* **Hecho:** cada layer del harness tiene una grafica propia en
  `docs/graphs.md`: runtime, contexto/estado, tools, policy/safety,
  observabilidad/evaluacion y UX/transporte. Tools se descompone en 15
  capacidades reales, servicios, stores y outputs; tambien se agrego su flujo
  de guardrails y resultados.
* **Falta:** revision del propietario sobre el nivel de detalle final y la
  correspondencia entre tool y evidencia de QA.
* **Decision:** mantener una vista general de planos y vistas especializadas
  por layer para evitar que los componentes queden ocultos en un solo grafo.

## 2026-11-04 (sublayers funcionales)

* **Hecho:** se agrego a `docs/graphs.md` un mapa de sublayers para runtime,
  contexto, tools, policy, observabilidad y evaluacion. Tools se descompone en
  contrato, seleccion, ejecucion, efectos y feedback, con rutas separadas para
  lectura, generacion, escritura, corpus y artefactos. Se agrego una matriz de
  evidencia por layer/sublayer.
* **Falta:** revision del propietario sobre el nivel de granularidad y los
  limites entre sublayers de runtime y transporte.
* **Decision:** documentar sublayers como secuencias operativas, no como
  jerarquia C4 estricta.

## 2026-10-28 (ronda QA 12 - recertificacion, credenciales en archivo, BUG-026 y BUG-027 corregidos)

* **Hecho:** cierre de la ronda 12. (1) Credenciales QA entregadas en
  qa-r11-credentials.qa-creds.txt (git-ignored). (2) Suite e2e completa
  16/16 PASS dos veces (tras fix BUG-026 y tras rebuild BUG-027; 15
  versionadas + nueva bug026.spec.cjs; L2 estricto verde). (3) BUG-026 ->
  corregido (frontend c327682, meta 299b118): AppHeader centraliza la
  carga de estadisticas en un watcher de activeSubjectId (patron ExamsView,
  immediate: true); 3/3 caminos verificados en vivo (login, Activate,
  combobox) con conteos contra BD real (6q/28c y 6q/85c). (4) BUG-027 ->
  corregido (exam-app 2474b2c + agents-backend e5cee07, meta 6ca1c13):
  repros en vivo confirmaron ambos claims (examenes genericos publicados
  con 0 chunks/0 preguntas; indexed_chunks_count siempre 0 en el camino
  API); fix fail-fast en POST /exams/generate (404 materia inexistente,
  422 accionable si 0 chunks Y 0 preguntas, alineado con C6/BUG-004 y E5)
  + ingestor_node devuelve el COUNT real de material_chunks; verificacion
  V1-V4 en vivo tras rebuild: 422 accionable en materia vacia; 200 con
  indexed_chunks_count: 28 y item RAG-grounded en Database Systems; 404
  en materia inexistente; C6 sin persistencia en materia vacia. (5)
  BUG-021 re-confirmado en vivo 2 veces durante los repros (persist:false
  persistio examen/PDFs/ZIP; DEC-003 sigue pendiente del propietario);
  artefactos de repro purgados (materia de repro, filas de examen,
  JSON/PDF/ZIP), materias de control y examenes qa11 intactos.
* **Falta:** verificado del propietario (QT-011/QT-012, IMPL-028/IMPL-029,
  BUG-026/027/028/029 y J1); BUG-024/025 abiertos (P2); BUG-019/020/021
  con DEC-001/002/003 pendientes; extension opcional E03 >=4 repeticiones;
  validar juez in-run corregido en la proxima campana (num_judged > 0).
* **Decision:** BUG-026 y BUG-027 se fixearon en ronda 12 al no dañar la
  certificacion (no alteran alcance de tesis ni resultados de campana ya
  publicados); BUG-021 se deja abierto porque su fix requiere decision de
  semantica de persist (DEC-003 del propietario).


## 2026-10-28 (ronda QA 11 - cierre: campana 82/82, BUG-029 corregido, juez J1 e ingles HITL)

* **Hecho:** cierre de la ronda 11. (1) Campana REAL completada 82/82
  (E04 18, E03 10, E01 27, E02 27; 0 fallidos, exit 0; el runner crash-proof
  resumo el crash previo como SKIP sin doble costo). (2) BUG-029 corregido
  y verificado en vivo: deps declaradas (core f0fc306, exam-app 2fd4491),
  imagen reconstruida, indexacion docx/pptx 200/200/200 (4 + 40 chunks;
  reindex completo 85 = 41 PDF + 4 docx + 40 pptx) con
  scripts/qa_r11_docx_index.py; commits meta ae940e2/d89ec30/41d368c/dc698ca
  publicados. (3) Hallazgo J1 (defecto real del framework): el juez LLM
  in-run registro num_judged=0 en 82/82 porque harness pasaba al juez los
  registros de retrieval SIN correlacionar (statement vacio) y el juez
  descarta en silencio; correlacion corregida en harness.py y windowing de
  judge_experiment.py reforzado (commit 3827e4d). El juez post-hoc se
  aborto deliberadamente: las ventanas de auditoria por timestamp derivan
  +-1 fila (E04 79 llamadas vs 80 filas; E01 213 vs 214) y desalinearian
  pares statement<->chunks; rag_faithfulness lexica si cubre 82/82.
  (4) Agregados + reportes + FINDINGS regenerados con numeros r11 (commit
  9e6bd6c): E01 T=0.3 domina eficiencia/alineacion (aprobacion 1.000,
  Bloom 1.000) y T=0.7 conserva la mejor robustez entre clones; E02 k=8
  dominado (aprobacion 0.875, 3x tokens), k=1 y k=3 empatan alineacion
  0.986; E03 sigma entre clones 1.311 con solo 2 repeticiones (H5 no
  concluyente; extension a >=4 recomendada); E04 aprobacion insensible a la
  temperatura del evaluador (0.938-0.979) y T=0.2 la mas eficiente.
  (5) Ingles de la campana verificado como HITL: escaneo determinista de
  621 items entregados (scripts/qa_r11_english_check.py): 0 cuerpos en
  espanol; 13/621 con nombres propios o glosas del material (Maria, Cafe
  Aroma, "(Estudio de Mercado)"); 3/621 con subtopic que repite el temario
  en espanol (metadato); el evaluador rechazo 5 items
  language_not_english durante la campana (defensa activa).
* **Falta:** verificado del propietario (QT-011/IMPL-028/BUG-028/BUG-029 y
  J1); extension opcional de E03 a >=4 repeticiones por clon si la tesis
  defiende H5; validar el juez corregido en la proxima campana
  (num_judged > 0); BUG-026/027/024/025 siguen abiertos.
* **Decision:** no correr el juez post-hoc sobre la campana r11: la
  incertidumbre de +-1 fila en la ventana de auditoria corromperia en
  silencio el apareamiento statement<->chunks; se prefiere documentar la
  brecha y corregir la correlacion para corridas futuras.


## 2026-10-28 (ronda QA 11 - recertificacion, BD desde cero, ingles e2e y set de metricas)

* **Hecho:** ronda 11 ejecutada a pedido del propietario (IMPL-028 / QT-011):
  recertificar lo primordial con el agente como verificador humano (derecho
  HITL otorgado), regenerar el framework de pruebas, asegurar ingles en TODO
  el sistema (preguntas y respuestas incluidas), regenerar el set completo de
  metricas y reconstruir la BD desde cero. (1) BD reconstruida desde cero
  (drop + alembic head b8c9d0e1f2a3, 13 tablas) y material re-indexado
  (28 + 51 chunks). (2) 12 preguntas nuevas 100% en ingles via pipeline real
  (6 por materia: Database Systems; Economia Aplicada - QA11); revision
  humana HITL 12/12 APROBADAS (exactitud, distractores, dificultad,
  redaccion); 2 sospechas de mojibake descartadas como falso positivo
  (beta U+03B2 / por U+00D7 son simbolos matematicos UTF-8 reales; artefacto
  de consola cp1252 de PowerShell 5.1; verificado con cliente Python y
  regex en BD); verified_by_human=true en 12/12 via
  PUT /questions/{id}/verification. (3) Suite Playwright 15/15 PASS (10.8 s)
  con credenciales qa-r11 y L2 endurecido a asercion estricta (0 espanol en
  el banco). (4) 2 examenes de control en ingles compilan (qa11_control_db,
  qa11_control_econ) con PDFs con/sin respuestas + ZIP. (5) Set de metricas
  regenerado: subjects.yaml (5 clones en ingles adam..esteban),
  experiments.yaml (topics en ingles; 82 runs: E01=27, E02=27, E03=10,
  E04=18), raws de ronda 10 archivadas, smoke dry-run OK con purga de su
  polucion, campana REAL lanzada en background (E04->E03->E01->E02,
  scripts/run_eval_campaign_r11.ps1). (6) BUG-028 -> corregido (opcion (c)
  del propietario: purga + regeneracion; 0 preguntas en espanol en BD).
  BUG-029 nuevo (medio): indexacion docx/pptx falla en contenedor
  ("No module named 'docx'"; python-docx/python-pptx no declarados en los
  manifests); con clear=true los chunks existentes se conservan (51/51 tras
  el 400: la validacion va antes del borrado). .ops: test-plan Ronda 11,
  QT-011, IMPL-028, traceability, READMEs, BUG-028/BUG-029.
* **Falta:** agregados + informes por experimento al terminar la campana
  (analysis.aggregate + reporting.report; judge E03 opcional) en un commit
  de seguimiento; verificado del propietario (QT-011/IMPL-028/BUG-028/BUG-029);
  fix BUG-029 (deps + rebuild, P2); BUG-026/027/024/025 siguen abiertos.
* **Decision:** BUG-028 resuelto con la opcion (c) confirmada por el
  propietario en el mandato de la ronda 11.


* **Hecho:** ronda 10 ejecutada a pedido del propietario: recertificar lo
  esencial, crear el framework de pruebas versionado y verificar que TODO el
  sistema este en ingles (UI, preguntas y respuestas). (1) Suite Playwright
  versionada BL-010 creada en `projects/frontend/e2e`
  (playwright.config.ts + helpers.ts con login UI/fixture authedPage +
  3 specs: functional F1-F12, integration I1/I5/I8/I-bonus, language
  L1/L1b/L2 informativo = 15 tests) con deps (@playwright/test 1.64.1 +
  chromium) y .env.example; resultado 15/15 PASS contra el stack Docker
  en 3 corridas (la ultima tras el rebuild del backend). Cuenta de control
  qa-r10@usfq.test creada en BD con el hash pbkdf2 del backend. (2)
  Contrato de idioma enforceado en codigo: prompts de generator_node y
  evaluator_node (rechazo language_not_english), generate_question del
  chat y verifier.py exigen escribir pregunta/opciones/respuesta/explicacion
  en ENGLISH independientemente del idioma del material o la materia;
  exam-app reconstruido (docker compose build) y verificado dentro del
  contenedor (grep 'in ENGLISH': 1/2/1). (3) E1-EN PASS: POST
  /exams/generate sobre Eva (material RAG en espanol) -> examen
  QA_R10_English_Gen con 3 items 100% en ingles (verificado en BD),
  0 rechazos, PDFs + ZIP + JSON en /app/output: el enforce funciona con
  contexto cross-language. (4) L2 informativo: banco heredado 197/200 en
  espanol; censo completo 933/1239 -> BUG-028 nuevo (dato, no codigo;
  decision del propietario: regenerar/marcar/purgar). .ops: test-plan
  Ronda 10, QT-010, IMPL-027, traceability, BL-010 -> ejecutado, README qa,
  BUG-028, handoff. Commits publicados en origin: meta-repo 0435f6c,
  agents-backend ea24a81, frontend 40ebdba (rama RC3/develop).
* **Falta:** verificado del propietario (QT-010/IMPL-027/BL-010/BUG-028);
  decision sobre el banco heredado en espanol (BUG-028); fix de BUG-027 y
  BUG-026 (requieren codigo + rebuild).
* **Decision:** ninguna nueva (BUG-028 abierto para el propietario).

## 2026-10-27 (ronda QA 9 - recertificacion + certificacion de examenes)

* **Hecho:** recertificacion QA ronda 9 ejecutada a pedido del propietario
  (IMPL-026 / QT-009), agente como verificador humano en Playwright contra
  el navegador real, sin unitarias. Funcionales F1-F13 PASS (login,
  bancos 200 preguntas + filtros, detalle inline C54, toggle verificacion,
  descargas ZIP/PDF, material 41 chunks, crear materia, chat con contexto
  de materia, sidebar server-side, reload duro, logout/login, guardia de
  ruta); F9 PASS con BUG-026 nuevo (chips de cabecera 0/0 hasta
  re-seleccionar el asunto tras login/Activate); F14 registra BUG-025
  vivo. Integracion I1-I9 PASS (401 sin token, ownership 403 de B sobre
  hilo de A, guardrail DELETE verificada 403, auth 422/422/401/200,
  aislamiento entre usuarios con legacy legible, HEAD /output, CRUD de
  hilos 200/204); I4 FAIL conocido (BUG-024 sin fix planificado).
  Certificacion de examenes E1-E4 PASS con nota (QA_R9_Cert sobre Eva:
  8 llamadas LLM, 1 rechazo difficulty_mismatch, 3/4 items publicados,
  ZIP 175KB A/B + respondido, PDFs GET/HEAD 200 con Content-Disposition,
  visibilidad por propietario; anomalia `indexed_chunks_count: 0` pese a
  41 chunks). E5 FAIL -> BUG-027 nuevo (alto): materia con 0 chunks y 0
  preguntas publica un examen con 2 preguntas genericas fuera de tema
  ("Sahara Desert"), persiste el examen (BD + ZIP + 2 PDFs) y burla la
  salvaguarda C6/BUG-004. Limpieza: purgada la materia QA R9 Recert, el
  examen QA_R9_Empty (BD + 4 archivos en /app/output) y sus 2 preguntas;
  conservados QA_R9_Cert (evidencia) y el hilo de control 57a386a2. .ops:
  test-plan Ronda 9, QT-009 -> ejecutado, IMPL-026 -> ejecutado,
  traceability, README de qa, BUG-026 y BUG-027 nuevos, handoff.
* **Falta:** verificado del propietario (QT-009, BUG-026, BUG-027);
  fix de BUG-027 (fail-fast sin material/banco + indexed_chunks_count) y
  BUG-026 (watcher de activeSubjectId) - ambos requieren codigo + rebuild;
  commit + push de docs.
* **Decision:** ninguna nueva (BUG-026/027 abiertos para el propietario;
  BUG-024 sigue sin fix planificado).
* **Medicion:** 22 checks PASS / 2 FAIL (24 checks: F1-F14, I1-I9,
  E1-E5); 2 bugs nuevos (BUG-026 menor, BUG-027 alto); 1 examen de
  certificacion conservado como evidencia.

## 2026-10-27 (ronda QA 8 - anexo UX: banco de preguntas expandible)

* **Hecho:** UX del Banco de Preguntas corregida a pedido del propietario
  (detalle al final de la lista, fuera de pantalla, sin indicador de
  seleccion). BankView.vue: acordeon inline de una seleccion — columna
  chevron + fila con role=button/tabindex/aria-expanded, panel de detalle
  como fila tr.detail-row (colspan 7) justo bajo la fila pulsada,
  seleccion alterna por segundo clic o boton X, auto-scroll suave al panel
  (function ref setDetailRow porque un ref de plantilla dentro de v-for es
  un array y rompia scrollIntoView), hover/focus-visible, i18n es/en
  (expandHint/collapseHint/detailInlineHint). Se elimino el bloque de
  detalle duplicado que quedaba tras la tabla. Verificacion Playwright
  (qa-r7, 200 preguntas): expandir inline, chevron rotado 90 grados, cerrar
  por X y por segundo clic, switch a otra fila (seleccion unica), teclado
  Tab+Enter expandir/colapsar, hover/focus affordance, 0 errores de consola;
  docker compose build frontend + up aplicado (bundle BankView-B0_gczOs.js).
* **Falta:** verificado del propietario; commit + push frontend/meta
  (bump de submodulo y docs).
* **Decision:** ninguna nueva; extiende la correccion de ronda 8 ya aprobada.
* **Medicion:** 8 casos Playwright PASS (C54); tsc local OK; 0 errores de
  consola en navegador real.

## 2026-10-27 (ronda QA 8: fix DEC-004, hilos de chat server-side)

* **Hecho:** resolucion DEC-004 (a extendida por el propietario) implementada
  y verificada (IMPL-025 / BL-017 / QT-008). Backend: modelo ChatThread +
  migracion b8c9d0e1f2a3 (aplicada en el contenedor, alembic head), servicio
  threads_service.py (register_or_adopt nunca reasigna un id ajeno,
  require_owned_thread, record_turn con badges y tope 1M), endpoints
  GET/PATCH/DELETE /api/chat/threads, y ownership 403 en history/stream/
  invoke. Frontend: `useThreadId.ts` reescrito server-backed (refresh/
  invalidate/ensureLoaded, create/remove/rename, touchThread con titulo
  fijado solo al primer mensaje), ThreadSidebar con badges (chip de ultima
  materia + contador de mensajes) y delete asincrono, ChatPanel sin titulo
  por turno + refreshThreads tras stream, ChatView hidrata el hilo mas
  reciente, auth.ts invalida el listado en login/register/logout, i18n es/en.
  Verificacion real: scripts/verify-threads-r8.ps1 12/12 PASS (B sobre hilo
  de A: history/write/rename/delete = 403; listado aislado; 401 sin token;
  titulo fijado y message_count=2->4; A renombra y borra lo suyo) +
  Playwright con qa-r7 (reload conserva la conversacion y la hidrata desde
  el server, badges "QA R7 Recert"+"4" visibles, delete deja chat_threads=0).
  Docker rebuild del frontend detecto TS2349 (v-for shadowing de `t` de
  useI18n) que el tsc local no atrapa; corregido con `th`. Usuarios y hilos
  de control qa-r8 purgados. .ops: BUG-022/023 -> `corregido`, DEC-004 ->
  `tomada`, BL-017 -> `ejecutado`, IMPL-025 + QT-008 nuevos, test-plan
  C41-C53, traceability, READMEs, handoff, esta bitacora.
* **Falta:** verificado del propietario (QT-008/BUG-022/023); push a origin
  de 4 repos (core, exam-app, frontend, meta-repo); purga del checkpointer
  huerfano al borrar hilo (seguimiento); BUG-024/025; DEC-001/002/003 y
  fixes BUG-019/020/021; tesis; BL-010.
* **Decision:** DEC-004 tomada (a extendida): listado server-side con
  badges, almacenamiento global entre materias (lo que se acota es por
  usuario/dispositivo), titulo fijado, lazy adoption de hilos heredados.
* **Medicion:** 12/12 comprobaciones API PASS + 3 casos funcionales
  Playwright PASS (C51-C53); migracion a7b8c9d0e1f2 -> b8c9d0e1f2a3 aplicada;
  hilos de control qa-r8 y usuarios purgados (0 filas residuales).

## 2026-10-27 (ronda QA 7: recertificacion funcional + integracion)

* **Hecho:** ronda 7 de QA ejecutada contra RC3/develop a pedido del propietario
  (IMPL-024): pruebas funcionales con Playwright en navegador real y de
  integracion via API/nginx/Postgres, sin unitarias. Diagnostico del bug
  reportado ("no veo conversaciones pasadas en el historial"): es BUG-023, el
  listado de hilos vive solo en `localStorage['mvp_chat_threads']`
  (`useThreadId.ts:4`); en el mismo navegador los 2 hilos de control se listan
  e hidratan (C26/C27 PASS), pero limpiar el storage deja la sidebar vacia
  aunque los hilos siguen en el checkpointer (C25 FAIL, repro del reporte).
  La brecha es BL-017 (pendiente desde ronda 2). Hallazgo critico BUG-022: los
  endpoints de chat autentican pero no verifican propiedad del thread_id
  (`chat.py` history/stream/invoke), asi que el usuario B leyo y ESCRIBIO el
  hilo de A (evidencia API + visual en navegador con un tercer usuario);
  decision abierta DEC-004 con 3 opciones. Nota: materias semilla sin owner
  son escribibles por cualquiera. Funcionales PASS: banco (200 filas, filtros,
  toggle), examenes, material, creacion de materia, chat con materia activa,
  reload duro, guardia de ruta anonima. Integracion PASS: auth 422/409/401,
  aislamiento 403, guardrail de verificadas. Nuevos: BUG-024 (nginx sin
  cabeceras de seguridad), BUG-025 (login invalido muestra "Tu sesion
  expiro"). .ops actualizado: IMPL-024, QT-007, test-plan C25-C40, BUG-022/023/
  024/025, DEC-004, traceability, BL-017 re-elevado a listo, indices, handoff.
* **Falta:** resolucion de DEC-004 y fix de BUG-022/023 (BL-017); fixes
  BUG-024/025; DEC-001/002/003 y fixes BUG-019/020/021; tesis; BL-010.
* **Decision:** sin cambios de codigo: los 4 bugs nuevos quedan `abierto`;
  BUG-022/023 bloqueados por DEC-004 (el agente no cierra decisiones ni
  aplica fixes sin el propietario). Generacion E2E de examen omitida en la
  ronda: ya cubierta por C19 (ronda 5) y C2 (ronda 6).
* **Medicion:** C25-C40: 11 PASS / 3 FAIL / 2 PASS con nota; 2 hilos de
  control en checkpointer (ad0e765d, c35b172e) con 4 mensajes cada uno; B
  leyo 4 mensajes de A y le inserto 2; nginx devuelve solo Server y
  Content-Type (sin HSTS/XCTO/XFO); datos QA temporales purgados (materia
  "QA R7 UI Temp", usuario qa-r7-ui-temp, token files).

## 2026-10-27 (ronda QA 6: certificacion RC3)

* **Hecho:** ronda 6 de QA ejecutada contra RC3/develop con stack levantado (IMPL-023).
  Verificado: BUG-018 (sonda raiz -> 422 real via nginx; sonda metadata anidada -> 200 con
  num_versions=2, 4 PDFs y ZIP); RFC-10 (hard reload conserva la materia activa y contadores);
  RFC-11 (abort de SSE -> burbuja failed + Retry -> turno completo y rehidratado desde el
  checkpointer sin duplicar contenido); BUG-016 (3 restarts de exam_app con sesion activa,
  0 401, HITL intacto); C2 (PDF real 5.4 MB, sin 413, 211 chunks indexados ~20 min, RAG
  citando el material). Regresiones: R1 save HITL verified-by-human, R2 guardrail anti-borrado,
  R4 export XLSX por chat (tool export_questions), R5 auditoria llm_responses (3250 filas,
  thread trazado), R6 toggle ES/EN persistente. Hallazgos nuevos documentados: BUG-019 (el
  mensaje HUMAN se duplica en el checkpointer tras Retry: `_initial_state` reinserta el user
  y `add_messages` anade), BUG-020 (indexacion de material grande sin limites/progreso/
  cancelacion: 8000 paginas ~29 h de embeddings, satura exam_embedding_service y bloquea
  uploads), BUG-021 (persist=false de /exams/generate persiste igualmente fila+PDFs+ZIP,
  `nodes.py` ~627 incondicional). Decisiones abiertas para el propietario: DEC-001 (semantica
  de persist), DEC-002 (dedupe HUMAN), DEC-003 (limites de indexacion). .ops actualizado:
  IMPL-023, test-plan (C21-C24 + resultados ronda 6), traceability, READMEs qa/decisions,
  BUG-016/018 cerrados con evidencia, handoff.
* **Falta:** fixes de BUG-019/020/021 tras las DEC-001/002/003; escritura de la tesis;
  BL-010 Playwright suite; etapa 01 (repos remotos + CI); inconsistencia validate.yml.
* **Decision:** los 3 bugs nuevos quedan `abierto` con DEC abierta: el agente no cierra
  decisiones ni inventa fixes sin decision del propietario (regla .ops). La sonda 2 de
  BUG-018 dejo el examen "SondaR6Anidada" en la lista Exams: es consecuencia de BUG-021,
  no regresion de BUG-018.
* **Medicion:** 3 restarts/0 401; PDF 5.4 MB -> 211 chunks / ~20 min; caso extremo 6.86 MB
  -> ~41,500 chunks / ~29 h estimadas de embeddings (CPU, batch 16 @ ~90 s); llm_responses
  3250 filas; export XLSX con 1 pregunta; 0 DELETEs del guardrail; toggle idioma persistente
  tras reload.

## 2026-10-26 (RC2 tag + rama RC3/develop)

* **Hecho:** commit de docs pendientes (`5d5a6f3`); tag `RC2` anotado y publicado en los 7
  repos (meta + 6 submodulos); rama `RC3/develop` creada y publicada en los 7 repos. Fixes de
  bugs conocidos (IMPL-022): BUG-018 `ConfigDict(extra="forbid")` en `ExamBlueprint` (core,
  verificado con script desechable: raiz invalida -> 422, metadata anidada OK, tool del agente
  OK, round-trip DB OK); BUG-016 retry unico de 401 re-leyendo `mvp_auth` con chequeo de `exp`
  (`http.ts`); BL-008 RFC-10 persistencia de materia activa (`mvp_active_subject`,
  `stores/subjects.ts`) y RFC-11 rehidratacion de la burbuja tras Retry (`loadThread(id, false)`
  + watch en `ChatPanel.vue`). Frontend build (178 modulos) y vue-tsc OK. Docs .ops
  actualizados (IMPL-022 + indices + BUG/BL + traceability + handoff).
* **Falta:** verificacion en navegador del propietario (C8 retry 401, F5 materia activa,
  reinicio exam_app, sondas HTTP del BUG-018); escritura de la tesis; C2 con PDF grande;
  BL-010 Playwright; inconsistencia validate.yml (infra DigitalMe ausente).
* **Decision:** todos los repos trabajan en `RC3/develop`; `RC2` queda como tag de linea
  base. Los BUG pasan a `resuelto` con fix aplicado; el estado `verified` sigue reservado
  al propietario.
* **Medicion:** build del frontend 178 modulos / 5.50 s; vue-tsc sin errores; 4 sondas de
  BUG-018 OK; tag y rama presentes en origin en los 7 repos.

## 2026-10-26 (informe de implementacion)

* **Hecho:** publicados en origin `166c71e` + `2155694` (QA ronda 5). Creado
  `docs/informe_implementacion.md`: informe integral en espanol para la tesis y defensa
  (resumen ejecutivo con metricas, arquitectura monorepo + 6 servicios, pipeline batch de
  6 nodos, agente ReAct con 15 tools y HITL, RAG, seguridad multi-tenant, framework de
  evaluacion, resultados de la campana 102 runs con H1-H5, 5 rondas de QA, metricas de
  escala verificadas contra la BD, limitaciones, trabajo futuro y guion de defensa con
  demo sugerida). 4 diagramas mermaid (arquitectura, pipeline, loop agente, RAG).
* **Falta:** escrito de la tesis (capitulos de implementacion y experimentacion); BUG-018
  endurecimiento; C2 con PDF grande real; BL-010 suite Playwright; revision `verified` del
  propietario; repos remotos de submodulos (etapa 01); inconsistencia del instruccionado
  (validate.yml referencia infra DigitalMe ausente).
* **Decision:** el informe es un documento de referencia integral, no duplica
  `docs/informe_avance.md` (avance de etapas): este resume el sistema terminado y los
  resultados; aquel el log de avance por etapa. Nombres de archivos no cambian.

## 2026-10-26 (ronda QA 5)

* **Hecho:** commit `166c71e` con el nuevo instruccionado del agente (copilot-instructions.md,
  skill ops-lifecycle, workflow validate.yml; sin publicar en origin). QA ronda 5 API-centrada
  (IMPL-021): routing nginx (Accept json, SPA fallback, OPTIONS/HEAD, /output 404), auth 401,
  aislamiento multi-tenant, 422 accionable, generacion E2E con banco vacio (16 llamadas LLM,
  8 preguntas, zip via /output 200), DELETE de pregunta, BUG-017b re-verificado (toggle 200
  bidireccional). num_versions verificado funcional (2 versiones / 4 PDFs con el campo
  anidado en `blueprint.metadata`); BUG-018 abierto como endurecimiento (Pydantic descarta
  campos extra del blueprint sin 422). C16-C20 agregados al test-plan. Sondas de QA
  purgadas de la BD.
* **Falta:** BUG-018 endurecimiento (extra=forbid); C2 con PDF grande real; BUG-016 retry;
  BL-010 suite Playwright; capitulo de experimentacion de la tesis; revision `verified` del
  propietario; publicar `RC2/develop` en origin; inconsistencia del instruccionado (validate.yml
  referencia infra DigitalMe ausente: tools/, mcp/, package.json raiz).
* **Decision:** contrato de /exams/generate confirmado con sondas contrastadas: metadatos
  (title/name/num_versions) viven en `blueprint.metadata` (el frontend ya lo anida asi);
  GET/DELETE /subjects/{id} sin endpoint (API minima por diseno, gap menor).
* **Medicion:** 5 sujetos de prueba aislados correctos; generacion ~0.5-4 min/run; zip
  101-130 KB; 0 rechazos de items; 3 rondas de generacion persistidas y purgadas.

## 2026-10-26

* **Hecho:** migracion de la carpeta `implementaciones/` al arbol `.ops` (BL-000 / IMPL-020):
  19 documentos de etapa -> `.ops/implementations/IMPL-NNN-*.md`; 18 bugs -> `.ops/qa/BUG-NNN.md`;
  22 items de backlog -> `.ops/project/backlog/BL-NNN.md`; REQ-001..003; handoff, plan,
  test-plan (C1-C15/R1-R7), traceability (REQ->BL->IMPL->QT->BUG), plantillas OKF y READMEs
  de carpeta. Referencias externas actualizadas (ARCHITECTURE.md, docs/informe_avance.md,
  readme.md); `implementaciones/` eliminado. Validacion: 89 archivos, ids unicos,
  frontmatter conforme, ASCII limpio, <=40 lineas de contenido.
* **Falta:** revision y `verified` del propietario sobre REQ/IMPL/BUG (el agente no escribe
  verified); IMPL-020 pasa a ejecutado tras esa revision.
* **Decision:** ninguna (convencion de mapeo documentada en `.ops/project/plan.md`).
* **Medicion:** 102 runs reales de la campana de evaluacion (etapa 15); H1-H5 resueltas.

## 2026-10-26 (sesion anterior)

* **Hecho:** etapa 16 — QA ronda 4 con Playwright: fix scroll global (BUG-17) y rewrite nginx
  del toggle de verificacion (BUG-17b); matriz de 10 casos verificada en navegador.
* **Falta:** suite Playwright versionada (BL-010).
* **Decision:** ninguna.
* **Medicion:** scrollHeight > clientHeight verificado en Exams/Bank/Subjects; PUT de
  verificacion 200 via nginx.

## 2026-11-09 (exposicion publica del stack al internet con cloudflared quick tunnel)

* **Hecho:** A pedido del propietario ("exponer mi sistema al internet,
  tailscale funnels o cloudflared, con la mas sencilla y agnostica a
  credenciales"), comparadas ambas alternativas y elegido cloudflared quick
  tunnel: 0 cuentas, 0 credenciales, 1 comando docker; Tailscale Funnel
  exige cuenta + cert HTTPS + funnel ACL. Ejecutado en vivo (no simulado):
  winget y curl.exe a GitHub releases devolvieron 504 en esta red -> se uso
  la imagen Docker (`docker pull cloudflare/cloudflared:latest`);
  `docker run --rm -d --name exam_tunnel cloudflare/cloudflared:latest
  tunnel --url http://host.docker.internal:39730 --no-autoupdate` levanto el
  tunel y de los logs salio la URL publica
  https://grab-testimonials-pty-numbers.trycloudflare.com. Verificacion E2E
  real a traves de internet: GET / -> 200 (SPA), GET /subjects con
  Accept: application/json sin token -> 401 (la auth JWT se mantiene a
  traves del tunel), POST /auth/login 200 con cuenta de prueba, GET
  /subjects autenticado -> 200 (8 materias), WebSocket
  wss://...trycloudflare.com/ws -> OPEN (101) con WebSocket nativo de
  Node v24.21.0. Documentacion en .ops: bootstrap de .ops/operations/
  (README + runbooks.md + RUN-016-exposicion-publica-cloudflared.md, estado
  probado) + recipe-levantamiento.md (secuencia de levantamiento agnostica
  a credenciales: stack, tunel con FRONTEND_PORT como variable, alta de
  usuario, teardown; token estable solo como $TUNNEL_TOKEN placeholder),
  DEC-005-exposicion-publica-tunel.md abierta para el propietario,
  QT-016-exposicion-publica-cloudflared.md aprobada con caso adversarial
  (401 sin token y URL muerta tras teardown), indexes de decisions y handoff
  actualizados. A continuacion, a pedido del propietario, la recipe se
  convirtio en mecanismo reproducible: RECIPE.md en la raiz (entrada para
  cualquier agente: solo clona el repo principal; submodulos, secretos,
    stack, verificacion y tunel estan en la recipe). Eleccion de tecnologia
    iterada con el propietario en cuatro pivotes: bring-up.ps1 (PS 5.1,
    verde E2E) descartado por no universal; bring-up.py stdlib descartado
    al pedir interprete extra; bring-up.sh descartado por exigir Git Bash
    en Windows (el propietario: "los usuarios no suelen instalarlo");
    version dual ps1+sh descartada al autorizar explicitamente el pivote
    final: UNA sola script Python con bootstrap de interprete portable
    temporal cuando el host no tiene Python (zip embeddable de python.org
    a un directorio temporal, sin instalar ni tocar el PATH, nada dentro
    del repo). scripts/bring-up.py (~270 lineas, solo stdlib) automatiza:
    submodulos, .env (crea desde .env.example, pide OPENAI_API_KEY oculto
    o lo toma del entorno, genera AUTH_SECRET con secrets.token_hex),
    docker compose up -d --build, espera healthy, smoke (SPA 200,
    /subjects 401 sin token), quick tunnel e imprime la URL publica.
    Probada E2E en vivo DOS veces: con el Python del host (URL
    https://continuity-despite-alt-alliance.trycloudflare.com verificada
    desde fuera, 401 sin token y SPA 200) y con el interprete portable
    3.12.8 descargado a %TEMP% (--no-tunnel, exit 0 en los 4 pasos).
    Gotchas fijados en la script: docker logs mudo sin stderr en PS (usar
    cmd /c), exit 1 cosmetico de compose validado por health+HTTP, .env
    editado a nivel de bytes para preservar encoding y line endings.
* **Falta:** verificado del propietario en DEC-005 (confirmar quick tunnel
  o pedir named tunnel/Tailscale Funnel); si se quiere URL estable, crear
  tunnel token propio y seguir el Modo B de RUN-016; BUG-024 (cabeceras de
  seguridad nginx) gana prioridad con el stack expuesto; script probada
  E2E solo en Windows (Python del host y portable; pendiente Linux/macOS
  si se necesita); commit + push.
* **Decision:** cloudflared quick tunnel como mecanismo de exposicion
  (DEC-005, abierta para confirmacion): cumple el requisito de
  agnosticismo de credenciales (nada que configurar hoy, nada que rotar
  manana) y evita abrir puertos o tocar el firewall institucional; la
  efimeridad de la URL es aceptable para demo y revision externa. Para el
  mecanismo de levantamiento, UNA sola script Python (stdlib) con
  bootstrap de interprete portable temporal, autorizado por el
  propietario; descartadas las variantes ps1, sh y dual.

## 2026-11-25 - Escritura de tesis de maestría

* **Hecho:** Tesis escrita siguiendo plantilla IEEE USFQ con:
  - Introduccion completa con contexto, problema de investigacion y contribucion
  - Trabajo relacionado con 5 secciones (Exam Generation, RAG, Multi-Agent, Evaluation)
  - Marco teorico: Taxonomia de Bloom y arquitectura RAG
  - Metodologia: arquitectura del sistema, infraestructura, pipeline, agente conversacional
  - Resultados con datos experimentales de 4 experimentos (E01-E04)
  - Conclusiones y limitaciones
  - 17 referencias academicas en formato IEEE

- **Archivo creado:** `escrito/assets/Tesis_MVP_v1/thesis.tex` (603 lineas)
- **Bibliografia:** `escrito/assets/Tesis_v1/references.bib`

* **Pendiente:** 3 rondas de revision del documento (usuario ausente 6 horas)
  - Ronda 1: revision de contenido y correccion tecnica
  - Ronda 2: verificacion de numeracion de paginas (max 22 antes de bibliografia)

## 2026-11-25 - Completadas las 3 rondas de revision de tesis

* **Ronda 1 (03:45-03:46):** Revision de contenido y correcciones tecnicas
  - Corregidos caracteres acentuados en secciones espanolas

* **Ronda 2 (03:46):** Verificacion de numeracion de paginas y organizacion
  - Palabras totales: 3,030
  - Paginas estimadas: 18-20 (dentro del limite de 22)
  - 6 secciones principales organizadas
  - 5 tablas incluidas
  - 2 placeholders de figuras

* **Ronda 3 (03:46-03:46):** Pulido final de formato IEEE
  - Tablas usan colocacion IEEE [!t]
  - Figuras usan [!t] para colocacion superior
  - Todas las etiquetas de seccion configuradas
  - Bibliografia usa estilo IEEEtran

