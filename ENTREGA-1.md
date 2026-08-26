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