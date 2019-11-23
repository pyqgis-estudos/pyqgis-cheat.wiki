# Entrada de Dados
## Arquivos


## Camadas
Em um plugin a especificação de uma camada pode ser dada por meio de uma lista das existentes no projeto.

No módulo run(), o qual é executado toda vez que é clicado no ícone do plugin, após a criação do dlg, pode-se colocar a captura dos nomes das camadas e inseri-las no comboBox.
```python
def run():
...

# LAYERS OPTIONS
# Fetch the currently loaded layers
layers = QgsProject.instance().layerTreeRoot().children()
# Clear the contents of the comboBox from previous runs
self.dlg._camada.clear()
# Populate the comboBox with names of all the loaded layers
self.dlg._camada.addItems([layer.name() for layer in layers])

# Choose the active Layer
layers = [l.layer() for l in layers]
index = layers.index(iface.activeLayer())
self.dlg._camada.setCurrentIndex(index)

...
dlg.show()
```
 Para acessar à camada selecionada:
```python
selectedLayerIndex = self.dlg.comboBox.currentIndex()
```

### Carregar camada shapefile
```python
dir_shape = '...'
iface.addVectorLayer(dir_shape , "Nome para a camada", "ogr")
```
Com múltiplas sub-camadas, como para Geopackages e KMZ:
```python
from osgeo import ogr

databasepath = r"C:\...\OUTOUT_Earth.kmz"
conn = ogr.Open(databasepath)
for i in conn:
    iface.addVectorLayer(databasepath + ""|layername="" + i.GetName(), i.GetName(), 'ogr')
```

### Carregar camada raster
```python
dir_shape = '...'
iface.addRasterLayer(dir_shape , "Nome para a camada", "gdal")
```

