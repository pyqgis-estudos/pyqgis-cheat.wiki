## Ferramentas do Processing
Podemos executar ferramentas do processing por meio da função:

>processing.runalg

### Extração por Atributo

```python
processing.runalg('qgis:extractbyattribute', path_shape, "NM_CAMPO", 0, "ATRIBUTO", local_salvar)
```

### Reprojeção

```python
processing.runalg("qgis:reprojectlayer", shape_PATH, "epsg:4674", local_salvar)
```

### Cortar

```python
processing.runalg('qgis:clip', shape_PATH1, shape_PATH2, local_salvar)
```
