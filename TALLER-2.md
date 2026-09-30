# Migración a Microservicios (Strangler Pattern)

**Proyecto:** Glow Up Beauty (Beauty Commerce) · **Curso:** Arquitectura de Software 2026 · **Taller 02**
**Módulo estrangulado:** Notificaciones (Django → Flask)

---

## 1. Contexto

Beauty Commerce es un e-commerce de productos de belleza construido como **monolito en Django + Django REST Framework**, con dos apps de dominio:

- `core`: lógica de negocio (Service Layer, serializers, excepciones de dominio, creación de órdenes).
- `tienda`: catálogo, reseñas, direcciones y vistas web.

La arquitectura interna del monolito ya separa capas (vistas delgadas → `Service Layer` → modelos con persistencia pura), lo que facilita **extraer una funcionalidad sin reescribir el resto**. Aplicamos el **Patrón del Estrangulador**: el monolito sigue funcionando y una sola funcionalidad pasa a un microservicio independiente en Flask, con Nginx decidiendo a dónde va cada petición.

---

## 2. Matriz de decisión

Se evaluaron los módulos del proyecto según los tres criterios del taller. Escala de **1 a 5, donde 5 = más conveniente extraer**. En acoplamiento, 5 significa *poco acoplado* (fácil de separar).

| Módulo | Frecuencia de cambio | Consumo de recursos | Acoplamiento con la BD | **Total** | Decisión |
|---|:---:|:---:|:---:|:---:|---|
| Catálogo (`Producto`, `Categoria`, `Marca`) | 3 | 1 | 1 | 5 | Mantener en Django |
| Reseñas (`Resena`) | 2 | 1 | 2 | 5 | Mantener en Django |
| Direcciones de envío (`DireccionEnvio`) | 1 | 1 | 3 | 5 | Mantener en Django |
| Órdenes y pagos (`Orden`, `Pago`) | 4 | 3 | 1 | 8 | Mantener en Django |
| **Notificaciones** | **4** | **4** | **5** | **13** | **Estrangular (Flask)** |

### Detalle de cada evaluación

- **Catálogo:** `Producto` es referenciado por `Orden` (ManyToMany), `Resena` (FK) y depende de `Marca` y `Categoria`. Es el núcleo del modelo de datos; extraerlo obligaría a separar la base de datos. Consumo bajo (lecturas simples).
- **Reseñas:** cambia poco. Tiene FK a `Usuario` y `Producto` y una restricción `unique_together`, por lo que está ligada a dos tablas centrales.
- **Direcciones de envío:** módulo simple y estable; solo depende de `Usuario`, pero no aporta beneficio al separarse (poca carga, casi no cambia).
- **Órdenes y pagos:** es el módulo más crítico. `Orden` se relaciona con `Usuario`, `Producto` (M2M) y `Pago` (OneToOne), y `OrdenService` valida stock y calcula totales. Es el más acoplado: extraerlo es de alto riesgo para un solo taller.
- **Notificaciones:** no depende de ninguna tabla del monolito. Solo necesita un mensaje JSON (por ejemplo, id de la orden, usuario y total). Su lógica cambia con frecuencia (plantillas, canales, textos) y es trabajo de I/O externo (correo/mensajería), que dentro de Django bloquea la petición de creación de la orden.

### Justificación de la elección

1. **Bajo acoplamiento (5/5):** es el único módulo que se puede mover sin tocar el esquema de la base de datos. Es el principio clave del Strangler: extraer por los bordes.
2. **Aislamiento de fallas:** si el servicio de notificaciones se cae o se demora, no debe impedir que un cliente compre. Al ser un servicio aparte, la creación de la orden en Django puede tolerar el fallo.
3. **Despliegue independiente:** los mensajes y canales cambian más seguido que el catálogo o las órdenes; un cambio ya no exige redesplegar el monolito.
4. **Escalabilidad selectiva:** se puede escalar únicamente el contenedor de Flask en picos de compras.

---

## 3. Arquitectura

### Antes

```mermaid
flowchart LR
    U[Cliente] --> D[Django :8000<br/>core + tienda]
    D --> DB[(SQLite)]
```

### Después (Strangler Pattern)

```mermaid
flowchart LR
    U[Cliente / Navegador] --> N[Nginx :80]
    N -->|"  (rutas existentes)"| D[Django + DRF<br/>django_web :8000]
    N -->|"/api/v2/notificaciones/"| F[Flask<br/>flask_notificaciones :5000]
    D --> DB[(SQLite)]
    D -. "HTTP/JSON<br/>NOTIFICACIONES_SERVICE_URL" .-> F
```

Nginx es el único punto de entrada. Todo lo que ya existía sigue llegando a Django; solo la ruta `/api/v2/notificaciones/` se enruta a Flask. Además, Django puede invocar a Flask internamente por la red de Docker usando la variable `NOTIFICACIONES_SERVICE_URL`.

---

## 4. Solución técnica

### 4.1 Estructura del repositorio

```
glow_up_beauty---EQUIPO-1/
├── beautycommerce/          # configuración Django
├── core/                    # servicios, dominio, serializers
├── tienda/                  # catálogo, reseñas, direcciones
├── notificaciones_service/  # NUEVO: microservicio Flask
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── Dockerfile               # imagen de Django
├── docker-compose.yml
├── nginx.conf
└── requirements.txt
```

### 4.2 Microservicio Flask (`notificaciones_service/`)

Servicio ligero que expone la lógica de notificaciones mediante una API REST con JSON nativo, sin acceso a la base de datos del monolito.





Manejo de errores (resiliencia): el servicio responde siempre con JSON estructurado.

| Situación | Código | Ejemplo de respuesta |
|---|:---:|---|
| Cuerpo ausente o campos faltantes | 400 | `{"error": "bad_request", "message": "..."}` |
| Ruta inexistente | 404 | `{"error": "not_found", "message": "..."}` |
| Fallo interno | 500 | `{"error": "internal_error", "message": "..."}` |






### 4.3 Contenedorización (Docker)

**Dockerfile de Django** (raíz del repo):

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
```

**Dockerfile independiente de Flask** (`notificaciones_service/Dockerfile`):





**docker-compose.yml:**

```yaml
version: "3.9"

services:
  django_web:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    volumes:
      - .:/app
    environment:
      - NOTIFICACIONES_SERVICE_URL=http://flask_notificaciones:5000
    depends_on:
      - flask_notificaciones

  flask_notificaciones:
    build:
      context: ./notificaciones_service
      dockerfile: Dockerfile
    ports:
      - "5000:5000"

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - django_web
      - flask_notificaciones
```
