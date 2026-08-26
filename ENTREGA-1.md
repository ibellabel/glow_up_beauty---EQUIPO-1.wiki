# GLOW UP BEAUTY 
-------------------------------
Es una aplicacion de comercio electronico para productos de belleza en donde ofrecemos la facilidad al comprador de tener reseñas de influencers de confianza y asesoramiento sobre el producto y cuales son las especificaciones de esa persona. Esta construida en Django + DRF, organizada en capas (presentacion -> servicio -> dominio -> persistencia) para separar responsabilidades y facilitar el testin y el mantenimiento a futuro.

incluye:
- gestion de productos
- gestion de categorias
- usuarios
- reseñas
- direcciones de envio
- creacion de ordenes
- registro y procesamiento de pagos
- notificaciones de confirmacion

## Estructura de las carpetas
 beautycommerce/   # Configuración global del proyecto Django (settings, urls, wsgi/asgi)
core/              # Capa de aplicación y dominio, independiente de un solo modelo de Django
├── domain/        # Reglas de negocio puras + Builder (OrdenBuilder) + excepciones de dominio
├── infra/         # Colaboradores de infraestructura/externos (NotificadorFactory, PasarelaPago)
├── services.py    # Service Layer: orquesta cada caso de uso (OrdenService, ProductoService,
│                  # CategoriaService, ResenaService, DireccionEnvioService)
├── serializers.py # Serializers DRF (entrada/salida de la API)
└── views.py       # APIViews: SOLO reciben el request y traducen excepciones a HTTP
tienda/            # App de Django "clásica": Models (persistencia), admin y endpoints simples de catálogo


### configuracion genertal del proyecto 

- tienda/ solo tiene models + endpoints de solo lectura. Es la capa de persistencia. Deliberadamente no tiene logica de negocio, cumple con el requisito.
- core/domain/ contiene las reglas del negocio en donde se hace el calculo de totales, comisiones, validacion de stock como funciones puras y el builder de orden. El dominio no depende de Django REST framework ni de HTTP, por lo que se pueda testear sin levantar un servidor.
- core/infra/ aisla las dependencias externas en donde se hace el envio de notificaciones, paso de pago. Aqui esta el Factory, que decide en tiempo de ejecucion que implementacion usar sin que el resto del sistema sepa. pasarelaPago procesa el pago y persiste el registro pago sin que el service conozca el detalle. 
- core/service.py es el server layer, el unico lugar que pasa un caso de uso completo, cumpliendo el principio de responsabilidad unica. En esta entrega se amplio mas alla de ordenService 
- core/views.py son APIView en donde se valida el shape del request con un serializar, llaman al service y traduce las excepciones de dominio a codigo http, no hay calculos ni acceso directo a modelos aqui.

## Modelo de dominio
<html>
<body>
<!--StartFragment-->

Clase | Responsabilidad
-- | --
Marca | Marca/proveedor de productos, con su % de comisión
Usuario | Cliente del sistema
Categoria | Clasificación de productos (skincare, maquillaje, etc.)
Producto | Ítem vendible, con stock, precio, marca y categoría
Orden | Pedido de un usuario sobre uno o más productos (la entidad más compleja: por eso tiene Builder)
Pago | Registro persistente del resultado de procesar el pago de una Orden
Resena | Calificación (1-5) y comentario de un Usuario sobre un Producto
DireccionEnvio | Dirección de entrega asociada a un Usuario

<!--EndFragment-->
</body>
</html>

----------------------------
## Service-Layer 
En el estado inicial del proyecto se encontro que la separacion por capas estaba parcialmente implicada: ya existian ondenService, OrdenBuilder y NotificadorFactory y la creacion de ordenes ya estaba desacoplada de la vista.  Pero en productos, categorias, reseñas, direcciones todavia se manejaban directamente desde views.py.
ProductoService

Antes, la consulta de productos vivía directamente en ProductoListView (Producto.objects.all() dentro de la vista). Ahora la consulta pertenece al Service, y la vista solo la invoca.

CategoriaService

Mismo caso: CategoriaListView consultaba directamente Categoria.objects.all(). Se movió esa responsabilidad al Service.

ResenaService
Controla:

Listado de reseñas.
Creación de reseñas.

DireccionEnvioService
Controla:

Listado de direcciones.
Creación de direcciones.
 
