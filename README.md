# analise-dados-skills

Skills de análise e ciência de dados em português para o **Claude Code** (e compatíveis com o **Codex**): perfil e qualidade de bases, cruzamento auditado entre planilhas e sistemas, estatística, séries temporais com previsão validada, dashboards HTML interativos para abrir no navegador e construção de modelos e relatórios no **Power BI pelo MCP oficial da Microsoft**.

![Painel HTML gerado a partir dos dados sintéticos de exemplo](docs/img/painel.png)

## O que vem no pacote

| Skill | Para quê | Ferramenta testada |
|---|---|---|
| `analise-dados` | porta de entrada: contrato da análise, perfil, limpeza, cruzamento, estatística, ML, entrega | `perfil.py`, `cruzar.py`, `estatistica.py` |
| `series-temporais` | tendência, sazonalidade, anomalias, backtest sem vazamento, previsão com intervalo | `serie.py` |
| `dashboard-html` | painel de arquivo único, offline, com filtros, filtro cruzado, KPIs animados, visão 3D interativa, tabelas e exportação CSV; conferência visual em computador e celular antes de entregar | `dashboard_html.py`, `conferir_painel.py` |
| `power-bi-mcp` | modelo estrela, tabela Calendário, DAX, Power Query, PBIP/TMDL/PBIR, validação, uso do MCP | `modelo_estrela.py` + MCP oficial |

Os scripts entendem o padrão brasileiro sem configuração: separador `;`, vírgula decimal, ponto de milhar, datas `dd/mm/aaaa`, arquivos em cp1252 e códigos com zero à esquerda (CNPJ, CEP, código de loja).

## Instalação

### Como plugin do Claude Code (recomendado)

```
/plugin marketplace add Oliveirarcd/analise-dados-skills
/plugin install analise-dados@analise-dados-skills
```

O plugin instala as quatro skills e registra o MCP local do Power BI (`npx -y @microsoft/powerbi-modeling-mcp@latest --start`). O MCP precisa de Windows e Node.js 18+, e na primeira chamada pede que **você** aceite o EULA da Microsoft. Se você já usa o plugin oficial `powerbi-authoring`, que registra o mesmo servidor, remova um dos dois.

### Como skills pessoais (Claude Code ou Codex)

```powershell
git clone https://github.com/Oliveirarcd/analise-dados-skills
cd analise-dados-skills
./instalar.ps1 -Dependencias        # Windows; -Codex instala também em ~/.agents/skills
```

```bash
./instalar.sh --codex && pip install -r requirements.txt   # Linux/macOS
```

O instalador não sobrescreve skill existente sem `-Sobrescrever` e guarda a versão anterior com sufixo `.bak-<data>`. Para o MCP do Power BI fora do plugin, veja [skills/power-bi-mcp/references/mcp-configuracao.md](skills/power-bi-mcp/references/mcp-configuracao.md).

### MCP para operar o Windows (opcional)

