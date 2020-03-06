Se unifican las vistas para proyectofinanciero_ids y actividadpf_ids en proyectofinanciero

Así que si usa la generación automática de vistas, elimine de su controlador
actividadpf en el formulario, aunque puede dejarlo en indice y vista show.

Para usar la vista por omisión disponible en cor1440_gen para proyectofinanciero elimine si lo tiene
app/views/cor1440_gen/actividades/_campo_proyectofinanciero.html.erb

Y modifique el controlador de actividades para retirar

```rb
:actividadpf_ids => [],:proyectofinanciero_ids => [],
```

y agregar

```rb
:actividad_proyectofinanciero_attributes => [
  :id, :proyectofinanciero_id, :_destroy,
  :actividadpf_ids => []
]
```
