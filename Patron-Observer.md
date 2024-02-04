# Patron Observer

Observer es un patrón de diseño de comportamiento que te permite definir un mecanismo de suscripción para notificar a varios objetos sobre cualquier evento que le suceda al objeto que están observando.

El patrón Observer trabaja con dos tipos de actores: por un lado, el sujeto, es decir, el objeto cuyo estado quiere vigilarse a largo plazo. Por otro lado, están los objetos observadores, que han de ser informados de cualquier cambio en el sujeto.

## **Ventajas del patrón Observer:**
* Alto grado de independencia: El sujeto y los observadores no dependen directamente uno del otro.
* Interacción indirecta: La comunicación se realiza a través de la interfaz de los observadores.
*Actualizaciones automáticas: Los observadores reciben notificaciones automáticas cuando el sujeto cambia.
*Evita solicitudes innecesarias: Los observadores solo se actualizan cuando hay cambios relevantes.
## Desventajas del patrón Observer:
* Actualizaciones irrelevantes: Los observadores pueden recibir notificaciones que no les interesan.
* Ineficiencia con muchos observadores: Notificar a muchos observadores puede consumir recursos.
* Falta de transparencia: El código del sujeto no revela qué observadores están siendo informados.


