## Existência de Camada

```python
field_index = layer.fields().indexFromName(field_name)

if field_index == -1:
    print("The field {} does not exist in layer {}!".format(field_name, layer.name()))
else: 
    print("The field {} exists in layer {}!".format(field_name, layer.name()))
```