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

>  **Completar con datos reales de las corridas.** Las celdas con `—` deben reemplazarse.

| Escenario | p95 | p99 | Error rate | Throughput | Resultado |
|---|---|---|---|---|---|
| Baseline | — ms | — ms | —% | — req/s | ✅ / ❌ |
| Carga | — ms | — ms | —% | — req/s | ✅ / ❌ |
| Estrés | — ms | — ms | —% | — req/s | ✅ / ❌ |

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

>  **Completar con hallazgos reales.**

- **Mejor desempeño:** _[Ej.: el escenario baseline cumplió todos los SLO con margen amplio.]_
- **Punto de degradación:** _[Ej.: el sistema comenzó a superar p95 = 300 ms a partir de ~350 VUs.]_
- **Métrica más crítica:** _[Ej.: el p99 fue el primero en superar el SLO bajo estrés.]_
- **Cumplimiento de SLO:** _[Ej.: baseline , carga , estrés ]_
- **Limitaciones:** _[Ej.: pruebas ejecutadas en entorno local con recursos limitados; resultados pueden mejorar en staging.]_

---

## 8. Mejoras propuestas

>  **Ajustar según los hallazgos reales.**

| Problema | Mejora propuesta |
|---|---|
| p95 alto en carga | Revisar consultas lentas e índices en la tabla de votantes |
| Error rate alto en estrés | Ajustar timeouts y aumentar pool de conexiones (HikariCP) |
| Saturación en picos | Agregar circuit breaker (Resilience4j) en `/register` |
| Latencia en DB | Revisar query plan y problemas N+1 |
| Gate CI ausente | Configurar umbral automático: fallar si p95 > 300 ms o error rate > 1% |

---

## 9. Reflexión final

> **Completar con las respuestas del equipo.**

**1. ¿Qué métrica fue más sensible y por qué?**

_[Respuesta aquí.]_

**2. ¿Cuál fue el principal cuello de botella y cómo lo mitigarías?**

_[Respuesta aquí.]_

**3. ¿Qué cambiarías del diseño para mejorar el rendimiento?**

_[Respuesta aquí.]_
