# Classificacao de Residuos Plasticos — Recifavela x IMT

Projeto de visao computacional para classificacao de tipos de plastico (PET, HDPE/PEAD, PP) a partir de imagens, aplicado ao contexto de triagem de residuos solidos.

---

## Como os dados fluem pelo sistema

### O que acontece com a imagem

Uma foto tirada da esteira nao entra direto no modelo. Cameras tem resolucoes diferentes, e redes neurais precisam que todas as imagens tenham exatamente o mesmo tamanho.

O que o worker faz com cada imagem:

1. Abre o arquivo com PIL
2. Redimensiona para **224×224 pixels** — tamanho padrao que a maioria das redes (ResNet, EfficientNet) espera
3. Divide os valores de cor por 255, jogando tudo para a faixa **0.0 a 1.0**
4. Salva como array NumPy com shape `(224, 224, 3)` — altura, largura, canais RGB

```
Arquivo original         Depois do processamento
┌─────────────────┐      ┌──────────────────────┐
│  480 × 640 px   │ →→→  │   224 × 224 px       │
│  RGB  0 – 255   │      │   float32  0.0 – 1.0 │
└─────────────────┘      └──────────────────────┘
```

O `X.npy` e simplesmente 921 desses arrays empilhados: shape `(921, 224, 224, 3)`.

---

### Para que serve o MongoDB aqui

MongoDB guarda um documento por imagem processada — basicamente uma ficha de cada arquivo:

```json
{
	"arquivo": "Plastic_42.jpg",
	"classe": "Plastic",
	"label": 0,
	"shape": [224, 224, 3],
	"tamanho_bytes": 34821,
	"processado_em": "2025-05-17T10:32:14Z"
}
```

Com isso da pra saber quais imagens ja foram processadas, de qual classe, quando. Se o worker rodar duas vezes, ele nao duplica — usa upsert pelo nome do arquivo.

Quando o dataset crescer para PET / HDPE / PP separados, da pra checar rapidinho se alguma classe ficou de fora.

---

### Para que serve o InfluxDB aqui

InfluxDB e feito pra series temporais — perguntas do tipo "quantos X por hora". Cada imagem processada vira um ponto no tempo:

```
measurement:  classificacoes
tag:          classe = "Plastic"
field:        contagem = 1
timestamp:    2025-05-17T10:32:14Z
```

Hoje com o dataset estatico isso parece pouco util, mas quando a camera entrar vai ser o principal dashboard da esteira: quantas pecas passaram por minuto, se teve queda de processamento, qual classe esta dominando.

---

### Fluxo completo

```
dataset/Plastic/Plastic_1.jpg
        |
        v
   worker.py
   (abre, redimensiona 224x224, divide por 255)
        |
        |---> MongoDB: salva metadados do arquivo
        |
        '---> InfluxDB: registra contagem no tempo
```

---

## Estrutura do repositorio

```text
recifavela-plasticos/
├── parte1_exploracao_preprocessamento.ipynb  <- Notebook de vetorizacao
├── worker/                                    <- Worker de ingestao
│   ├── worker.py
│   ├── Dockerfile
│   └── requirements.txt
├── docker-compose.yml                         <- Sobe MongoDB + InfluxDB + worker
├── dados_processados/                         <- Vetores gerados (.npy)
│   ├── X.npy
│   ├── y.npy
│   └── inventario.csv
├── dataset/                                   <- Imagens por classe
│   ├── PET/
│   ├── HDPE/
│   └── PP/
└── requirements.txt                           <- Dependencias do notebook
```

---

## Parte 1 — Exploracao e Vetorizacao (Notebook)

### Instalacao

```bash
pip install -r requirements.txt
```

### Como rodar

Coloque as imagens dentro de `dataset/`, organizadas em subpastas por classe:

```
dataset/
  PET/
    imagem1.jpg
    imagem2.jpg
  HDPE/
    ...
```

O codigo detecta as subpastas automaticamente e usa o nome da pasta como classe.

Abra e execute o notebook:

```bash
jupyter notebook parte1_exploracao_preprocessamento.ipynb
```

Ao final, a pasta `dados_processados/` vai conter:

- `X.npy` — todas as imagens vetorizadas (224×224, RGB, valores entre 0 e 1)
- `y.npy` — os labels numericos correspondentes
- `inventario.csv` — tabela com caminho, classe e label de cada imagem

---

## Parte 2 — Ingestao com Docker

Aqui e onde o projeto comeca a ganhar forma de sistema real. Em vez de so processar imagens localmente, vamos gravar os dados em dois bancos:

