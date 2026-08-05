## Modelo: Creacion de ordenes 

**Problema:** La creacion de una orden implicada para validar el stock de cada producto, calcular el total, repartir la comision a la marca y procesar el pago y esto esta mezclado directamente en la vista de django 

**Solución:**
- **Service layer:** se creo el 'ordenservice' en la carpeta de core/services.py para orquestar todo el flujo de creacion de una orden. 
- **Builder:** 'ordenBuilder' en la capeta de core/domain/orden_builder.py construye el objeto 'orden' paso a paso mediante Fluent Interface, validando que el usuario exista y haya stock disponible de cada producto antes de guardar.
- **Factory:** 'notificadorfactory' en la carpeta de core/infra/notificador_factory.py decide en tiempo de ejecucion si se debe enviar una notificacion real (email) o una simulada en consola, segun la variable de entorno 
'env_TYPE' (real vs dev)


## Diagrama
<img width="1068" height="2106" alt="Diagrama TALLER 1" src="https://github.com/user-attachments/assets/055e2565-b0a0-430d-891e-29dd99d18bf3" />
