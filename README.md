# senado-federal

[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![CI](https://github.com/olegantonov/senado-federal/actions/workflows/publish-clawhub.yml/badge.svg)](https://github.com/olegantonov/senado-federal/actions/workflows/publish-clawhub.yml)

**English:** [see below](#english).

Skill para agentes de código compatíveis com SKILL.md e cliente Python assíncrono que consulta as APIs de Dados Abertos do Senado Federal, para quem pesquisa, apura ou acompanha senadores, matérias, votações e gastos do Senado sem montar cada requisição à mão.

![Fluxo em quatro colunas: quem pergunta, a skill e o pacote senado-federal, as rotas oficiais das APIs do Senado e o que volta](docs/fluxo.svg)

## Para quem é

- **Pesquisa:** votações nominais por ano, matérias por sigla e ano, vetos, autoria e relatoria por comissão.
- **Jornalismo:** agenda e resultado do plenário, orientação de bancada, despesas da cota parlamentar (CEAP) e contratos do Senado.
- **Assessoria:** tramitação, situação, textos e emendas de uma matéria; agenda e composição de comissões.
- **Consulta cidadã:** senadores em exercício, Mesa Diretora, lideranças e blocos parlamentares.

## Dados e fonte

O pacote usa duas APIs públicas do Senado, sem cadastro nem chave. O código chama 93 rotas.

| API | Base | Classe |
| --- | --- | --- |
| [Dados Abertos legislativos](https://legis.senado.leg.br/dadosabertos) | `https://legis.senado.leg.br/dadosabertos` | `SenadoClient` |
| [Dados Abertos administrativos](https://adm.senado.gov.br/adm-dadosabertos) | `https://adm.senado.gov.br/adm-dadosabertos` | `SenadoAdmClient` |

| Tema | Rotas |
| --- | --- |
| Senadores | `/senador/lista/atual.json`, `/senador/{codigo}.json`, `/votacoes.json`, `/discursos.json`, `/mandatos.json`, `/filiacoes.json` e outras subrotas |
| Matérias e processos | `/materia/pesquisa/lista.json`, `/materia/{codigo}.json`, `/movimentacoes`, `/situacaoatual`, `/textos`, `/emendas`, `/processo` |
| Plenário | `/plenario/agenda/dia/{data}.json`, `/plenario/lista/votacao/{inicio}/{fim}.json`, `/plenario/votacao/nominal/{ano}.json`, `/plenario/resultado/{data}.json` |
| Comissões | `/comissao/lista.json`, `/comissao/agenda/{inicio}/{fim}.json`, `/composicao/comissao/{codigo}.json`, `/votacaoComissao/...` |
| Composição | `/composicao/mesaSF.json`, `/composicao/mesaCN.json`, `/composicao/lideranca.json`, `/composicao/lista/blocos.json` |
| Vetos, orçamento, legislação | `/materia/vetos/...`, `/orcamento/...`, `/legislacao/lista.json` |
| Administração (API administrativa) | `/api/v1/senadores/despesas_ceaps/{ano}`, `/api/v1/servidores/...`, `/api/v1/supridos/...`, `/api/v1/contratacoes/...` |

A pasta [`references/`](references/) descreve rotas, formatos de resposta, a API administrativa e o cruzamento com a Câmara.

## Estado atual

- Versão 1.1.0, conforme `pyproject.toml` e `SKILL.md`. Tag publicada: `v1.1.0`.
- Python 3.11 ou mais novo. A única dependência de execução é `httpx`.
- O cliente tenta cada requisição até 3 vezes em timeout, erro de conexão ou HTTP 5xx, com espera crescente. A API do Senado devolve um objeto quando há um só item e uma lista quando há vários. O cliente entrega sempre uma lista e levanta erro quando a resposta não tem o formato esperado, em vez de devolver lista vazia.
- O workflow [`publish-clawhub.yml`](.github/workflows/publish-clawhub.yml) valida a skill e roda ruff, mypy e os testes de unidade em cada push e pull request. Numa tag `v*`, confere se a tag bate com a versão do `pyproject.toml`, roda os testes de integração contra a API real e publica a skill no ClawHub.
- Limite observado: em 18/12/2026, a rota `/comissao/lista.json`, usada por `get_lista_comissoes()`, respondeu HTTP 400. O comando `comissoes` da linha de comando usa outra rota, `/comissao/lista/colegiados`.

## Instalação

### Como skill

Clone o repositório na pasta de skills do seu agente. O agente lê `SKILL.md`, consulta `references/` e roda `scripts/senado.py`.

```bash
git clone https://github.com/olegantonov/senado-federal.git
```

### Como pacote Python

```bash
git clone https://github.com/olegantonov/senado-federal.git
cd senado-federal
pip install -r requirements.txt        # httpx
pip install -r requirements-dev.txt    # pacote editável com pytest, ruff e mypy
```

## Exemplo

```python
import asyncio

from senado_client import SenadoClient


async def main():
    client = SenadoClient()
    try:
        blocos = await client.get_blocos_parlamentares()
        print(f"{len(blocos)} blocos")
        for bloco in blocos[:3]:
            print(bloco["NomeApelido"], "-", bloco["NomeBloco"])
    finally:
        await client.close()


asyncio.run(main())
```

Saída real em 18/12/2026:

```text
6 blocos
BLALIANÇA - Bloco Parlamentar Aliança
BLDEM - Bloco Parlamentar Democracia
BLPBR - Bloco Parlamentar Pelo Brasil
```

## Linha de comando

`scripts/senado.py` usa só a biblioteca padrão do Python e imprime o resultado no terminal.

```bash
python3 scripts/senado.py senadores                 # senadores em exercício
python3 scripts/senado.py buscar-pl "saneamento"    # matérias por assunto
python3 scripts/senado.py votacao-nominal 2026      # votações nominais do ano
```

| Comando | O que faz |
| --- | --- |
| `senadores` | Senadores em exercício |
| `senador <nome>` | Busca senador por nome |
| `senador-id <codigo>` | Perfil de um senador |
| `filiacoes`, `cargos`, `relatorias`, `licencas` `<codigo>` | Dados de um senador |
| `agenda [data]` | Agenda do plenário, hoje por padrão. Data em `AAAAMMDD` ou `AAAA-MM-DD` |
| `agenda-comissoes [mes]` | Agenda das comissões. Mês em `AAAAMM`, o atual por padrão |
| `votacoes <inicio> <fim>` | Votações do plenário. Datas em `AAAAMMDD` |
| `votacao-nominal <ano>` | Votações nominais de um ano |
| `resultado-dia <data>` | Resultado do plenário num dia |
| `discursos-plenario <inicio> <fim>` | Discursos em plenário no período |
| `buscar-pl <assunto>` | Busca matérias por assunto |
| `materia <sigla> <numero> <ano>` | Detalhes de uma matéria |
| `materia-id <codigo>` | Matéria pelo código interno |
| `tramitacao`, `situacao`, `emendas-materia`, `textos`, `processo` `<codigo>` | Dados de uma matéria |
| `comissoes` | Comissões permanentes |
| `comissao-detalhe <codigo>`, `composicao <codigo>` | Detalhes e membros de uma comissão |
| `mesa-senado`, `liderancas`, `blocos` | Mesa Diretora, lideranças e blocos |

## Métodos do cliente

Todos os métodos são assíncronos.

### Senadores (`SenadoClient`)

- `lista_senadores_atuais()`, `lista_senadores_legislatura(legislatura)`, `buscar_senador_por_nome(nome)`
- `get_senador_detalhe(codigo)`, `get_autorias_senador(codigo)`, `get_discursos_senador(codigo)`, `get_senador_votacoes(codigo)`
- `get_senador_comissoes(codigo)`, `get_senador_mandatos(codigo)`, `get_senador_filiacoes(codigo)`, `get_senador_cargos(codigo)`
- `get_senador_liderancas(codigo)`, `get_senador_apartes(codigo)`, `get_senador_relatorias(codigo)`
- `get_senador_profissao(codigo)`, `get_senador_historico_academico(codigo)`, `get_senador_licencas(codigo)`

### Matérias e processos

- `pesquisar_materia(sigla, numero, ano, tramitando=True)`, `pesquisar_materia_por_assunto(assunto)`, `get_materia_por_sigla(sigla, numero, ano)`
- `get_materia_detalhe(codigo)`, `get_materia_movimentacoes(codigo)`, `get_materia_tramitacao(codigo)`, `get_materia_situacao_atual(codigo)`
- `get_materia_textos(codigo)`, `get_materia_emendas(codigo)`, `get_materia_relatorias(codigo)`, `get_materia_autoria(codigo)`
- `get_materias_tramitando()`, `get_materia_lista_tramitacao(sigla=None, comissao=None)`, `get_materias_atualizadas(dias)`, `get_materias_recentes(dias)`
- `get_processo(codigo)`, `pesquisar_processos(sigla, numero, ano, tramitando, autor, assunto, ...)`

### Plenário

- `get_agenda_plenario_dia(data=None)`, `get_agenda_plenario_mes(ano, mes)`, `get_agenda_semana()`
- `get_votacoes_periodo(data_inicio, data_fim)`, `get_votacoes_semana()`, `get_votacoes_nominais_ano(ano)`
- `get_resultado_plenario_dia(data)`, `get_resultado_plenario_mes(ano, mes)`, `get_resultado_plenario_cn(data)`
- `get_orientacao_bancada_data(data)`, `get_orientacao_bancada_periodo(data_inicio, data_fim)`
- `get_discursos_plenario(inicio, fim)`, `get_discurso_texto_integral(codigo)`, `get_encontro_plenario(codigo)`, `get_encontro_pauta(codigo)`

### Comissões

- `get_lista_comissoes()`, `get_lista_comissoes_mistas()`, `get_comissao_detalhe(codigo)`, `get_comissao_reuniao(codigo_reuniao)`
- `get_agenda_comissao_dia(data)`, `get_agenda_comissao_periodo(inicio, fim)`
- `get_composicao_comissao(codigo)`, `get_composicao_comissao_mista_atual(codigo)`, `get_cpi_requerimentos(comissao)`
- `get_votacao_comissao(sigla)`, `get_votacao_comissao_materia(sigla, numero, ano)`, `get_votacao_comissao_parlamentar(codigo)`
- `get_distribuicao_autoria_comissao(...)`, `get_distribuicao_relatoria_comissao(sigla)`

### Composição, vetos, orçamento e legislação

- `get_mesa_senado()`, `get_mesa_congresso()`, `get_liderancas()`, `get_blocos_parlamentares()`, `get_autores_atuais()`
- `get_vetos_ano(ano)`, `get_vetos_apos_rcn()`, `get_vetos_antes_rcn()`, `get_vetos_encerrados()`, `get_resultado_veto(codigo)`, `get_resultado_veto_materia(codigo)`
- `get_orcamento_lotes_emendas()`, `get_orcamento_oficios()`, `get_orcamento_oficio(numero_sedol)`
- `pesquisar_legislacao(tipo, ano, numero)`

### Transparência administrativa (`SenadoAdmClient`)

- `get_ceap(ano)`, `get_ceap_senador(nome_senador, ano)`: despesas da CEAP. O valor fica em `valorReembolsado`
- `get_auxilio_moradia(...)`, `get_escritorios_apoio()`, `get_senadores_aposentados()`
- `get_servidores(...)`, `get_servidores_ativos()`, `get_servidores_comissionados()`, `get_remuneracao_servidores(ano, mes)`, `get_horas_extras(ano, mes)`
- `get_estagiarios()`, `get_pensionistas()`, `get_remuneracao_pensionistas(ano, mes)`, `get_terceirizados()`
- `get_supridos(ano)`, `get_supridos_transacoes(ano)`, `get_supridos_movimentacoes(ano)`, `get_supridos_empenhos(ano)`
- `get_contratos(...)`, `get_licitacoes(...)`, `get_notas_empenho(...)`, `get_empresas_fornecedoras(...)`

## Erros e logs

```python
from senado_client import (
    SenadoAPIError,         # base de todos os erros
    SenadoConnectionError,  # falha de conexão
    SenadoTimeoutError,     # tempo esgotado
    SenadoNotFoundError,    # HTTP 404
    SenadoValidationError,  # parâmetro inválido
)

try:
    senadores = await client.lista_senadores_atuais()
except SenadoTimeoutError:
    print("A API demorou para responder")
except SenadoNotFoundError:
    print("Recurso não encontrado")
except SenadoAPIError as erro:
    print(f"Erro na API: {erro}")
```

O módulo registra avisos no logger `senado_client`. Para ver os detalhes:

```python
import logging

logging.basicConfig(level=logging.DEBUG, format="%(asctime)s - %(name)s - %(levelname)s - %(message)s")
```

## Testes

```bash
pytest -m "not integration"                       # unidade, sem rede
pytest -m integration                             # integração, chama a API real
pytest --cov=senado_client --cov-report=html      # cobertura
```

## Mais exemplos

### Projetos de lei de um ano em tramitação

```python
materias = await client.pesquisar_materia(sigla="PL", ano=2026, tramitando=True)
for materia in materias[:5]:
    print(f"{materia['SiglaSubtipoMateria']} {materia['NumeroMateria']}/{materia['AnoMateria']}")
```

### Votações nominais do ano

```python
votacoes = await client.get_votacoes_nominais_ano(2026)
for votacao in votacoes[:5]:
    print(votacao.get("DataSessao"), votacao.get("DescricaoResultado"))
```

### CEAP do ano por tipo de despesa

```python
from collections import Counter

from senado_client import SenadoAdmClient

adm = SenadoAdmClient()
try:
    despesas = await adm.get_ceap(2026)
    por_tipo = Counter(despesa["tipoDespesa"] for despesa in despesas)
    print(por_tipo.most_common(5))
finally:
    await adm.close()
```

## Links

- [Dados Abertos legislativos do Senado](https://legis.senado.leg.br/dadosabertos)
- [Swagger da API legislativa](https://legis.senado.leg.br/dadosabertos/api-docs/swagger-ui/index.html)
- [Dados Abertos administrativos do Senado](https://adm.senado.gov.br/adm-dadosabertos)
- [Swagger da API administrativa](https://adm.senado.gov.br/adm-dadosabertos/swagger-ui/index.html)
- [SKILL.md](SKILL.md), instruções para o agente
- [references/](references/), rotas, formatos de resposta, API administrativa e cruzamento com a Câmara

## Licença e autoria

Licença MIT. Autor: Daniel Marques ([@olegantonov](https://github.com/olegantonov)).

## English

`senado-federal` is a skill for coding agents that read `SKILL.md`, plus an async Python client for the Open Data APIs of Brazil's Federal Senate (Senado Federal). It is for people who research, report on or follow senators, bills, votes and Senate spending and do not want to build each request by hand.

### Who it is for

- **Research:** roll-call votes by year, bills by type and year, vetoes, authorship and rapporteurships by committee.
- **Journalism:** the floor agenda and results, party voting guidance, expenses under the parliamentary allowance (CEAP) and Senate contracts.
- **Advisory work:** a bill's progress, status, texts and amendments; committee agendas and membership.
- **Citizens:** sitting senators, the Senate's Board (Mesa Diretora), party leaderships and parliamentary blocs.

### Data source

The package uses two public Senate APIs, with no sign-up or key, and calls 93 routes:

- [Legislative open data](https://legis.senado.leg.br/dadosabertos) at `https://legis.senado.leg.br/dadosabertos`, through `SenadoClient`.
- [Administrative open data](https://adm.senado.gov.br/adm-dadosabertos) at `https://adm.senado.gov.br/adm-dadosabertos`, through `SenadoAdmClient`.

Routes are listed by topic in [Dados e fonte](#dados-e-fonte); every client method is listed in [Métodos do cliente](#métodos-do-cliente). The [`references/`](references/) folder documents routes, response formats, the administrative API and how to cross-reference records with the Chamber of Deputies.

### Installation

**As a skill:** clone the repository into your agent's skills folder. The agent reads `SKILL.md`, checks `references/` and runs `scripts/senado.py`.

```bash
git clone https://github.com/olegantonov/senado-federal.git
```

**As a Python package:** requires Python 3.11 or newer. The only runtime dependency is `httpx`.

```bash
git clone https://github.com/olegantonov/senado-federal.git
cd senado-federal
pip install -r requirements.txt        # httpx
pip install -r requirements-dev.txt    # pacote editável com pytest, ruff e mypy
```

### Quick start

```python
import asyncio

from senado_client import SenadoClient


async def main():
    client = SenadoClient()
    try:
        blocos = await client.get_blocos_parlamentares()
        print(f"{len(blocos)} blocos")
        for bloco in blocos[:3]:
            print(bloco["NomeApelido"], "-", bloco["NomeBloco"])
    finally:
        await client.close()


asyncio.run(main())
```

Actual output on 2026-12-18:

```text
6 blocos
BLALIANÇA - Bloco Parlamentar Aliança
BLDEM - Bloco Parlamentar Democracia
BLPBR - Bloco Parlamentar Pelo Brasil
```

`scripts/senado.py` uses only the Python standard library and prints results to the terminal. The full command list is in [Linha de comando](#linha-de-comando).

```bash
python3 scripts/senado.py senadores                 # senadores em exercício
python3 scripts/senado.py buscar-pl "saneamento"    # matérias por assunto
python3 scripts/senado.py votacao-nominal 2026      # votações nominais do ano
```

### Status and limits

- Version 1.1.0, per `pyproject.toml` and `SKILL.md`. Published tag: `v1.1.0`.
- The client retries each request up to 3 times on timeout, connection error or HTTP 5xx, waiting longer each time.
- The Senate API returns an object when there is a single item and a list when there are several. The client always returns a list, and raises an error when a response does not have the expected shape instead of returning an empty list.
- On 2026-12-18, the `/comissao/lista.json` route, used by `get_lista_comissoes()`, returned HTTP 400. The `comissoes` CLI command uses a different route, `/comissao/lista/colegiados`.
- In CEAP records from `SenadoAdmClient`, the amount is in `valorReembolsado`.
- All client errors derive from `SenadoAPIError`. See [Erros e logs](#erros-e-logs).
- The [`publish-clawhub.yml`](.github/workflows/publish-clawhub.yml) workflow validates the skill and runs ruff, mypy and the unit tests on every push and pull request. On a `v*` tag, it checks that the tag matches the version in `pyproject.toml`, runs the integration tests against the live API and publishes the skill to ClawHub.
- `pytest -m "not integration"` runs the unit tests without network access; `pytest -m integration` calls the live API.

### License

MIT License. Author: Daniel Marques ([@olegantonov](https://github.com/olegantonov)).
