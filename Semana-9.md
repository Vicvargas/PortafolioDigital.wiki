**Martes 17/09/19**

## **Observer**

El sujeto concreto notifica a sus observadores cuando un cambio ocurre que podría hacer que el estado de sus observers sea inconsistente al suyo.

### Aplica cuando: 

El cambio en un objeto requiere cambiar a otros objetos (no sé cuales son). Cuando hay objetos que dependen entre sí o cuando muchos dependen de uno.

### Consecuencias:

* Desacopla el sujeto del Observer.

* Permite comunicación masiva.

* Es complicado para los Observers saber qué cambió.

## **Cadena de responsabilidad**

Cuando un cliente envía una solicitud ésta se propaga a través de una cadena hasta que un objeto tome la responsabilidad de manejarla.

### Aplica cuando: 

Más de un objeto puede atender una solocitud.

### Consecuencias: 

* Libera a un objeto de saber cuál objeto está manejando una solicitud. (Reduce el acoplamiento).

* Permite flexibilidad en asignación de responsabilidades. Existe la posibilidad de que una solicitud no sea atendida pues no se especifica quién la debía atender.

## ¿Cómo seleccionar un patrón de diseño?

Preguntarnos qué queremos resolver. ¿Hay acoplamiento? Pensar en lo que podría cambiar después de forma que no tenga que cambiar el diseño.


# **Calidad del Software (Software Product Quality)**

Nos referimos a dos cosas: 

Calidad en el proceso.

Calidad en el producto.

* QA 
* QC
* Testing

## **QA: Quality Assurance**

Es un conjunto de actividades diseñadas para asegurar que el desarrollo y mantenimiento es adecuado y garantiza que un sistema cumpla con sus objetivos.

## **QC: Quality Control**

Actividades diseñadas para evaluar un producto en desarrollo.

## **Testing**

Una de las actividades de QC. Es el proceso de ejecutar el sistema con el objetivo de encontrar defectos.

## **Auditoría**

Evaluación del proceso con el cual se está llevando a cabo el producto.

## **¿Qué es calidad?**

ISO la define como el grado con el cual un conjunto de características cumplen con requisitos.

Functional requirements: Algo que deba realizar el producto.

Non-functional requirements: Describir cómo deben funcionar las funcionalidades. (Atributos de calidad)

**ISO/IEC 9126-I Software Quality**

Generally accepted software quality standard

![](https://cdn.softwaretestinghelp.com/wp-content/qa/uploads/2018/11/what-is-SQA-2.jpg)

**Se divide en: **

* Modelo de calidad

* Métricas internas

* Métricas externas

**Calidad en el uso de métricas**

Enfocado en el producto y no en el proceso pero no significa que no sea importante para QA.

El modelo define atributos internos y externos.

**Internos:** Estructua del software arquitectura código atributos estáticos.

**Externos:** Cómo se comporta el software ante ciertas circunstancias.


**External and internal: Categorías**

Functionality Reliability Usability Efficiency Maintainability Portability

![](https://hackernoon.com/hn-images/0*okq3czjTQIdd9GpB.)


