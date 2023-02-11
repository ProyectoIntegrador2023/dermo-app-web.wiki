## GitFlow base

### Repositorio
---

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
|dermo-app-web |https://github.com/ProyectoIntegrador2023/dermo-app-web| Contiene código fuente de la aplicación Dermo App |

  
### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, se realiza al finalizar cada sprint con los incrementos de valor, se pueden subir pequeñas mejoras de estabilización y correcciones de merge. |
|Develop   | En esta rama se integran los cambios desarrollados en cada feature. |
|Feature   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |
| HotFix | Rama para solucionar errores críticos encontrados en la rama principal. |

### Flujo
---

![](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo31/blob/main/Assets/git-flow.png)
  
### Acuerdos
---

|Acción   |Quién   |Cuándo   |Dónde   |
|---|---|---|---|
|Implementación Historia de Usuario  |Milena Castillo|Al iniciar una implementación |Debe crear una rama de tipo Feature y nombrarla con el siguiente prefijo <br> << Feature-NombreHistoria >>  |
|Merge a Develop| Cualquier Integrante | Al completar una implementación y realizar la revisión por pares. | Debe realizar el merge a develop una vez se termina la implementación. | 
| Preparar Incremento | Milena Castillo | Cuando se cierre el sprint y este listo para revisión de incremento | Debe salir una nueva rama release de Develop y contener el último commit realizado sobre este. |
| Agregar Incremento de producto | Integrante seleccionado en reunión | Cuando se confirme que el incremento de la rama release esta listo para integrarse con la rama principal y fue validado por el equipo | Se debe realizar merge a Develop y Main |
| Corrección de Errores | Cualquier Integrante | Cuando se encuentre un error importante a corregir en la rama principal | Merge a realizar en main y develop|
| Corrección de errores | Cualquier Integrante | Cuando se detecten mejoras importantes a agregar en el sistema | Se debe crear una rama Hotfix a partir de main y realizar el cambio en esta, solamente subir a develop cuando el cambio sea validado en pull request. |
