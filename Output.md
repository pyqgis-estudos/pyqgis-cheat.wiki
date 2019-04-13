## SELEÇÃO DE PASTA
Campo para seleção de PASTA para salvar.

* Escolher pasta
* Lembrar da pasta selecionada

### Importar Métodos
Importar o from QFileDialog do QtWidgets

### Criar a conexão entre o botão e a caixa de texto de saída de arquivo.
```python
IN: main.py > run() > self.dlg = pluginDialog()

self.dlg.<pushButton>.clicked.connect(self.select_output())
```


```python
IN: main.py

def select_output_file(self):
    filename, _filter = QFileDialog.getExistingDirectory( self.dlg, caption=("Pasta de Croqui Fiscal", "Selecione a pasta de saída"))
    self.dlg._diretorio.setText(filename)
```


## SELEÇÃO DE ARQUIVO
```python
IN: main.py

def select_output_file(self):
    filename, _filter = QFileDialog.getSaveFileName( self.dlg, "Selecione a pasta de saída", "", "*.csv")
    self.dlg.<_lideEdit>.setText(filename)
````