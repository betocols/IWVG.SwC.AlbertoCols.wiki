Por favor tomar en cuenta todas las convenciones descritas en este página al momento de su desarrollo:

# Creación de Ramas
## Formato de la rama y del mensaje de los commits a realizar
* Las ramas deberán crearse con el nombre de la ampliación a la que estén asociadas.

>Ejemplo
- Nombre de la ampliación: _AMP-001_
- Nombre de la rama: _AMP-001_

* Cada vez que realice un commit el mensaje debe estar escrito en presente imperativo (dependiendo de lo que se realizó en el mismo). Por favor siga este formato para describir el mismo:

> *[_Nombre de la rama_]: _Descripción del commit_*


>Ejemplo:
- Nombre de la rama: _AMP-001_
- Mensaje del commit: _[AMP-001]: creación del método distanciaEntreDosPuntos_

## Pasos a seguir
Cada ampliación debe ser desarrollada en una rama independiente creada desde la rama _develop_:

- Pasar a la rama _develop_ y actualizarla.
- Crear la rama desde la rama _develop_.
- Realizar la implementación necesaria.
- Volver a la rama _develop_ y actualizarla puesto que pueden haber cambios en el servidor.
- Mezclar la rama _develop_ a la rama creada chequeando la opción de "Creación de mensaje de commit" para que quede registrado el commit de la mezcla.

**Nota** En caso de haber conflictos, ponerse en contacto con el responsable del código con el que se entró en conflictos para resolverlos.
- Mezclar la rama creada a la rama _develop_.
- Hacer _push_ de la rama _develop_ y de la rama creada.