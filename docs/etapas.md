# Etapas del proyecto

Plan de trabajo de noc-incident-lab, armado a partir del documento de diseño. Cada etapa termina en algo que funciona y se puede mostrar en el repo. No se pasa a la siguiente sin cumplir su criterio de "terminado".

| Etapa | Nombre | Dónde se trabaja | Duración estimada |
|---|---|---|---|
| 0 | Repo y preparación | PC + GitHub | 1 día |
| 1 | Base de monitoreo | Pi | 1 semana |
| 2 | Alertas en serio | Pi | 1 semana |
| 3 | Logs y chequeos externos | Pi | 1 semana |
| 4 | La empresa ficticia y su día normal | Pi + PC | 1 semana + 2 de observación |
| 5 | Fallas ocultas y simulador | Pi + PC + repo privado | 2 a 3 semanas |
| 6 | Nivel avanzado | Pi + PC | continuo |

---

## Etapa 0: Repo y preparación

**Objetivo:** tener el repositorio publicado con la estructura de carpetas y las reglas para no subir secretos.

- [x] Carpeta `noc-incident-lab` con la estructura base
- [x] `.gitignore` que excluye `.env`, claves y el código de las fallas
- [x] `.env.example` con las variables necesarias (sin valores reales)
- [x] Repositorio `noc-incident-lab` creado en GitHub y primer push
- [ ] Crear el repo privado aparte para las fallas y el simulador (`noc-incident-lab-private`)
- [ ] Inventario de lo que ya corre en la Pi (Grafana, Portainer, bot de Telegram): versiones, puertos y volúmenes

**Terminado cuando:** el repo está en GitHub, y `git status` nunca muestra un `.env`.

## Etapa 1: Base de monitoreo

**Objetivo:** ver todo lo que pasa en la Pi y en cada contenedor.

- [ ] `docker-compose.yml` con Prometheus, node_exporter, cAdvisor, Grafana y Portainer
- [ ] Migrar Grafana y Portainer existentes al compose sin perder datos (volúmenes)
- [ ] `monitoring/prometheus/prometheus.yml` con los targets
- [ ] Exportar la temperatura y el throttling (`vcgencmd`) como métrica
- [ ] Dashboard de host: CPU, RAM (available), disco, inodos, red, temperatura
- [ ] Dashboard por contenedor: CPU, RAM, red y reinicios
- [ ] Dashboards guardados como JSON en `monitoring/grafana/dashboards` y cargados por provisioning

**Terminado cuando:** `docker compose up -d` levanta todo desde cero y los dashboards aparecen solos.

## Etapa 2: Alertas en serio

**Objetivo:** alertas como las de un NOC, con severidad, `for:`, agrupación y runbook.

- [ ] Sumar Alertmanager y conectarlo al bot de Telegram (token en `.env`)
- [ ] Reglas de host en `monitoring/prometheus/rules/host.yml`
- [ ] Reglas de red y de servicios (las de servicios se completan en la etapa 3 y 4)
- [ ] Agrupación, silencios y mensaje de "resuelto"
- [ ] `DeadMansSwitch` y `TargetSinDatos`
- [ ] Primer runbook: `docs/runbooks/CPUAlta.md`, linkeado con `runbook_url`
- [ ] Validar reglas con `promtool check rules`

**Terminado cuando:** forzás una CPU alta a mano, llega el aviso a Telegram con el link al runbook, y llega el "resuelto".

## Etapa 3: Logs y chequeos externos

**Objetivo:** pasar de "qué pasa" a "por qué pasa" en un solo lugar.

- [ ] Loki + Grafana Alloy recolectando logs de contenedores y del journal
- [ ] Blackbox Exporter: ping al router y a 8.8.8.8, HTTP, DNS y certificados
- [ ] Alertas de red y de servicios que dependen de Blackbox
- [ ] Panel con métricas y logs uno al lado del otro
- [ ] Uptime Kuma (opcional)

**Terminado cuando:** desde una alerta llegás a los logs del contenedor de esa hora sin salir de Grafana.

## Etapa 4: La empresa ficticia y su día normal

**Objetivo:** conocer de memoria cómo se ve un día sin problemas.

- [ ] Los cinco servicios en `empresa/`, sin fallas: web-tienda, api-inventario, db-clientes, worker-pedidos, backup-diario
- [ ] Healthchecks y métricas propias (requests, errores, cola, duración del backup)
- [ ] Backup a las 3:00, reporte a las 8:00 y limpieza de logs los domingos a las 4:00
- [ ] Locust en la PC (`pc/locust/`) con la curva diaria y la variación de ±15%
- [ ] Alertas de ausencia: `BackupNoCorrio`, `BackupLento`, `ColaAtascada`
- [ ] Dos semanas de observación: capturas y notas en `docs/dia-normal/`

**Terminado cuando:** podés dibujar de memoria el gráfico de CPU y de tráfico de un martes y de un sábado.

## Etapa 5: Fallas ocultas y simulador

**Objetivo:** practicar a ciegas, con causas reales mezcladas con ruido normal.

- [ ] Fallas dentro del código de cada servicio, apagadas por defecto, activables por un endpoint interno con token
- [ ] Código de las fallas en el repo privado (no en este)
- [ ] Simulador en la PC: elige eventos al azar y guarda la respuesta cifrada
- [ ] Canal de Telegram de avisos de cambio
- [ ] Comando `/diagnostico` en el bot y bitácora
- [ ] Comparación de la bitácora con lo que pasó de verdad y cálculo del puntaje
- [ ] Modo aprendizaje primero, después modo guardia

**Terminado cuando:** completás una semana en modo guardia y tenés tu primera fila en `resultados/`.

## Etapa 6: Nivel avanzado

**Objetivo:** subir la dificultad y medir la evolución.

- [ ] Alertas con contexto usando `offset 1w`
- [ ] Incidentes encadenados
- [ ] Casos de seguridad: fail2ban, escaneos, logins desconocidos, puertos nuevos
- [ ] Modo examen mensual
- [ ] Gráfico de evolución de aciertos, falsos positivos, MTTA y MTTR

**Terminado cuando:** tenés tres meses de resultados y un post-mortem por cada tipo de incidente practicado.

---

## Documentación que acompaña a todas las etapas

- `README.md`: problema, arquitectura, capturas y resultados (se actualiza al cerrar cada etapa)
- `docs/runbooks/`: un runbook por alerta
- `docs/postmortems/`: un post-mortem por incidente practicado
- `resultados/`: tabla mes a mes
