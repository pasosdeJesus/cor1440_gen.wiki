
Generar directorio `dist` con los ejemplos de Dashboardkit a partir de `src` con:
```
cd 
yarn install
yarn global add gulp
gulp build sass build-js build-html imgmin
```

Las reglas de la generación se especifican en `gulpfile.js`.

En una aplicación rails, si se usa sprockets `dist` será como `public` y `src` sería `app/assets` (más algunos archivos que se copien de node_modules). 

Se propone transformar las 6 reglas en la rama dk de cor1440, usando sprockets

* bootstrap-5 por yarn remplazando 4.3.1.  Requiere paquete @popper/core. Se importa como módulo con webpack. En rama bs5 de sip se hacen modificaciones requeridas por ejemplo para: menú en barra de navegación.  
* 



build:


