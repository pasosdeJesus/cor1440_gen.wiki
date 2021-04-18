En la versión 1.0b3 de cor1440_gen una función simple para medir indicadores de tipo 1 (cuenta actividades) en ruby es:
```
def medir_indicador_res_tipo_1(idacs, mind, fini, ffin)
  return {resind: idacs.count, datosint: []}
end    
```

Note que recibe 3 parámetros:
* idacs que  es un listado con las identificaciones de las actividades que le aportan al indicador (por tener alguna de las actividades de marco lógico especificadas en la medición)
* fini con la fecha inicial de la medición
* y ffin con la fecha final de medición

La funcińo retorna un diccionario con 2 valores:
* resind con el resultado de la medición del indicador
* datosint: resultaod intermedios de la medición
