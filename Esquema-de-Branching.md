![V 3 0 Mobile](https://github.com/user-attachments/assets/e7d563d0-417d-4eca-a2c0-236f691d8fb3)

Este esquema muestra un flujo de trabajo de control de versiones utilizando un enfoque de branching basado en sprints y ramas individuales de desarrollo.

MAIN (V 3.0):
Representa la rama principal del proyecto (main), donde se mantienen las versiones estables y listas para producción. Al principio del diagrama, se puede ver la versión V 3.0.

DEVELOP (Desarrollo):
Hay una rama de desarrollo principal (develop) que se ramifica desde main. Esta rama es donde se integran las características en desarrollo antes de fusionarse nuevamente en main para ser liberadas en producción.
En el esquema, se ve la rama develop ramificándose en dos ocasiones, correspondiente a diferentes sprints.

SPRINT 1 y SPRINT 2:
Cada sprint tiene su propio conjunto de ramas individuales que representan diferentes tareas o características en desarrollo durante el sprint. Estas ramas se crean desde la rama develop.
Durante el Sprint 1, se crean varias ramas individuales (representadas en amarillo), y se integran progresivamente en la rama develop para luego marcarse como versión V 3.1.
Durante el Sprint 2, el proceso se repite, pero esta vez con ramas en verde, que también se integran en la rama develop, generando la versión V 3.2.

Ramas Individuales:
Cada desarrollador trabaja en su propia rama individual, la cual se crea desde develop. Al finalizar el desarrollo de las tareas o características asignadas, estas ramas se fusionan nuevamente en develop.

Marcado de Versiones:
Después de cada sprint, se marca una versión en la rama develop. Por ejemplo, tras el primer sprint, se marca V 3.1, y tras el segundo sprint, se marca V 3.2.

Release:
Una vez que una versión ha sido suficientemente probada y está lista para liberarse en producción, se fusiona de nuevo en la rama main, lo cual se ve reflejado en el último nodo del diagrama que indica una RELEASE.
