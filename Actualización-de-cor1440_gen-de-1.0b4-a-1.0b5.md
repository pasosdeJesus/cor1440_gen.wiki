* En `Gemfile` agregar

      gem `apexcharts`
* En el directorio de `package.json` ejecutar:

      yarn add apexcharts
      yarn
* En `app/packs/entrypoints/application.js` agregar:

      import ApexCharts from 'apexcharts'  
      window.ApexCharts = ApexCharts
