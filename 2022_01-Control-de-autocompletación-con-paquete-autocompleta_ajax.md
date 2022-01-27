
En aplicaciones que usen `cor1440_gen` ahora debe:
1. Actualizar a `cor1440_gen` 2.0a1
2. Agregar paquete para campos de autocompletación con `yarn add https://gitlab.com/pasosdeJesus/autocompleta_ajax.git`
3. El evento `turbo:load` se podría ejecutar varias veces por eso no se recomienda para inicialización, mover inicializaciones a `app/javascript/application`.    En el caso de inicializaciones manejadas por sprockets dejar en `app/assets/javascripts/recursos_sprockets.js` las inclusiones de `sip/motor` y de otros motores, pero mover las inicializaciones a  `app/javascript/application.js` en la sección que se ejecuta después de la carga de los recursos sprockets