- **MongoDB** guarda os metadados de cada imagem processada: nome do arquivo, classe, tamanho, forma do array. E util para consultas, filtros e rastreabilidade.
- **InfluxDB** guarda uma serie temporal de contagens por classe. Cada imagem processada gera um ponto no tempo. Isso permite ver, por exemplo, quantas garrafas PET passaram pela esteira nas ultimas 2 horas.

O **worker** e o processo Python que le as imagens, processa e grava nos dois bancos. Futuramente ele vai ler direto de uma camera ao inves de arquivos.

### Pre-requisitos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado e rodando

Sem mais nada — Python, MongoDB e InfluxDB sao gerenciados pelos containers.

### Subindo os servicos

```bash
docker compose up --build
```

Na primeira vez o Docker vai baixar as imagens do MongoDB e InfluxDB (pode demorar alguns minutos dependendo da internet). Nas proximas vezes ja esta em cache.

Voce vai ver os tres containers subindo:

```
recifavela-mongodb-1    | {"t":...} ready for connections
recifavela-influxdb-1   | ts=... level=info msg="Listening" ...
recifavela-worker-1     | 10:32:01 [INFO] MongoDB pronto
recifavela-worker-1     | 10:32:01 [INFO] InfluxDB pronto — bucket: plasticos
recifavela-worker-1     | 10:32:01 [INFO] 921 imagens encontradas
recifavela-worker-1     | Ingerindo: 100%|████████| 921/921 [01:32<00:00, ...]
recifavela-worker-1     | 10:33:33 [INFO] Pronto — 921 frames | MongoDB: 921 | InfluxDB: 921
```

### Verificando os dados

**MongoDB** — via terminal:

```bash
docker exec -it recifavela-mongodb-1 mongosh recifavela
```

```js
db.imagens.countDocuments();
// 921

db.imagens.findOne();
// {
//   _id: ObjectId(...),
//   arquivo: 'Plastic_1.jpg',
//   classe: 'Plastic',
//   label: 0,
//   shape: [224, 224, 3],
//   tamanho_bytes: 34821,
//   processado_em: ISODate(...)
// }

db.imagens.countDocuments({ classe: 'PET' });
// contagem por classe
```

**InfluxDB** — abra no navegador:

```
http://localhost:8086
```

Login: `admin` / `admin123`

Va em **Data Explorer**, selecione o bucket `plasticos` e filtre pelo measurement `classificacoes`. Voce vai ver os pontos de contagem por classe ao longo do tempo.

### Rodando so os bancos (sem o worker)

Util para inspecionar dados ou rodar o worker manualmente:

```bash
docker compose up mongodb influxdb
```

Em outro terminal:

```bash
cd worker
pip install -r requirements.txt

MONGO_URI=mongodb://localhost:27017 \
INFLUX_URL=http://localhost:8086 \
INFLUX_TOKEN=recifavela-token-dev \
INFLUX_ORG=recifavela \
INFLUX_BUCKET=plasticos \
DATASET_PATH=../dataset \
python worker.py
```

### Configuracoes do worker

As variaveis abaixo ficam no `docker-compose.yml`, secao `worker > environment`:

| Variavel        | Padrao         | Descricao                                                       |
| --------------- | -------------- | --------------------------------------------------------------- |
| `SOURCE_MODE`   | `batch`        | `batch` = le arquivos do dataset, `camera` = captura ao vivo    |
| `DATASET_PATH`  | `/app/dataset` | Caminho do dataset dentro do container                          |
| `FRAME_DELAY`   | `0.1`          | Segundos de espera entre imagens (simula velocidade da esteira) |
| `CAMERA_DEVICE` | `0`            | Indice da webcam ou URL RTSP (so no modo `camera`)              |
| `CAMERA_CLASS`  | `Plastico`     | Classe atribuida aos frames da camera                           |

### Modo camera (quando a camera chegar)

Quando tiver camera disponivel, so mude duas linhas no `docker-compose.yml`:

```yaml
SOURCE_MODE: camera
CAMERA_DEVICE: '0' # webcam USB, ou rtsp://usuario:senha@ip/stream
CAMERA_CLASS: Plastico
```

E descomente as linhas de `devices` para passar a câmera para dentro do container:

```yaml
devices:
  - /dev/video0:/dev/video0
```

### Encerrando tudo

```bash
docker compose down
```

Para apagar os dados tambem (banco zerado):

```bash
docker compose down -v
```

---

_Projeto desenvolvido em parceria entre Recifavela e IMT._
