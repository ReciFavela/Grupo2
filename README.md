# Classificacao de Residuos Plasticos — Recifavela x IMT

Projeto de visao computacional para classificacao de tipos de plastico (PET, HDPE/PEAD, PP) a partir de imagens, aplicado ao contexto de triagem de residuos solidos.

---

## Estrutura do repositorio

```text
recifavela-plasticos/
├── parte1_exploracao_preprocessamento.ipynb  <- Notebook de vetorizacao
├── dados_processados/                         <- Vetores gerados (.npy)
│   ├── X.npy                                  <- Imagens vetorizadas
│   ├── y.npy                                  <- Labels das classes
│   └── inventario.csv                         <- Metadados das imagens
├── dataset/                                   <- Diretorio das imagens
│   ├── PET/
│   ├── HDPE/
│   └── PP/
├── requirements.txt                           <- Dependencias
└── README.md
```

---

## Como rodar

1. **Instale as dependencias:**

   ```bash
   pip install -r requirements.txt
   ```

2. **Organize o dataset:**
   Coloque as imagens dentro da pasta `dataset/`. O codigo detecta automaticamente as subpastas como classes (ex: PET, HDPE, PP).

3. **Execute o Notebook:**
   Abra o `parte1_exploracao_preprocessamento.ipynb` e execute todas as celulas para visualizar e vetorizar as imagens.

---

## Funcionamento do Notebook

O notebook realiza o processamento tecnico das imagens para preparar o treinamento de modelos:

### 1. Inventario e Visualizacao

- Mapeia todos os arquivos de imagem no diretorio `dataset/`.
- Gera um inventario com os caminhos e as classes detectadas.
- Exibe amostras aleatorias para conferência visual.

### 2. Pre-processamento e Vetorizacao

- **Padronizacao**: Redimensiona todas as imagens para 224x224 pixels.
- **Normalizacao**: Ajusta a escala dos pixels para o intervalo [0, 1].
- **Vetorizacao**: Converte as imagens em matrizes numericas (arrays NumPy).

### 3. Exportacao

- Salva os dados processados na pasta `dados_processados/`.
- O formato `.npy` permite carregamento instantâneo para a etapa de treinamento.

---

_Projeto desenvolvido em parceria entre Recifavela e IMT._
