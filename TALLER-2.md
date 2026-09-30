# Migración a Microservicios (Strangler Pattern)

**Proyecto:** Glow Hive (Beauty Commerce) · **Curso:** Arquitectura de Software 2026 · **Taller 02**

**NOTA:** Se cambió el nombre del proyecto porue el nombre era muy extenso, por ende, se cambio por uno mas corto (Glow Hive).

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

Servicio ligero en Flask que expone la lógica de notificaciones mediante una API REST con JSON nativo. No accede a la base de datos del monolito: recibe los datos de la orden en el cuerpo de la petición y responde con JSON.

**Endpoints:**

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/v2/notificaciones/confirmar` | Envía la notificación de confirmación de una orden |
| `GET` | `/api/v2/notificaciones/salud` | *Health check* del servicio |

**`POST /api/v2/notificaciones/confirmar`**

Entrada (JSON):

```json
{
  "orden_id": 1,
  "usuario_nombre": "Isabella",
  "total": 150000
}
```

Respuesta exitosa (`200`):

```json
{
  "status": "enviado",
  "orden_id": 1,
  "canal": "email",
  "timestamp": "2026-09-30T18:00:00.000000"
}
```

> El envío real (SendGrid, Twilio, etc.) está simulado con un `print`; la integración con un proveedor externo queda como trabajo futuro.

**Manejo de errores (resiliencia):** el servicio nunca devuelve HTML ni trazas; siempre responde JSON con la clave `error`.

| Situación | Código | Respuesta |
|---|:---:|---|
| Cuerpo ausente o JSON inválido | 400 | `{"error": "Se requiere un cuerpo JSON válido."}` |
| Faltan `orden_id`, `usuario_nombre` o `total` | 400 | `{"error": "Faltan campos requeridos: orden_id, usuario_nombre, total."}` |
| Error inesperado | 500 | `{"error": "Error interno del servicio de notificaciones"}` |

Se implementa con una excepción propia (`NotificacionError`) y dos *error handlers* globales: uno para errores de validación controlados y otro genérico que evita filtrar detalles internos.

**Código completo (`app.py`):**

```python
from flask import Flask, request, jsonify
from datetime import datetime

app = Flask(__name__)


class NotificacionError(Exception):
    def __init__(self, mensaje, codigo=400):
        self.mensaje = mensaje
        self.codigo = codigo


@app.errorhandler(NotificacionError)
def manejar_error_notificacion(error):
    return jsonify({"error": error.mensaje}), error.codigo


@app.errorhandler(Exception)
def manejar_error_generico(error):
    return jsonify({"error": "Error interno del servicio de notificaciones"}), 500


@app.route("/api/v2/notificaciones/confirmar", methods=["POST"])
def confirmar_orden():
    data = request.get_json(silent=True)

    if not data:
        raise NotificacionError("Se requiere un cuerpo JSON válido.", 400)

    orden_id = data.get("orden_id")
    usuario_nombre = data.get("usuario_nombre")
    total = data.get("total")

    if orden_id is None or not usuario_nombre or total is None:
        raise NotificacionError(
            "Faltan campos requeridos: orden_id, usuario_nombre, total.", 400
        )

    # Aquí iría la integración real (SendGrid, Twilio, etc.)
    print(f"[FLASK] Notificación enviada a {usuario_nombre} — Orden #{orden_id} — Total: ${total}")

    return jsonify({
        "status": "enviado",
        "orden_id": orden_id,
        "canal": "email",
        "timestamp": datetime.utcnow().isoformat(),
    }), 200


@app.route("/api/v2/notificaciones/salud", methods=["GET"])
def salud():
    return jsonify({"status": "ok", "servicio": "notificaciones"}), 200


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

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

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

Cada servicio tiene su propio Dockerfile y sus propias dependencias, por lo que se construyen y despliegan de forma independiente.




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
      - ENV_TYPE=MICROSERVICIO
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

Puntos clave:
- Los tres servicios comparten la red por defecto de Compose y se resuelven por nombre (`django_web`, `flask_notificaciones`).
- `NOTIFICACIONES_SERVICE_URL` evita escribir la URL del microservicio dentro del código de Django (configuración por entorno).
- La base de datos es SQLite (archivo `db.sqlite3` dentro del contenedor de Django), por lo que no hay un servicio de base de datos aparte. Flask no la usa.
- `ENV_TYPE=MICROSERVICIO` activa el HTTPNotificador en la fábrica."

