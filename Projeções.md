

**LISTA DE PROJEÇÕES USADAS**
```python
for e in QtCore.QSettings().value('UI/recentProjectionsAuthId'):
    self.<_list>.addItem(e + ' - ' + str(QgsCoordinateReferenceSystem(e).description()), e)
```