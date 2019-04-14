```python
# Corrigindo Encoding
Camada = QgsVectorLayer(lim_mun, None, 'ogr')
Camada.setProviderEncoding("utf8")
Camada.dataProvider().setEncoding("utf8")
 
lim_UTF8 = "C:/Users/ferna/Desktop/PyQGIS/lim_UTF8.shp"
QgsVectorFileWriter.writeAsVectorFormat(Camada, lim_UTF8, "utf_8_encode", Camada.crs(), "ESRI Shapefile")
 
# Extraindo vários itens com acentos
cidades = [u"CRICIÚMA", u"MORRO DA FUMAÇA"]
```

ref: http://2engenheiros.com/2018/06/12/como-utilizar-python-no-qgis/