### 4.4 Orquestación del tráfico (Nginx)

```nginx
events {}

http {
    server {
        listen 80;

        # Monolito Django (todo lo existente)
        location / {
            proxy_pass http://django_web:8000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        # Microservicio estrangulado: notificaciones
        location /api/v2/notificaciones/ {
            proxy_pass http://flask_notificaciones:5000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

Nginx elige el `location` con el prefijo más largo que coincida, así que `/api/v2/notificaciones/` va a Flask y todo lo demás cae en `location /`, hacia Django.

**Tabla de enrutamiento:**

| Ruta | Destino | Ejemplo |
|---|---|---|
| `/` | Django | página de inicio |
| `/api/productos/`, `/api/categorias/`, `/api/resenas/`, `/api/direcciones/` | Django | catálogo y datos |
| `/api/ordenes/crear/` | Django | `CrearOrdenView` |
| `/admin/`, `/status/` | Django | administración |
| **`/api/v2/notificaciones/`** | **Flask** | microservicio |


### 4.5 Cómo se logró la separación técnica

1. Se identificó el módulo con menor acoplamiento a la base de datos: las notificaciones.
2. Se creó `notificaciones_service/` como proyecto independiente, con su propio `app.py`, `requirements.txt` y `Dockerfile`.
3. La comunicación es únicamente **HTTP + JSON**. Flask no importa código de Django ni lee sus tablas.
4. **Punto de integración (inyección de dependencias + Factory):** `OrdenService` no conoce cómo se envían las notificaciones; recibe un notificador que crea `NotificadorFactory` en `core/infra/notificador_factory.py` y solo invoca `enviar_confirmacion(orden)`. Gracias a esa abstracción, el estrangulamiento se hizo **sin modificar la lógica de creación de órdenes**: se agregó `HTTPNotificador`, que implementa la misma interfaz y hace un `POST` a `/api/v2/notificaciones/confirmar` con `orden_id`, `usuario_nombre` y `total`.
5. **Selección por entorno:** la fábrica elige la implementación según la variable `ENV_TYPE`:

   | `ENV_TYPE` | Notificador | Uso |
   |---|---|---|
   | `MICROSERVICIO` | `HTTPNotificador` (llama a Flask) | Docker Compose |
   | `REAL` | `EmailNotificador` | Producción sin microservicio |
   | otro / sin definir | `ConsolaNotificador` | Desarrollo local |

   En `docker-compose.yml` el contenedor de Django define `ENV_TYPE=MICROSERVICIO` y `NOTIFICACIONES_SERVICE_URL=http://flask_notificaciones:5000`, de modo que la dirección del servicio no está escrita en el código.
6. **Resiliencia:** la llamada usa *timeout* de 5 segundos y captura `requests.RequestException`. Como la notificación es el último paso, después de procesar el pago y confirmar la orden, una caída de Flask queda registrada pero no cancela la compra.
7. Nginx enruta por prefijo de URL: `/api/v2/notificaciones/` va a Flask y todo lo demás a Django, por lo que las rutas existentes no cambiaron.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant N as Nginx
    participant D as Django (CrearOrdenView)
    participant S as OrdenService
    participant H as HTTPNotificador
    participant F as Flask (notificaciones)

    C->>N: POST /api/ordenes/crear/
    N->>D: proxy
    D->>S: crear_orden()
    S->>S: build, total, comisiones, pago, CONFIRMADA
    S->>H: enviar_confirmacion(orden)
    H->>F: POST /api/v2/notificaciones/confirmar
    F-->>H: 200 {"status":"enviado"}
    S-->>D: orden
    D-->>C: 201 Created
```


### 4.6 Cómo probarlo

```bash
docker compose up --build
```

**1. Ruta legacy (Django)**, para comprobar que el monolito sigue intacto:

```bash
curl http://localhost/api/productos/
```

**2. Health check del microservicio (Flask), a través de Nginx:**

```bash
curl http://localhost/api/v2/notificaciones/salud
# {"servicio":"notificaciones","status":"ok"}
```

**3. Notificación exitosa (200):**

```bash
curl -X POST http://localhost/api/v2/notificaciones/confirmar \
  -H "Content-Type: application/json" \
  -d '{"orden_id": 1, "usuario_nombre": "Isabella", "total": 150000}'
