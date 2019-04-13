

self.iface.messageBar().pushMessage(
```python
self.iface.messageBar().pushMessage(
  title = "Success", 
  text = "Output file written at " + filename,
  level = Qgis.Success,
  duration = 3)
```
Os tipo (levels) de avisos são:

|tipo|código|
|----|------|
||Success|
||Info|
||Warning|
||Critical|
||None|

REF: https://docs.qgis.org/testing/en/docs/pyqgis_developer_cookbook/communicating.html
