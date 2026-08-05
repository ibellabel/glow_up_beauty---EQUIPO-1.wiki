## Modelo: Creacion de ordenes 

**Problema:** La creacion de una orden implicada para validar el stock de cada producto, calcular el total, repartir la comision a la marca y procesar el pago y esto esta mezclado directamente en la vista de django 

**Solucion:* 
- **Service layer:** se creo el 'ordenservice' en la carpeta de core/services.py para orquestar todo el flujo de creacion de una orden. 
- **Builder:** 'ordenBuilder' en la capeta de core/domain/orden_builder.py construye el objeto 'orden' paso a paso mediante Fluent Interface, validando que el usuario exista y haya stock disponible de cada producto antes de guardar.
- **Factory:** 'notificadorfactory' en la carpeta de core/infra/notificador_factory.py decide en tiempo de ejecucion si se debe enviar una notificacion real (email) o una simulada en consola, segun la variable de entorno 
'env_TYPE' (real vs dev)
