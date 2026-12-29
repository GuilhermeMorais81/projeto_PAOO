# Radar Celeste

API construida com arquitetura de microsservicos para armazenar avistamentos de objetos celestes, relatos
de pessoas e estatisticas por localidade, contando com outras features também.

## Tecnologias Utilizadas

- JavaScript
- Node.js
- Express.js
- npm
- **Bibliotecas principais:**
  - `axios` - comunicacao HTTP entre os microsservicos e o barramento de eventos
  - `uuid` - geracao de identificadores unicos para os relatos
  - `concurrently` - inicializacao simultanea dos microsservicos

## Arquitetura

| Microsservico | Porta | Responsabilidade |
|---|---:|---|
| Avistamentos | 4000 | Criar e listar avistamentos |
| Barramento de eventos | 10000 | Receber eventos e encaminha-los aos microsservicos |
| Relatos | 4100 | Criar, listar e confirmar relatos |
| Consulta | 4200 | Disponibilizar avistamentos associados aos seus relatos |
| Estatisticas | 4300 | Calcular totais e engajamento por local |

Abaixo, é representado o fluxo de eventos entre o cliente e os microsserviços, além da comunicação deles por meio do barramento de eventos.

```text
Cliente -> Avistamentos/Relatos
Avistamentos/Relatos -> Barramento de eventos (porta 10000)
Barramento -> Avistamentos, Relatos, Consulta e Estatisticas (/eventos)
Cliente -> Consulta/Estatisticas
```

### Barramento de eventos

Nessa arquitetura, nenhum microsserviço se comunica diretamente com outro (isto é, nenhum deles faz requisições HTTP diretamente ao outro), respeitando a indenpendencia de cada um deles.

Por isso, foi criado um Barramento de eventos, que recebe os eventos de um microsserviço e distribui o por broadcast (todos os outros microsserviços recebem esse evento pelo barramento). Apesar de haver diversos barramentos no mercado como Apache Kafka com um nivel maior de sofisticação, essa foi uma abordagem escolhida com fins didaticos para o projeto.

## Instalando dependencias

Na raiz do projeto:

```bash
npm install
npm run install:all
```

## Como executar

Na raiz do projeto:

```bash
npm run dev
```

## Endpoints

### Avistamentos - `http://localhost:4000`

| Metodo | Rota | Descricao | Corpo / parametros | Resposta |
|---|---|---|---|---|
| `GET` | `/avistamentos` | Lista todos os avistamentos | - | Objeto indexado pelo ID |
| `POST` | `/avistamentos` | Cria um avistamento | `{"local":"Ipiranga","descricao":"Objeto luminoso"}` | `201` com o avistamento criado |
| `POST` | `/eventos` | Recebe eventos do barramento | Evento como `{ "tipo": "...", "dados": ... }` | `200` com `{ "msg": "ok" }` |

Campos obrigatorios no corpo de `POST /avistamentos`: `local` e `descricao`.
Sem eles, a API retorna `400` com `{ "erro": "local e descricao são obrigatórios" }`.

Exemplo:

```bash
curl -X POST http://localhost:4000/avistamentos \
  -H "Content-Type: application/json" \
  -d "{\"local\":\"Ipiranga\",\"descricao\":\"Objeto luminoso\"}"
```

### Relatos - `http://localhost:4100`

| Metodo | Rota | Descricao | Corpo / parametros | Resposta |
|---|---|---|---|---|
| `POST` | `/avistamentos/:id/relatos` | Cria um relato para um avistamento | `{"texto":"Vi uma luz piscando"}` | `201` com a lista atualizada de relatos |
| `GET` | `/avistamentos/:id/relatos` | Lista os relatos de um avistamento | `id` no caminho | Lista de relatos; `[]` quando nao existem relatos |
| `POST` | `/avistamentos/:id/relatos/:idRelato/confirmacoes` | Incrementa as confirmacoes de um relato | `id` e `idRelato` no caminho | `200` com o relato atualizado |
| `POST` | `/eventos` | Recebe eventos do barramento | Evento como `{ "tipo": "...", "dados": ... }` | `200` com `{ "msg": "ok" }` |

Cada relato criado recebe um ID UUID e comeca com `confirmacoes: 0`.
Confirmar um relato inexistente retorna `400` com
`{ "erro": "relato não encontrado" }`.

Exemplo:

```bash
curl -X POST http://localhost:4100/avistamentos/1/relatos \
  -H "Content-Type: application/json" \
  -d "{\"texto\":\"Vi uma luz piscando\"}"

curl -X POST http://localhost:4100/avistamentos/1/relatos/ID_DO_RELATO/confirmacoes
```

### Consulta - `http://localhost:4200`

| Metodo | Rota | Descricao | Corpo / parametros | Resposta |
|---|---|---|---|---|
| `GET` | `/avistamentos` | Lista avistamentos, seus relatos e confirmacoes | - | Objeto consultavel indexado pelo ID |
| `GET` | `/avistamentos/:id` | Busca um avistamento por ID | `id` no caminho | Avistamento completo ou `400` |
| `POST` | `/eventos` | Recebe eventos do barramento | Evento como `{ "tipo": "...", "dados": ... }` | `200` com `{ "msg": "ok" }` |

Ao buscar um ID inexistente, a API retorna
`400` com `{ "erro": "avistamento não encontrado" }`.

Exemplo:

```bash
curl http://localhost:4200/avistamentos
curl http://localhost:4200/avistamentos/1
```

### Estatisticas - `http://localhost:4300`

| Metodo | Rota | Descricao | Corpo / parametros | Resposta |
|---|---|---|---|---|
| `GET` | `/estatisticas` | Lista totais gerais e estatisticas por local | - | Totais e locais |
| `GET` | `/estatisticas/destaque` | Identifica o local com maior engajamento | - | Local e pontuacao de engajamento |
| `POST` | `/eventos` | Recebe eventos do barramento | Evento como `{ "tipo": "...", "dados": ... }` | `200` |

O engajamento de um local e calculado como `relatos + confirmacoes`.
Sem dados, `GET /estatisticas/destaque` retorna `404` com
`{ "erro": "sem dados" }`.

Exemplo:

```bash
curl http://localhost:4300/estatisticas
curl http://localhost:4300/estatisticas/destaque
```

### Barramento de eventos - `http://localhost:10000`

| Metodo | Rota | Descricao | Corpo | Resposta |
|---|---|---|---|---|
| `POST` | `/eventos` | Recebe um evento e o encaminha aos microsservicos nas portas `4000`, `4100`, `4200` e `4300` | `{ "tipo": "TipoDoEvento", "dados": {} }` | `200` com `{ "msg": "ok" }` |

## Contratos de eventos

| Tipo | Publicado por | Tratado por | Dados principais |
|---|---|---|---|
| `AvistamentoCriado` | Avistamentos | Consulta e Estatisticas | `{ "id", "local", "descricao" }` |
| `RelatoCriado` | Relatos | Consulta e Estatisticas | `{ "id", "texto", "confirmacoes", "avistamentoId" }` |
| `RelatoConfirmado` | Relatos | Consulta e Estatisticas | `{ "id", "avistamentoId", "confirmacoes" }` |

Exemplo de publicacao direta no barramento:

```bash
curl -X POST http://localhost:10000/eventos \
  -H "Content-Type: application/json" \
  -d "{\"tipo\":\"AvistamentoCriado\",\"dados\":{\"id\":1,\"local\":\"Ipiranga\",\"descricao\":\"Objeto luminoso\"}}"
```

## Licenças

Para duvidas em relação à licença e direitos autorais, acesse o arquivo `LICENSE`, presente no diretorio raiz do projeto.