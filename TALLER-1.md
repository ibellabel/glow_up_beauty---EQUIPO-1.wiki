## Modelo: Creacion de ordenes 

**Problema:** La creacion de una orden implicada para validar el stock de cada producto, calcular el total, repartir la comision a la marca y procesar el pago y esto esta mezclado directamente en la vista de django 

**Solucion:* 
- **Service layer:** se creo el 'ordenservice' en la carpeta de core/services.py para orquestar todo el flujo de creacion de una orden. Este es el conecta todo, llama al builder para crear la orden y a la factory para obterner el notificador
- **Builder:** 'ordenBuilder' en la capeta de core/domain/orden_builder.py construye el objeto 'orden' paso a paso mediante Fluent Interface, validando que el usuario exista y haya stock disponible de cada producto antes de guardar.Aca se contruye la orden paso a paso, validando que el usuario exista y haya stock disponible antes de guardar.
- **Factory:** 'notificadorfactory' en la carpeta de core/infra/notificador_factory.py decide en tiempo de ejecucion si se debe enviar una notificacion real (email) o una simulada en consola, segun la variable de entorno. Este decide a quien le envia una notificacion real o simulada, segun la variables de entorno ENV_TYPE
'env_TYPE' (real vs dev)

## Snippet clave
```python
orden = (
    OrdenBuilder()
    .para_usuario(usuario)
    .con_productos(productos)
    .build()
)

orden.calcularTotal()
orden.repartirComisionMarca()
orden.procesarPago()
```
## Justificacion de la decisiones de diseño
- **Builder**, porque 'orden' es un objeto con multiples pasos de construccion y validacion (usuario valido, stock disponible) que no deben quedar sueltas en la vista ni en el modelo directamente.
- **Factory**, porque el sistema de notificacion es una dependencia externa que puede cambiar la implementacion (mock en desarrollo, servicio real en produccion) sin tocar el codigo del 'OrdenService'.
- **Service Layer**, para cumplir con el principio de responsabilidad unica (SRP DE SOLID): La vista solo recibe el request, el servicio orquesta la logica de negocio, y el builder/factory se encargan de la construccion de objetivos

## Como interactuan 
La vista recibe la peticion -> llama al service -> el service usa el builder para crear la orden -> el service usa la factory para obtener el notificador
-> se notifica que la orden fue creada 

## Diagrama
<img width="300" height="600" alt="Diagrama TALLER 1" src="https://github.com/user-attachments/assets/db11c9bf-acd1-4145-ab5e-3f3c4012a36f" />