Antes de views.py las vistas accedian directamente a los modelos y guardaban datos directamente, tenian responsabilidades de persistencia demas de las de presentacion.
Despues las vistas llaman a los services correspondientes. Por ejemplo, la creacion de una reseña o de una direccion pasa por ResenaService y DireccionEnvioService respectivamente, en vez de tocar el modelo directamente.

Antes:   Vista -> Modelo (acceso y persistencia mezclados con presentación)
Después: Vista -> Service -> Modelo

1. recibir una notificacion
2. validar el serializer
3. llamar al service
4. serializar la respuesta
5. devolver el codigo http

se agrego una prueba con un metodo setup() que crea datos de prueba aislados en una base de datos temporal:
- Usuario "Ana".
- Marca "Glow".
- Categoría "Rostro".
- Producto "Crema hidratante" (precio 25.00, stock 5).

Test 1 — Listado de productos y categorías Verifica que ProductoService.listar() devuelve el producto esperado y que CategoriaService.listar() devuelve la categoría esperada.

Test 2 — Creación de reseña Verifica que se pueda crear una reseña mediante ResenaService, y que quede relacionada tanto con el usuario correcto como con el producto correcto.

Test 3 — Creación de dirección Verifica que se pueda crear una dirección mediante DireccionEnvioService, que pertenezca al usuario correcto y que esPrincipal quede en True.

## Diagrama de secuencia 

```mermaid
sequenceDiagram
    actor Cliente
    participant View as CrearOrdenView (APIView)
    participant Ser as CrearOrdenSerializer
    participant Svc as OrdenService
    participant Bld as OrdenBuilder
    participant DB as Base de datos
    participant Pas as PasarelaPago
    participant Fab as NotificadorFactory

    Cliente->>View: POST /api/ordenes/crear/ {usuario_id, productos_ids}
    View->>Ser: validar datos de entrada
    alt datos inválidos
        Ser-->>View: errores
        View-->>Cliente: 400 Bad Request
    end
    View->>Svc: crear_orden(usuario_id, productos_ids)
    Svc->>DB: obtener Usuario / Productos
    alt usuario o producto no existe
        DB-->>Svc: DoesNotExist
        Svc-->>View: UsuarioNoEncontradoError / ProductoNoEncontradoError
        View-->>Cliente: 404 Not Found
    end
    Svc->>Bld: para_usuario().con_productos().build()
    Bld->>Bld: validar_stock() por producto
    alt sin stock
        Bld-->>Svc: StockInsuficienteError
        Svc-->>View: propaga excepción
        View-->>Cliente: 409 Conflict
    end
    Bld->>DB: guardar Orden (PENDIENTE)
    Svc->>Svc: calcular_total_orden() / calcular_comision_marca()
    Svc->>DB: guardar_total()
    Svc->>Pas: procesar(orden)
    Pas->>DB: crear Pago (APROBADO)
    Pas-->>Svc: pago
    Svc->>DB: marcar_como("CONFIRMADA")
    Svc->>Fab: crear() -> Notificador (Email o Consola)
    Fab-->>Svc: notificador
    Svc->>Cliente: enviar_confirmacion(orden)
    Svc-->>View: orden creada (con su pago)
    View-->>Cliente: 201 Created + OrdenSerializer(orden)
```
### API-Gateway 
- contratos estables y versionables toda entrada/salida pasa por serializers DRF. El "contrato" de la API es explícito y desacoplado de los Models de Django — se puede versionar (/api/v1/...) sin tocar el dominio.

- Códigos de estado HTTP semánticos: un Gateway puede enrutar, cachear o aplicar circuit breakers basándose en respuestas HTTP estándar, sin necesitar lógica adicional.

- Stateless por diseño: las APIView no guardan estado en memoria entre requests la informacion de la base de datos, lo cual es requisito para que un Gateway pueda balancear carga entre múltiples instancias del servicio.

- Autenticación centralizable: DRF permite añadir clases de autenticación a nivel de settings.py (DEFAULT_AUTHENTICATION_CLASSES) sin tocar las vistas, que es exactamente el modelo que un Gateway espera cuando delega la validación de tokens aguas arriba y reenvía las peticiones ya autenticadas.

- Separación por dominios: core/ (órdenes y pagos) y tienda/ (catálogo, productos, categorías, reseñas, direcciones) están desacoplados a propósito. Si el sistema crece, cada uno podría convertirse en un microservicio independiente registrado en el Gateway bajo su propia ruta sin reescribir lógica de negocio, porque esta ya vive fuera de las vistas — tanto en OrdenService como en los Services agregados en esta iteracion. 
