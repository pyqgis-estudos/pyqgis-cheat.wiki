# Entrada de Dados

Resumo de Ferramentas:
* iface.addRasterLayer()

* iface.addVectorLayer()

* QgsProject.instance().addMapLayer()

* QgsProject.instance().addMapLayers()

Referência: https://courses.spatialthoughts.com/pyqgis-in-a-day.html#adding-data-sources

## Fonte de Dados

URI (Uniform Resource Identifier) - é a identificação única de um dado.
* Arquivos no computador local: caminho do arquivo
* Banco de Dados: É construído pela classe QgsDataSou.rceUri() com: encodes, caminho do banco de dados, tabela, usuário, senha.
* WFS, WMS: é o URL web.

## Provedores


## Adicionar Camadas Vetoriais

_iface.**addVectorLayer**( uri(str) , nome_camada(str) , provedor(str))_

Serve para adicionar camadas vetoriais do formato Shapefile, Geopackage e CSV.

#### Shapefile
```py
# SHAPEFILE
filename = 'arquivo.shp'
uri = os.path.join(data_dir, filename)
iface.addVectorLayer(uri, 'Nome da Camada', 'ogr')
```

#### Geopackage
```py
# Geopackage
filename = 'file.gpkg|layername=camada'
uri = os.path.join(data_dir, filename)
iface.addVectorLayer(uri, 'Nome da Camada', 'ogr')
```

#### CSV
```py
filename = 'pontos.csv'
csvpath = 'file://' + data_dir + filename

uri = '{}?type=csv&xField={}&yField={}&crs={}'.format(
  csvpath, 'Longitude', 'Latitude', 'EPSG:4326')

iface.addVectorLayer(uri, 'trees', 'delimitedtext')
```

## Cria Camadas Vetoriais
