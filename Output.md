## SELEÇÃO DE PASTA
Campo para seleção de PASTA para salvar.

* Escolher pasta
* Lembrar da pasta selecionada

### Importar Métodos
_Importar o from QFileDialog do QtWidgets_

### Criar a conexão entre o botão e a caixa de texto de saída de arquivo.
```python
IN: main.py > run() > self.dlg = pluginDialog()

self.dlg.<pushButton>.clicked.connect(self.select_output())
```

## SELEÇÃO DE PASTA
```python
IN: main.py

def select_output_file(self):
    folderName = QFileDialog.getExistingDirectory( self.dlg, caption="Pasta de Croqui Fiscal", directory=os.path.expanduser("~")+r'\downloads')
    self.dlg._diretorio.setText(folderName)
```


## SELEÇÃO DE ARQUIVO
```python
IN: main.py

def select_output_file(self):
    filename, _filter = QFileDialog.getSaveFileName( self.dlg, "Selecione a pasta de saída", "", "*.csv")
    self.dlg.<_lideEdit>.setText(filename)
````