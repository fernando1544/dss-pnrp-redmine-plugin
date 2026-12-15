# Decision Support System (`dss_pnrp`) — Plugin Redmine

Extensión de plugin para **Redmine 6.1** orientada al soporte en la toma de decisiones sobre Ingeniería de Requerimientos, combinando:

1. **Priorización de Requerimientos** *(módulo base heredado)*: ordenamiento multicriterio basado en relaciones de preferencia difusa.
2. **Planificación de Próximos Lanzamientos bajo Incertidumbre — Consonant NRP** *(extensión desarrollada en este trabajo)*: selección y secuenciación de requerimientos mediante Programación Matemática Difusa y Teoría de Posibilidades.

---

## Contexto Académico

- **Trabajo Final de Carrera**: *Extensión de plugin en Redmine para la planificación de próximos lanzamientos de software bajo incertidumbre utilizando lógica difusa*
- **Autor**: Fernando Pereyra Rausch — Especialización en Ingeniería en Sistemas de Información, Universidad Tecnológica Nacional (UTN — Facultad Regional Concepción del Uruguay)
- **Tutor**: Dr. Carlos Casanova Pietroboni
- **Grupo de Investigación**: GIICIS (Grupo de Investigación sobre Inteligencia Computacional e Ingeniería de Software)

