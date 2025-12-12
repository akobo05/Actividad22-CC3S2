# Actividad: Observabilidad y Telemetría

## 1. Diferencia entre Monitoreo y Observabilidad
* **Monitoreo:** Es el proceso de recolección, agregación y análisis de métricas para saber *el estado* de un sistema (¿Está arriba? ¿Cuánta CPU usa?). Se basa en preguntas predecibles ("known unknowns").
* **Observabilidad:** Es una propiedad del sistema que permite entender su estado interno a partir de sus salidas externas (logs, métricas, trazas). Nos permite responder *por qué* está ocurriendo un comportamiento inesperado ("unknown unknowns").

## 2. Tipos de Telemetría en este Stack
* **Métricas (Prometheus):** Datos numéricos agregados temporalmente. Ejemplo: `http_server_requests_total`. Ideales para ver tendencias y saturación.
* **Logs (Loki):** Registros textuales de eventos discretos con marca de tiempo. Ejemplo: `logger.info("Listing items")`. Vitales para el contexto y detalles de errores.
* **Trazas (Tempo):** Representación del recorrido de una petición a través de los microservicios. Permiten visualizar latencias y dependencias entre componentes.

## 3. Diagrama de Flujo de Datos
```mermaid
graph LR
    App -->|OTEL SDK| OTEL_Collector
    OTEL_Collector -->|Métricas| Prometheus
    OTEL_Collector -->|Logs| Loki
    OTEL_Collector -->|Trazas| Tempo
    Prometheus --> Grafana
    Loki --> Grafana
    Tempo --> Grafana
    Grafana -->|Visualización| Usuario