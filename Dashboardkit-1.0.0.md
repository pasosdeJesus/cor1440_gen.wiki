Dashboardkit 1.0.0 es una plantilla de ejemplo con Bootstrap 5. Ver <dahsboardkit.io>.

Tiene una parte gratuita y una parte pro con licenciamiento de costo incremental según posibilidades.
Dado que la versión pro tiene un licenciamiento que sólo permitiría usao en SaaS con un costo bastante elevado, emplearemos la versión gratuita.


Tras decargar versión gratuita, se genera directorio `dist` con los ejemplos de Dashboardkit incluidos en `src` con:
```
cd 
yarn install
yarn global add gulp
gulp build sass build-js build-html imgmin
```

Las reglas de la generación se especifican en `gulpfile.js`.

Esas 6 reglas permiten generar el ejemplo de dashboardkit que ilustra sus posibilidades.  Según lo que se desee incorporar en cor1440 puede tomarse de estas reglas y de los paquetes que se ven en `package.json`:


* En una aplicación rails, `dist` es como `public` y `src` sería: (1) `app/assets` para lo que se maneje con sprockets (preferencialmente HTML y CSS), `app/javascript` (i.e `app/javascript/packs/application.js`) y `node_modules` (i.e `packages.json`)  para lo que se maneje con webkit (preferencialmente Javascript y Javascript con módulos), (3) en algunos casos con sprockets podrían copiarse algunos archivos de `node_modules`. 

* bootstrap-5 por yarn remplazando 4.3.1.  Requiere paquete `@popper/core`. Se importa como módulo con webpack. En rama `bs5` de sip se hacen modificaciones requeridas para menú en barra de navegación.  

