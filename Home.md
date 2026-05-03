# Wiki — Taller de Pruebas de Carga y Rendimiento

**Integrantes:**

| Nombre | Correo institucional |
|---|---|
| Juanita Parra | juanitapasu@unisabana.edu.co |
| Alejandro Parra | alejandropaga@unisabana.edu.co |
| Esteban Sequeda | estebansequeda@unisabana.edu.co |

---

## 1. Inicio

**Proyecto:** Pruebas de rendimiento sobre la API de la Registraduría Nacional  
**Sistema probado:** API REST Spring Boot — registro de votantes  
**Endpoint principal:** `POST /register`  
**URL base:** `https://<PERF_BASE_URL>` (secret en CI) / `http://localhost:8080` (local)

**Objetivo general:** Diseñar, implementar y ejecutar pruebas de carga (baseline, carga, estrés) sobre el endpoint `POST /register`, validando que el sistema cumpla los SLO definidos y documentando hallazgos para la toma de decisiones técnicas.

**Body de la petición:**
```json
{
  "name": "Ana",
  "id": 100,
  "age": 30,
  "gender": "FEMALE",
  "alive": true
}
```
**Respuesta esperada:** `200 OK` — cuerpo `VALID`

---

## 2. Tipos de pruebas

| Tipo | Objetivo |
|---|---|
| **Baseline** | Medir el comportamiento normal inicial sin optimizaciones |
| **Carga** | Probar el sistema con la demanda esperada en producción |
| **Estrés** | Encontrar el punto donde el sistema falla o se degrada |
| Spike | Probar picos bruscos de tráfico _(no implementado en este taller)_ |
| Soak | Probar estabilidad durante largo tiempo _(no implementado en este taller)_ |

Los tres escenarios mínimos (baseline, carga, estrés) están implementados en `perf/scripts/register_voter_k6.js`.

---

## 3. Modelos de carga

Se utilizó **modelo cerrado** (VUs fijos o con stages), controlando el número de usuarios virtuales en todo momento. El RPS resultante varía según la latencia del servidor.

| Escenario | Modelo | Ramp-up | Duración total |
|---|---|---|---|
| Baseline | 50 VUs fijos | — | 15 min |
| Carga | 0 → 200 VUs (stages) | 10 min | ~35 min |
| Estrés | 200 → 600 VUs (stages) | progresivo | Hasta degradación |

```javascript
// Baseline
export const options = { vus: 50, duration: '15m' };

// Carga
export const options = {
  stages: [
    { duration: '10m', target: 200 },
    { duration: '20m', target: 200 },
    { duration: '5m',  target: 0   },
  ],
};

// Estrés
export const options = {
  stages: [
    { duration: '10m', target: 200 },
    { duration: '10m', target: 400 },
    { duration: '10m', target: 600 },
    { duration: '5m',  target: 0   },
  ],
};
```

---

## 4. Plan de pruebas

**Alcance:** Endpoint único `POST /register` (RegistryController.java).  
**Datos de prueba:** `perf/data/voters.csv` (≥ 200 filas) — parametrizados para evitar caché feliz.  
**Herramienta:** k6  
**Ambiente:**

| Variable | Valor |
|---|---|
| URL local | `http://localhost:8080` |
| URL CI | Secret `PERF_BASE_URL` en GitHub Actions |
| Perfil Spring Boot | `perf` |

**SLO definidos:**

| Métrica | Objetivo |
|---|---|
| p95 latencia | ≤ 300 ms |
| p99 latencia | ≤ 800 ms |
| Error rate | < 1% |
| Throughput base | ≥ 100 req/s |

**Riesgos identificados:**
- Secret `PERF_BASE_URL` ausente bloquea el pipeline sin exponer la URL.
- Resultados locales pueden diferir de staging por diferencias de hardware.
- Rate limiting del servidor puede disparar errores 429 en estrés.

---

## 5. Ejecución

### Instalación de k6

```bash
# Windows (Chocolatey)
choco install k6

# Windows (Winget)
winget install grafana.k6

# Linux / Mac
sudo apt install k6

# Verificar
k6 version
```

### Comandos locales

```bash
# Baseline
k6 run --summary-export=perf/results/baseline-summary.json \
       perf/scripts/register_voter_k6.js \
       -e SCENARIO=baseline -e BASE_URL=http://localhost:8080

# Carga
k6 run --summary-export=perf/results/load-summary.json \
       perf/scripts/register_voter_k6.js \
       -e SCENARIO=load -e BASE_URL=http://localhost:8080

# Estrés
k6 run --summary-export=perf/results/stress-summary.json \
       perf/scripts/register_voter_k6.js \
       -e SCENARIO=stress -e BASE_URL=http://localhost:8080
```

### Generar reportes HTML

```bash
python perf/scripts/summary_to_html.py perf/results/baseline-summary.json perf/results/baseline-report.html
python perf/scripts/summary_to_html.py perf/results/load-summary.json     perf/results/load-report.html
python perf/scripts/summary_to_html.py perf/results/stress-summary.json   perf/results/stress-report.html
```

### Pipeline CI — GitHub Actions

Archivo: `.github/workflows/perf-register-voter.yml`  
Secret requerido: `PERF_BASE_URL` (Settings → Secrets → Actions)

- **En cada PR:** se ejecutan baseline y carga automáticamente.
- **On-demand:** estrés se lanza con `workflow_dispatch`.
- Los artefactos se publican bajo el nombre `perf-results` en cada run.

```yaml
- name: Run baseline
  run: k6 run --summary-export=perf/results/baseline-summary.json
              perf/scripts/register_voter_k6.js
  env:
    BASE_URL: ${{ secrets.PERF_BASE_URL }}

- name: Upload artifacts
  uses: actions/upload-artifact@v4
  with:
    name: perf-results
    path: perf/results/**
```

---

## 6. Resultados

| Escenario | p95 | p99 | Error rate | Throughput | Resultado |
|---|---|---|---|---|---|
| Baseline | 3.10 ms | N/D* | 0.000% | 11 048.35 req/s | ✅ |
| Carga | 33.08 ms | N/D* | 0.027% | 8 175.19 req/s | ✅ |
| Estrés | 40.77 ms | N/D* | 0.105% | 11 324.49 req/s | ✅ |

_\* p99 no disponible en el resumen exportado por k6 para estos escenarios._

Los tres escenarios cumplen los SLO definidos (p95 ≤ 300 ms, error rate < 1%). El throughput supera ampliamente el umbral de referencia de 100 req/s en todos los casos.

**Comparación vs baseline (Δ%):**

| Métrica | Baseline | Carga | Δ% Carga | Estrés | Δ% Estrés |
|---|---|---|---|---|---|
| p95 latencia | 3.10 ms | 33.08 ms | +967% | 40.77 ms | +1 215% |
| Error rate | 0.000% | 0.027% | — | 0.105% | — |
| Throughput | 11 048 req/s | 8 175 req/s | -26% | 11 324 req/s | +2.5% |

**Artefactos generados:**

| Archivo | Descripción |
|---|---|
| `perf/results/baseline-summary.json` | Métricas JSON baseline |
| `perf/results/load-summary.json` | Métricas JSON carga |
| `perf/results/stress-summary.json` | Métricas JSON estrés |
| `perf/results/baseline-report.html` | Reporte HTML baseline |
| `perf/results/load-report.html` | Reporte HTML carga |
| `perf/results/stress-report.html` | Reporte HTML estrés |

_Adjuntar capturas del terminal o del reporte HTML aquí. Enlace al run de Actions: [pendiente]_

---

## 7. Conclusiones técnicas

- **Mejor desempeño:** El escenario baseline obtuvo el p95 más bajo (3.10 ms) y cero errores, confirmando que el sistema responde de forma óptima bajo carga mínima.
- **Punto de degradación:** La latencia p95 sube de 3.10 ms (baseline) a 33.08 ms en carga (+967%) y 40.77 ms en estrés (+1 215%). Aunque el incremento porcentual es alto, los valores absolutos se mantienen muy por debajo del SLO de 300 ms — el sistema tiene capacidad holgada.
- **Throughput:** El escenario de carga (0→200 VUs) tuvo el throughput más bajo (8 175 req/s), un 26% menos que el baseline, posiblemente por overhead en la fase de ramp-up. En estrés el throughput se recuperó (11 324 req/s).
- **Cumplimiento de SLO:** baseline ✅, carga ✅, estrés ✅. Los tres escenarios cumplen p95 ≤ 300 ms y error rate < 1%.
- **Limitaciones:** El p99 no fue registrado en los resúmenes exportados; se recomienda habilitar explícitamente `http_req_duration{p(99)}` en los thresholds de k6 para futuras corridas. Las pruebas se ejecutaron en entorno local; los resultados pueden variar en staging.

---

## 8. Mejoras propuestas

Los tres escenarios cumplieron los SLO, pero se identificaron oportunidades de mejora para mayor robustez:

| Observación | Mejora propuesta |
|---|---|
| p99 no capturado en los reportes | Agregar threshold explícito `p(99)<800` en las opciones de k6 |
| Throughput cae 26% en carga vs baseline | Investigar overhead de ramp-up; revisar pool de conexiones (HikariCP) |
| Error rate sube de 0% a 0.105% en estrés | Monitorear tipo de error (timeout vs 5xx); agregar circuit breaker si crece |
| Pruebas solo en entorno local | Ejecutar en staging con especificaciones similares a producción para validar resultados |
| Gate CI no configurado aún | Añadir threshold automático en k6 y umbral de fallo en el workflow de Actions |

---

## 9. Reflexión final

**1. ¿Qué métrica fue más sensible y por qué?**

La latencia p95 fue la métrica más sensible: pasó de 3.10 ms en baseline a 33.08 ms en carga, un incremento de casi 10x con solo cuadruplicar los VUs. Aunque se mantuvo dentro del SLO, la velocidad de degradación indica que el sistema es sensible al aumento de concurrencia mucho antes de llegar a su límite de errores.

**2. ¿Cuál fue el principal cuello de botella y cómo lo mitigarías?**

El cuello de botella más visible fue el throughput bajo en el escenario de carga (8 175 req/s vs 11 048 en baseline), que sugiere contención durante la fase de ramp-up. Se mitigaría ajustando el tamaño del pool de conexiones de la base de datos (HikariCP) y evaluando si el endpoint realiza operaciones de escritura sincrónicas que puedan convertirse en asíncronas.

**3. ¿Qué cambiarías del diseño para mejorar el rendimiento?**

Se añadiría un caché de validación para IDs de votantes ya procesados (evitar consultas redundantes a la DB), se habilitaría el p99 en los thresholds de k6 para tener visibilidad completa del percentil más crítico, y se replicaría el ambiente de pruebas en staging para que los resultados sean representativos de producción.
