
Con distribución gratuita de dashboardkit 1.0.0, se genera directorio `dist` con los ejemplos de Dashboardkit incluidos en `src` con:
```
cd 
yarn install
yarn global add gulp
gulp build sass build-js build-html imgmin
```

Las reglas de la generación se especifican en `gulpfile.js`.

En una aplicación rails, `dist` es como `public` y `src` sería: (1) `app/assets` para lo que se maneje con sprockets (preferencialmente HTML y CSS), `app/javascript` (i.e `app/javascript/packs/application.js`) y `node_modules` (i.e `packages.json`)  para lo que se maneje con webkit (preferencialmente Javascript y Javascript con módulos), (3) en algunos casos con sprockets podrían copiarse algunos archivos de `node_modules`. 

Se propone transformar las 6 reglas en la rama dk de cor1440, usando sprockets

* bootstrap-5 por yarn remplazando 4.3.1.  Requiere paquete `@popper/core`. Se importa como módulo con webpack. En rama bs5 de sip se hacen modificaciones requeridas por ejemplo para: menú en barra de navegación.  
* 



build:


