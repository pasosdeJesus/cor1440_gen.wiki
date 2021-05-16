Con distribución gratuita de dashboardkit 1.0.0, se genera directorio `dist` con los ejemplos de Dashboardkit incluidos en `src` con:
```
cd 
yarn install
yarn global add gulp
gulp build sass build-js build-html imgmin
```

Las reglas de la generación se especifican en `gulpfile.js`.

En una aplicación rails, `dist` es como `public` y `src` sería: (1) `app/assets` para lo que se maneje con sprockets (preferencialmente HTML y CSS), `app/javascript` (i.e `app/javascript/packs/application.js`) y `node_modules` (i.e `packages.json`)  para lo que se maneje con webkit (preferencialmente Javascript y Javascript con módulos), (3) en algunos casos con sprockets podrían copiarse algunos archivos de `node_modules`. 

Se propone transformar lo que se desee de las 6 reglas en la rama `dk` de `cor1440`

* bootstrap-5 por yarn remplazando 4.3.1.  Requiere paquete `@popper/core`. Se importa como módulo con webpack. En rama `bs5` de sip se hacen modificaciones requeridas para menú en barra de navegación.  
* CSS y sass. Se copian los archivos CSS que no requieren SASS en `public/assets-dk` y se enlazan desde `public/cor1440` (pensando que se enlacen desde otros puntos de montaje cuando se el caso). En DK1 el scss principal está en `src/scss/style.scss` que incluye otros sccs de las rutas `src/css/settings` y `src/css/themes` para generar `src/css/style.css`.  Para manejarlo con sprockets se copia `src/scss` en `app/assets/stylesheets/dk1/` y se ajusta el scss (incluyendo lo que requiere de bootsrap) y se agrega en maqueta principal `app/vies/layouts/sip/application.html.erb` (basado en el de sip).  Con este cambio ya se ve así:





