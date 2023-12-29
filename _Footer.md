# Manifiesto reactivo

El manifiesto reactivo es un conjunto de principios que definen la programación reactiva. Estos principios son:

Eventual consistencia: Los datos se consideran consistentes cuando todos los observadores ven el mismo valor.
Emisión de datos: Los datos se emiten de forma asíncrona, a medida que están disponibles.
Reacción a los cambios: Los observadores reaccionan a los cambios en los datos emitiendo nuevos datos.
Patrón observador

El patrón observador es un patrón de diseño que permite que un objeto (el sujeto) notifique a otros objetos (los observadores) de los cambios en su estado. El sujeto tiene una lista de observadores y notifica a todos los observadores cuando su estado cambia.

# Ventajas / desventajas

Las ventajas de la programación reactiva incluyen:

Mejor rendimiento: La programación reactiva puede mejorar el rendimiento al evitar que los observadores tengan que consultar constantemente el sujeto para obtener los datos más recientes.
Mayor capacidad de respuesta: La programación reactiva puede mejorar la capacidad de respuesta al notificar a los observadores de los cambios de estado de forma asíncrona.
Las desventajas de la programación reactiva incluyen:

Mayor complejidad: La programación reactiva puede ser más compleja que la programación tradicional.
Mayor consumo de memoria: La programación reactiva puede consumir más memoria que la programación tradicional.