# {"canal":"email","orden_id":1,"status":"enviado","timestamp":"..."}
```

**4. Error controlado, campos faltantes (400):**

```bash
curl -X POST http://localhost/api/v2/notificaciones/confirmar \
  -H "Content-Type: application/json" \
  -d '{"orden_id": 1}'
# {"error":"Faltan campos requeridos: orden_id, usuario_nombre, total."}
```

**5. Error controlado, sin cuerpo (400):**

```bash
curl -X POST http://localhost/api/v2/notificaciones/confirmar
# {"error":"Se requiere un cuerpo JSON válido."}
```

La misma URL base (`http://localhost`) atiende ambos servicios: Nginx decide el destino según el prefijo de la ruta.

## 5. Impacto esperado en el sistema

| Aspecto | Antes | Después |
|---|---|---|
| Creación de orden | Enviar la notificación ocurre dentro del proceso de Django | La notificación la gestiona un servicio aparte |
| Fallos | Un fallo en notificaciones puede afectar la petición de compra | Se aísla en Flask y Django puede tolerarlo |
| Despliegue | Cualquier cambio exige redesplegar todo | Notificaciones se despliega sola |
| Escalado | Se escala el monolito completo | Se puede escalar solo Flask |
| Complejidad | Un solo contenedor | Tres contenedores y comunicación por red |

**Riesgos y compromisos:**
- Latencia adicional por la llamada HTTP entre servicios.
- Django debe definir *timeouts* y manejar errores al invocar a Flask para no bloquear la compra.
- Más piezas que operar (contenedores, red, variables de entorno).

**Trabajo futuro:** migrar de SQLite a un motor con servidor (PostgreSQL) y evaluar nuevos módulos de bajo acoplamiento.

---


## 6. Prueba integración microservicio

<img width="450" height="500" alt="image" src="https://github.com/user-attachments/assets/8616b76b-1860-4545-b8df-6e658a360f44" />

<img width="450" height="500" alt="image" src="https://github.com/user-attachments/assets/102fc852-5547-4794-872d-82736fe67c90" />

esta en al prueba de la integracion del microservicio en donde primero entramos al admin, luego bajamos hasta tienda en donde nos metimos a productos y usuarios, en donde el usuarios aparecia las personas previamente que ya teniamos creadas para hacer las pruebas y en productos los que teniamos ya creados y sacamos el id de cada uno de ellos.
aca hacemos la prueba de el monolito de django, en su flujo notmal de crear una orden, usamos el microservicio automaticamente, sin que nadie tenga que llamarlo aparte.
en donde se ve la "estrangulacion" de una funcionalidad: la logica sigue viviendo dentro del flujo de django ya que crea una orden sigue siendo un solo proceso desde el punto de vista del usuario, pero por dentro, una pieza especifica de ese proceso (notificar) ahora corre en otro servicio completamente distinto

`usuario_id`: 2 → Camila Torres, la persona que hace la compra
`productos_ids`: [6] → "Base AniK", el producto que está comprando

funciona internamente de la siguente manera 
La petición llegó a Nginx en el puerto 80
Nginx vio que la ruta era `/api/ordenes/crear/` (no `/api/v2/notificaciones/...`), así que la reenvió hacia Django
Django recibió la petición en `CrearOrdenView`, la validó con el `serializer`, y llamó a `OrdenService.crear_orden()`
OrdenService hizo todo su trabajo normal: buscó al usuario y al producto por `ID`, usó OrdenBuilder para construir la orden validando stock, calculó el total con las reglas de negocio, y procesó el pago
Al final de ese flujo, `OrdenService` llama a `self.notificador.enviar_confirmacion(orden)` — y aquí está la parte clave: como configuramos `ENV_TYPE=MICROSERVICIO` en el `docker-compose.yml`, la `NotificadorFactory` decidió usar `HTTPNotificador` en vez del notificador de consola/email locales
`HTTPNotificador` hizo una petición HTTP real hacia `http://flask_notificaciones:5000/api/v2/notificaciones/confirmar` — es decir, saltó de Django hacia el microservicio Flask por su cuenta, sin que nosotros lo llamáramos manualmente
Flask recibió esa petición, la procesó, y devolvió una respuesta exitosa.

- *Creación de la orden*

<img width="846" height="299" alt="image" src="https://github.com/user-attachments/assets/b5a30ac1-8f62-4f00-b751-91405a81dc62" />

- *Vista de creación de orden en el flask*

<img width="1354" height="262" alt="image" src="https://github.com/user-attachments/assets/a1979385-6283-4605-b661-205df4ad0314" />









