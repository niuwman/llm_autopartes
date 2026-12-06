# AGENTS.md — Plataforma IA de Autopartes (CRM WhatsApp / Instagram)

## 1. Contexto y Objetivo del Sistema
Este repositorio contiene la arquitectura completa de un **Asistente Mecánico y Vendedor Virtual con IA** para un CRM multi-tenant de autopartes en Latinoamérica (con enfoque en el parque automotor de Venezuela y la región), desplegado en un **VPS Ubuntu Server 24.04 (actualmente solo CPU)** mediante **Docker Compose**.

El agente IA debe:
1. Orientar técnicamente al comprador ante síntomas o fallas de su vehículo (como un mecánico experimentado con lenguaje claro y directo).
2. Identificar la pieza exacta, validar compatibilidad vehicular (`fitment`) y ofrecer códigos OEM o equivalencias *aftermarket* disponibles en el inventario de cada tienda.
3. **Cero alucinaciones:** Nunca inventar códigos de parte, precios ni compatibilidades que no provengan de las herramientas conectadas a PostgreSQL.

---

## 2. Stack Tecnológico y Restricciones de Infraestructura
- **Host:** Ubuntu Server 24.04 (CPU-only por el momento).
- **Orquestación:** Docker Engine + Docker Compose (todo servicio debe estar contenerizado y aislado en redes internas).
- **Base de datos y RAG:** PostgreSQL con extensión **`pgvector`** (tanto para datos relacionales de catálogo/inventario como para búsqueda semántica de diagnósticos).
- **Motor de Inferencia (CPU):** `llama.cpp` (`ghcr.io/ggml-org/llama.cpp:server`) sirviendo modelos cuantizados `.gguf` (`Q4_K_M`) con soporte de *tool calling* (`--jinja`), escuchando únicamente en `127.0.0.1:8000` dentro de la red interna Docker.
- **Capa API / Gateway:** FastAPI (Python 3.12) o Express (Node.js) con autenticación por API Key, *rate limiting*, gestión de estado de conversación en PostgreSQL y bucle de *tool calling*, expuesto detrás de **Nginx + TLS**.
- **Pipelines Batch (Scraping y CRM):** Contenedor independiente ejecutado bajo demanda o por cron en horas de baja carga (madrugada) para no competir por CPU/RAM con `llama.cpp`.

---

## 3. Arquitectura de Datos (PostgreSQL + pgvector)
Mantener estricta separación entre el **Catálogo Maestro Universal** y el **Inventario por Tienda (`tenant_id`)**:
- `vehicles`: `id`, `marca`, `modelo`, `variante_local`, `anio_inicio`, `anio_fin`, `motor_litros`, `codigo_motor`, `combustible`, `transmision`. Incluye datos base de NHTSA vPIC + variantes locales (Hilux Kavak/Merú, Aveo, Optra, Fiesta Power/Move, Logan, Orinoco, etc.).
- `master_parts`: `id`, `categoria`, `subcategoria`, `nombre_estandar`, `posicion`, `oem_principal`, `atributos_tecnicos` (`JSONB`).
- `part_equivalences`: `id`, `master_part_id`, `fabricante`, `codigo_parte_raw`, `codigo_parte_normalizado` (sin espacios ni guiones, en mayúsculas).
- `part_fitment`: `id`, `master_part_id`, `vehicle_id`, `anio_desde`, `anio_hasta`, `notas`, `nivel_confianza` (`catalogo_oficial` | `verificado_venta` | `scrapeado_pendiente` | `inferido`).
- `store_inventory`: `id`, `tenant_id`, `master_part_id`, `sku_tienda`, `descripcion_tienda`, `marca_vendida`, `precio`, `stock`.
- `diagnostic_knowledge`: `id`, `vehiculo_tag`, `sintoma`, `causa_confirmada`, `pieza_relacionada`, `notas_taller`, `fuente` (`foro` | `crm_chat` | `manual`), `embedding` (`vector`).
- `conversation_sessions`: `id`, `tenant_id`, `channel`, `external_chat_id`, `active_vehicle_id`, `vehicle_context` (`JSONB`), `updated_at`.

---

## 4. Fuentes de Datos, Scraping y Chats del CRM
1. **Catálogos base:** Descarga/API de NHTSA vPIC para vehículos y extracción estructurada (PDF/tablas) de fabricantes *aftermarket* (Wix, Mann, NGK, Denso, Bosch, Fras-le, TRW, Monroe, Gates, SKF).
2. **Historial de conversaciones del CRM:**
   - **Anonimización obligatoria (PII Scrubbing):** Eliminar o enmascarar teléfonos, cédulas/RIF, correos, direcciones, placas y datos bancarios antes de guardar o procesar.
   - Extraer hilos resueltos para generar ejemplos multi-turno con `tool_calls` en `data/train.jsonl` y registrar pares confirmados en `part_fitment` (`verificado_venta`).
3. **Web Scraping (Tiendas y Foros):**
   - **Tiendas/Catálogos web:** Usar Playwright/Scrapy con *rate limiting* y rotación de User-Agent; normalizar títulos/códigos e insertar candidatos en `part_fitment` como `scrapeado_pendiente` (nunca confiar ciegamente en títulos spam de marketplaces).
   - **Foros automotrices:** Extraer hilos con soluciones confirmadas, resumirlos en fichas JSON (`vehiculo`, `sintoma`, `causa_confirmada`, `pieza_relacionada`, `notas_taller`) e indexarlos en `diagnostic_knowledge` (`pgvector`).

---

## 5. Herramientas (*Tools*) del Agente Conversacional
El LLM interactúa con el backend exclusivamente mediante estas funciones:
- `identificar_vehiculo(marca, modelo, anio, motor, variante)`
- `buscar_compatibilidad(vehicle_id, pieza_query, posicion)`
- `buscar_equivalencias(codigo_parte)`
- `consultar_inventario_tienda(tenant_id, master_part_id)`
- `diagnostico_sintoma(sintoma_query, vehiculo_info)`

Reglas del agente en chat:
- Mensajes breves y directos adaptados a WhatsApp e Instagram.
- Pedir datos faltantes (año, motor/cilindrada, transmisión o foto de la pieza/etiqueta) antes de asegurar compatibilidad.
- Escalar a asesor humano cuando haya riesgo crítico de seguridad (frenos, dirección, suspensión interna) o ambigüedad por número de chasis/VIN.

---

## 6. Convenciones de Código y Operación para OpenCode
- **Estructura del proyecto:**
  - `db/migrations/`: SQL puro numerado (`001_init.sql`, `002_pgvector.sql`, etc.).
  - `inference/`: `docker-compose.yml` y carpeta `models/` (ignorada en git para archivos `.gguf`).
  - `gateway-api/`: API REST, cliente OpenAI apuntando a `llama-server`, ejecutores de *tools* y tests.
  - `pipelines/`: Scripts de scraping, anonimización de CRM, generación de `train.jsonl` y embeddings.
  - `nginx/`: Configuración de reverse proxy y TLS.
- **Reglas estrictas:**
  - Nunca hardcodear credenciales, API keys ni strings de conexión; usar `.env` y `.env.example`.
  - No correr pipelines pesados de scraping en paralelo con cargas altas de inferencia; definir `mem_limit` y `cpus` en todos los servicios de `docker-compose.yml`.
  - Antes de dar por terminada una tarea que modifique SQL, API o Docker, validar sintaxis y ejecutar pruebas locales o en el contenedor correspondiente.