Para o agente abrir o Power BI Desktop, atualizar e conferir os visuais pela tela, há uma configuração do [Windows-MCP](https://github.com/CursorTouch/Windows-MCP) (MIT) só com ferramentas de tela: sem PowerShell, arquivos, registro e processos, e com telemetria desligada. Ele dá ao agente o mouse e o teclado, por isso o plugin **não** o registra sozinho:

```powershell
claude mcp add windows --scope user -e ANONYMIZED_TELEMETRY=false -- uvx windows-mcp@0.8.8 serve --tools "Screenshot,Snapshot,Click,Type,Scroll,Move,Shortcut,Wait,WaitFor,App,MultiSelect,MultiEdit,Clipboard,DisplayInventory,ControlStatus"
```

Leia antes as regras de uso em [skills/power-bi-mcp/references/operar-windows.md](skills/power-bi-mcp/references/operar-windows.md): tudo o que aparece na tela vai para o provedor do modelo.

### Dependências Python

Python 3.10 ou mais novo com `pandas`, `numpy`, `scipy`, `statsmodels`, `openpyxl` e `plotly` (`pip install -r requirements.txt`). Com `uv`: `uv sync`.

Opcional, para a conferência visual dos painéis: `pip install playwright` (com `uv`: `uv sync --group visual`). Ela usa o Chrome ou o Edge já instalados; sem nenhum dos dois, rode `playwright install chromium`.

### Como atualizar

O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

- **Plugin do Claude Code:** rode os dois comandos abaixo e reinicie o Claude Code.
  ```
  claude plugin marketplace update analise-dados-skills
  claude plugin update analise-dados@analise-dados-skills
  ```
- **Skills pessoais (Claude Code ou Codex):** na pasta do repositório, rode `git pull` e o instalador de novo com `-Sobrescrever` (Windows) ou `--sobrescrever` (Linux/macOS), mais `-Codex` ou `--codex` se você instalou para o Codex. A versão anterior fica guardada com o sufixo `.bak-<data>`.
- **Dependências Python:** depois de atualizar, rode `pip install -r requirements.txt` ou `uv sync`.

## Exemplos rápidos

Gere os dados sintéticos e experimente (tudo fictício, nada de dado real):

```bash
python exemplos/gerar_dados_exemplo.py
S=skills/analise-dados/scripts

python $S/perfil.py exemplos/dados/vendas.csv --chaves id_venda --saida saidas/perfil.json --md saidas/perfil.md
python $S/cruzar.py exemplos/dados/vendas.csv exemplos/dados/lojas.csv --chaves cod_loja --somar valor --saida saidas/vendas_lojas.csv
python $S/serie.py backtest exemplos/dados/serie_mensal.csv --data mes --valor receita --freq MS --sazonal 12 --horizonte 6 --saida saidas/backtest.json
python $S/serie.py prever exemplos/dados/serie_mensal.csv --data mes --valor receita --freq MS --sazonal 12 --horizonte 6 --saida saidas/previsao.csv
python $S/estatistica.py comparar exemplos/dados/vendas.csv --valor valor --grupo canal --saida saidas/canal.json
python $S/modelo_estrela.py exemplos/dados/vendas.csv exemplos/dados/lojas.csv exemplos/dados/produtos.csv --saida saidas/modelo_pbi
python $S/dashboard_html.py exemplos/dados/vendas.csv --titulo "Vendas" --filtros canal cod_loja cod_produto --saida saidas/painel.html
python $S/conferir_painel.py saidas/painel.html --saida saidas/conferencia
```

O que cada um mostra com esses dados:

- O perfil acha as 5 linhas duplicadas e os 15 valores ausentes plantados de propósito.
- O cruzamento casa 8.997 vendas, isola as 8 que apontam para a loja `9999` (inexistente) e confirma que o total de `valor` não mudou.
- O backtest da série mensal escolhe ETS com MASE 0,26, bem melhor que o ingênuo sazonal.
- O modelo estrela identifica `vendas` como fato, `lojas` e `produtos` como dimensões, avisa as 8 chaves órfãs e gera 25 medidas DAX com tabela Calendário.
- O painel abre no navegador com filtros e totais idênticos aos do pandas.
- A conferência fotografa o painel em 1440 e 390 px, nos temas claro e escuro, e sai sem defeitos: nenhum erro de script, nenhuma rolagem para o lado e todo texto com contraste de pelo menos 4,5:1.

[exemplos/painel_exemplo.html](exemplos/painel_exemplo.html) é um painel pronto. Baixe o arquivo e abra no navegador. Essa versão carrega o Plotly da internet; a versão gerada sem `--cdn` funciona offline.

[Visualizações 3D](skills/dashboard-html/assets/visualizacoes-3d.html) é um segundo exemplo para baixar e abrir no navegador. Mostra um gráfico de dispersão com Apache ECharts e um mapa com áreas em relevo com deck.gl. O exemplo carrega as bibliotecas pela internet. O [guia 3D](skills/dashboard-html/references/visualizacoes-3d.md) explica como adaptar os visuais e preparar uma entrega offline.

## Como pedir ao Claude

Não é preciso citar a skill. Exemplos de pedidos que ativam cada uma:

- "Cruza a planilha de pedidos com o cadastro de clientes pelo CNPJ e me diz o que não bateu."
- "Essa base de chamados tem problema? Faz um raio-x antes de eu montar os indicadores."
- "Quero prever a demanda dos próximos 3 meses por loja e saber o quanto posso confiar."
- "As vendas do app são maiores que as do site ou é impressão minha?"
- "Monta um painel em HTML com filtro de período, região e canal para eu mandar para o gestor."
- "Transforma essas três planilhas em um modelo no Power BI, com medidas de ano anterior e acumulado." (com o Power BI Desktop aberto e o MCP ativo, o agente aplica e valida no modelo)

## Usar em qualquer projeto

A skill traz só o que vale para qualquer base. O que é de um projeto (nomes de colunas, de-para, pesos, metas, siglas internas) fica na pasta do próprio projeto: preencha o contrato da análise ([modelo](skills/analise-dados/assets/contrato-analise.md)), salve-o na pasta do projeto e cite-o no `AGENTS.md` ou no `CLAUDE.md` dele. Assim, a mesma skill atende projetos diferentes e pode ser atualizada sem apagar as regras de ninguém. Detalhes em [docs/manutencao.md](docs/manutencao.md).

## Estado de cada parte

| Parte | Estado |
|---|---|
| Scripts Python | testes de comportamento (pasta `tests/`) rodando em Windows e Linux, Python 3.11 e 3.13 (GitHub Actions) |
| Dashboard HTML | renderizado no Edge sem interface gráfica, nos temas claro e escuro; filtros, filtro cruzado, busca e KPIs conferidos contra o pandas; na visão 3D, passar o mouse e clicar numa barra testados com eventos reais de mouse; aviso sem WebGL e modo "reduzir movimento" testados. As transições foram vistas só no estado final. Desde 12/11/2026, `conferir_painel.py` (Playwright) entra nos testes: 1440 e 390 px, claro e escuro, sem defeitos e com os KPIs da tela iguais aos do pandas. Rodado localmente com o Chrome; no GitHub Actions usa o Chrome do executor e é pulado se faltar navegador |
| DAX gerado | tabela Calendário e 25 medidas aplicadas e executadas no Power BI Desktop em 17/11/2026 com os CSVs fictícios do repositório. Totais de 2025, ano anterior, filtro por região, 8 chaves órfãs e média móvel de três meses conferidos contra o pandas. No PBIX de teste, a tabela Calendário recebeu outro nome para coexistir com a tabela do teste anterior |
| MCP do Power BI | conexão local com o Power BI Desktop testada em 17/11/2026 com a versão 1.0.1 do servidor: leitura, criação de tabelas, coluna, relacionamentos e medidas, atualização do modelo e consultas DAX passaram. Um cartão com o total dos dados fictícios foi conferido pelo usuário no Desktop. Publicação no Fabric não testada |
| MCP do Windows | configuração opcional conforme o README do projeto em 05/11/2026; **não executado** neste repositório (nem a lista de ferramentas nem a operação da tela) |
| Referências | conteúdo de orientação; não executável |

## Estrutura

```
.claude-plugin/        manifesto do plugin e do marketplace
.mcp.json              MCP local do Power BI registrado pelo plugin
skills/
  analise-dados/       SKILL.md, scripts/, references/, assets/
  series-temporais/    SKILL.md, references/
  dashboard-html/      SKILL.md
  power-bi-mcp/        SKILL.md, references/
mcp/                   exemplos de configuração: Power BI local e hospedado, DuckDB, Windows (opcional)
docs/ecossistema.md    quadro de ferramentas: veredito, licença e data de revisão
docs/manutencao.md     versões, geral × específico, avaliação de ferramentas, revisão trimestral
CHANGELOG.md           o que mudou em cada versão
CONTRIBUTING.md        como propor melhorias
exemplos/              gerador de dados sintéticos e painel de exemplo
tests/                 testes de comportamento
ferramentas/           validador do repositório
```

## Desenvolvimento

```bash
uv sync                       # ou: pip install -r requirements.txt pytest
uv run pytest                 # testes
uv run python ferramentas/validar_skills.py   # frontmatter, links, JSON, --help dos scripts
```

Como contribuir: [CONTRIBUTING.md](CONTRIBUTING.md). Regras completas para quem mantém, inclusive agentes: [AGENTS.md](AGENTS.md). Versões, avaliação de ferramentas e revisão trimestral: [docs/manutencao.md](docs/manutencao.md).

## Segurança e privacidade

- Os scripts não enviam nada para a internet. O painel HTML guarda os dados dentro do próprio arquivo: confira o que vai nele antes de compartilhar.
- Com o MCP do Power BI, metadados e resultados de consulta do seu modelo passam pelo provedor do modelo de linguagem. Faça backup ou use PBIP com Git antes de deixar o agente alterar um modelo.
- Nenhum dado real, credencial ou arquivo PBIX faz parte do repositório.

## Licença

MIT. Os projetos citados em `docs/ecossistema.md` têm licenças próprias e não estão incluídos aqui; o que foi adotado deles está reescrito em português, com crédito e link.
