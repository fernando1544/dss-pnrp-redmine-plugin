# Decision Support System (`dss_pnrp`) - Plugin para Redmine

Extensión de plugin para **Redmine 6.1** orientada al soporte en la toma de decisiones sobre Ingeniería de Requerimientos, combinando:

1. **Priorización de Requerimientos**: ordenamiento multicriterio basado en relaciones de preferencia difusa.
2. **Planificación de Próximos Lanzamientos bajo Incertidumbre - Consonant NRP** *(extensión desarrollada en este trabajo)*: selección y secuenciación de requerimientos mediante Programación Matemática Difusa y Teoría de Posibilidades.

## Contexto Académico

- **Trabajo Final de Carrera**: *Extensión de plugin en Redmine para la planificación de próximos lanzamientos de software bajo incertidumbre utilizando lógica difusa*
- **Autor**: Fernando Pereyra Rausch — Especialización en Ingeniería en Sistemas de Información, Universidad Tecnológica Nacional (UTN Facultad Regional Concepción del Uruguay)
- **Tutor**: Dr. Carlos Casanova Pietroboni
- **Grupo de Investigación**: GIICOS
  
Este repositorio es un *fork* y extensión directa del proyecto previo desarrollado por **Manuel Chichi** ([manuelchichi/dss-pnrp-redmine-plugin](https://github.com/manuelchichi/dss-pnrp-redmine-plugin)), articulado con la API externa de cálculo en FastAPI ([manuelchichi/dss-pnrp-api](https://github.com/manuelchichi/dss-pnrp-api)).

## Fundamento Científico (Consonant NRP)

A diferencia del *Next Release Problem* (NRP) determinista clásico, la extensión implementa el modelo **Consonant NRP** propuesto por Casanova Pietroboni, Schab y Prado (2024):

- **Esfuerzos difusos trapezoidales** `ẽ_j = (e1j, e2j, e3j, e4j)` por requerimiento (`0 ≤ e1 ≤ e2 ≤ e3 ≤ e4`), junto con el registro de esfuerzo real consumido (`real_effort`).
- **Presupuesto / capacidad difusa** del ciclo `p̃ = (p1, p2, p3, p4)` y secuencia discreta de niveles de corte α (`AC`, terminando en `1.0`).
- **Familia consonante de planes**: solución anidada compuesta por un **Núcleo Seguro** por necesidad (`X_α^Nec`) y un conjunto contingente de **Holgura / XP Slack** por posibilidad (`X_α^Pos`), maximizando el beneficio esperado `E[Z̃]`.
- **Revisión de Plan (*Plan Revision*) y medidas `Pos / Nec`**: evaluación en vivo frente a cambios de disponibilidad o esfuerzos reales conocidos.
- **Integración nativa con Redmine**: respeto de precedencias entre peticiones (`IssueRelation`) y volcado automático de la alternativa elegida a la `Target Version` (`fixed_version_id`).

Los bocetos iniciales del flujo completo del módulo están disponibles en el siguiente enlace:

- **[Ver bocetos en Excalidraw](https://excalidraw.com/#json=c94orWohKsqLBlHezIK33,yXtNBFFPmyk8f-hG3SZLlA)**

## Puesta en Marcha en Desarrollo (Docker)

### Requisitos
- [Docker](https://docs.docker.com/engine/install/ubuntu/) y Docker Compose.

### Pasos para levantar el entorno local

1. **Crear el archivo de reinicio requerido por `docker-compose.dev.yaml`**:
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

## Referencias

- Bagnall, A. J., Rayward-Smith, V. J., & Whittley, I. M. (2001). *The next release problem*. Information and Software Technology, 43(14), 883–890.
- Casanova Pietroboni, C. A., Schab, E. A., & Prado, L. M. (2024). *Uncertainty-permeable Analytics for the Next Release Problem through Fuzzy Mathematical Programming and Possibility Theory*. UTN — FRCU. Zenodo: [10.5281/zenodo.10501374](https://doi.org/10.5281/zenodo.10501374).
- Chichi, M., Prado, L. M., & Pereyra, F. N. (2025). *Plugin Redmine (`dss-pnrp-redmine-plugin`)*. GitHub: [manuelchichi/dss-pnrp-redmine-plugin](https://github.com/manuelchichi/dss-pnrp-redmine-plugin).
- Chichi, M., & Prado, L. M. (2025). *API y Algoritmo de búsqueda (`dss-pnrp-api`)*. GitHub: [manuelchichi/dss-pnrp-api](https://github.com/manuelchichi/dss-pnrp-api).
