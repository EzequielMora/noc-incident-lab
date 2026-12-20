# noc-incident-lab

Homelab en una Raspberry Pi para entrenar el trabajo de un NOC: distinguir lo normal de lo anómalo y encontrar la causa raíz de una alerta sin saberla de antemano.

La Pi corre una empresa ficticia (una tienda web con API, base de datos, worker y backups) con un día de trabajo realista. Un simulador que corre en la PC activa eventos normales y fallas ocultas en el código de los servicios. Cada alerta se investiga con Grafana, logs y comandos, y se registra en una bitácora que después se compara con lo que pasó de verdad.

## Arquitectura

- **Raspberry Pi:** la empresa ficticia y el stack de monitoreo (Prometheus, Alertmanager, Grafana, Loki, Alloy, Blackbox Exporter, node_exporter, cAdvisor, Portainer), todo en Docker.
- **PC:** Locust (tráfico de usuarios) y el simulador de eventos, para no dejar rastros en la Pi.
- **Telegram:** alertas, avisos de cambio y bitácora con `/diagnostico`.

## Estructura

```
docs/            etapas, runbooks, post-mortems y notas del día normal
monitoring/      configuración de Prometheus, Alertmanager, Grafana, Loki, Alloy y Blackbox
empresa/         los cinco servicios de la tienda (sin el código de las fallas)
pc/              generador de tráfico (Locust)
resultados/      puntaje mes a mes: aciertos, falsos positivos, MTTA y MTTR
```

El código de las fallas, el simulador y las claves de cifrado viven en un repo privado aparte.

## Estado

Ver [docs/etapas.md](docs/etapas.md). Etapa actual: **0, repo y preparación**.