Este repositorio es un *fork* y extensión directa del proyecto previo desarrollado por **Manuel Chichi** ([manuelchichi/dss-pnrp-redmine-plugin](https://github.com/manuelchichi/dss-pnrp-redmine-plugin)), articulado con la API externa de cálculo en FastAPI ([manuelchichi/dss-pnrp-api](https://github.com/manuelchichi/dss-pnrp-api)).

---

## Fundamento Científico (Consonant NRP)

A diferencia del *Next Release Problem* (NRP) determinista clásico, la extensión implementa el modelo **Consonant NRP** propuesto por Casanova Pietroboni, Schab y Prado (2024) sin alterar su formulación matemática:

- **Integración nativa con Redmine**: respeto de precedencias entre peticiones (IssueRelation), utilidad (b) tomada desde la prioridad nativa de Redmine (seteada de forma estándar o como resultado del proceso previo de Priorización), y guardado/sobrescritura directa del plan seleccionado sobre la Target Version (fixed_version_id), permitiendo probar nuevas corridas sin alterar lo ya guardado.
- **Esfuerzos difusos trapezoidales** (`e1`, `e2`, `e3`, `e4`) por requerimiento (`0 <= e1 <= e2 <= e3 <= e4`), junto con el registro de esfuerzo real consumido (`real_effort`).
- **Presupuesto / capacidad difusa** del ciclo (`p1`, `p2`, `p3`, `p4`) y secuencia discreta de niveles de corte alfa (`AC`, terminando en `1.0`).
- **Familia consonante de planes**: solución anidada compuesta por un **Núcleo Seguro** (planes de necesidad) y un conjunto contingente de **Holgura / XP Slack** (planes de posibilidad), maximizando el beneficio esperado (`E[Z]`).
- **Revisión de Plan (*Plan Revision*) y medidas `Pos` / `Nec`**: recálculo automático en el tablero ante cambios de disponibilidad o esfuerzos reales en las peticiones, reflejando en vivo cómo varía el beneficio esperado (`E[Z]`).
- **Integración nativa con Redmine**: respeto de precedencias entre peticiones (`IssueRelation`), utilidad derivada desde prioridad o priorización previa, y guardado/sobrescritura directa del plan seleccionado sobre la `Target Version` (`fixed_version_id`), permitiendo probar nuevas corridas sin alterar lo ya guardado.

---

## Bocetos de Interfaz (Excalidraw)

Los bocetos iniciales del flujo completo del módulo NRP (5 pantallas) están disponibles en el siguiente enlace:

- **[Ver bocetos en Excalidraw](https://excalidraw.com/#json=c94orWohKsqLBlHezIK33,yXtNBFFPmyk8f-hG3SZLlA)**

---

## Estado de Implementación y Hoja de Ruta

- [x] **Objetivo 1 — Esquema de base de datos NRP**: migraciones y modelos `NextReleaseProcess`, `NrpRelatedIssue`, `NrpFuzzyEffort`, `NrpExecution` y `NrpSolution`.
- [ ] **Objetivo 2 — Extensión de `Issue`**: parches (`IssuePatch`, `IssuesControllerPatch`) y *view hooks* para capturar `(e1, e2, e3, e4)` y `real_effort` dentro de cada petición.
- [ ] **Objetivo 3 — Flujo CRUD inicial del proceso**: listado en `requeriment_engineering/index`, alta básica (`new`/`create`), vista `show`, rechazo (`reject`) y eliminación (`destroy`).
- [ ] **Objetivo 4 — Cliente HTTP + Solver Consonant NRP**: integración desacoplada con la API FastAPI para instanciar y resolver el modelo difuso exacto.
- [ ] **Objetivo 5 — Visualización consonante, recálculo automático y volcado a Redmine**: interfaz para interpretar `X_Nec` / `X_Pos`, recalcular `Pos` / `Nec` y `E[Z̃]` ante cambios de esfuerzo y guardar/sobrescribir el plan sobre `fixed_version_id`.
- [ ] **Objetivo 6 — Validación**: casos de estudio, pruebas automatizadas y evaluación con usuarios.

---

## Puesta en Marcha en Desarrollo (Docker)

### Requisitos
- [Docker](https://docs.docker.com/engine/install/ubuntu/) y Docker Compose.
- *(Opcional)* [Mise](https://mise.jdx.dev/) / `direnv` para sumar `./bin` al `PATH` automáticamente.

### Pasos para levantar el entorno local

1. **Crear el archivo de reinicio requerido por `docker-compose.dev.yaml`** (evita que Docker monte una carpeta en su lugar):
   ```bash
   touch always_restart.txt
   ```

2. **Construir e iniciar Redmine 6.1 + MariaDB 12** (ejecuta automáticamente las migraciones de Redmine y del plugin):
   ```bash
   ./bin/docker-dev up -d --build
   ```

3. **Cargar datos iniciales de Redmine y proyectos de prueba** (`InitsLoader` crea `Proyecto 1` con 10 issues y `Proyecto 2` con 50 issues):
   ```bash
   docker compose -f docker-compose.yaml -f docker-compose.dev.yaml exec -T redmine \
     bundle exec rails runner 'Redmine::DefaultData::Loader.load("es"); DssPnrp::InitsLoader.run'
   ```

4. **Acceder a la aplicación**:
   - URL: `http://localhost:8080`
   - Usuario / Contraseña por defecto: `admin` / `admin`
   - Módulo del plugin en proyectos: `Proyectos → Proyecto 1 → Requeriment Engineering`

5. **Configurar la dirección de la API externa (`dss-pnrp-api`)**:
   - Desde Redmine: `Administración → Plugins → Decision Support System → Configurar` (`backend_address`, por defecto `http://fastapi:80`).

Para más comandos de mantenimiento (migraciones manuales, consola Rails, permisos, entorno productivo), consultá [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Referencias

- Bagnall, A. J., Rayward-Smith, V. J., & Whittley, I. M. (2001). *The next release problem*. Information and Software Technology, 43(14), 883–890.
- Casanova Pietroboni, C. A., Schab, E. A., & Prado, L. M. (2024). *Uncertainty-permeable Analytics for the Next Release Problem through Fuzzy Mathematical Programming and Possibility Theory*. UTN — Facultad Regional Concepción del Uruguay.
- Casanova, C., Schab, E., & Prado, L. (2024). *giicis/consonant-nrp: Release for publication*. Zenodo: [10.5281/zenodo.10501374](https://doi.org/10.5281/zenodo.10501374).
- Chichi, M., Prado, L. M., & Pereyra, F. N. (2025). *Plugin Redmine (`dss-pnrp-redmine-plugin`)*. GitHub: [manuelchichi/dss-pnrp-redmine-plugin](https://github.com/manuelchichi/dss-pnrp-redmine-plugin).
- Chichi, M., & Prado, L. M. (2025). *API y Algoritmo de búsqueda (`dss-pnrp-api`)*. GitHub: [manuelchichi/dss-pnrp-api](https://github.com/manuelchichi/dss-pnrp-api).
