
## Converter VectorLayer em GeoDataFrame
O código a seguir transforma uma camada vetorial já carregada no Qgis em um GeoDataFrame.

```py
from shapely.geometry import MultiLineString
import shapely.wkt
import geopandas as gpd
import pandas as pd

# Get vector layer
l = iface.activeLayer()

# Get fields names
names = [field.name() for field in l.fields()] + ['geometry']

# Create a DataFrame
vdata = (feature.attributes() + [shapely.wkt.loads(feature.geometry().asWkt())] for feature in vlayer.getFeatures())
df = pd.DataFrame(vdata, columns=names)
 
# Create a GeoDataFrame
crs = {'init': l.crs().geographicCrsAuthId()} 
geo_df = gpd.GeoDataFrame(df, crs=crs)
```

## Cria um GEoDataFrame a partir de um arquivo

Uma outra opção é abrir diretamente um arquivo vetorial no GeoPandas. Isso evita carregar desnecessariamente no Qgis.
```py
gdf = geopandas.read_file("package.gpkg", layer='single-layer')
```