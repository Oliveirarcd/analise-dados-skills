# Gráficos e mapas 3D no navegador

Use o [exemplo reproduzível](../assets/visualizacoes-3d.html) como ponto de partida. Salve o HTML e abra no Chrome ou no Edge. O exemplo usa três lojas sintéticas e carrega apenas as bibliotecas da internet. O contorno e as áreas geográficas são ilustrativos. A tabela dá acesso aos valores exatos e continua disponível sem WebGL ou sem as bibliotecas.

## Escolha da visualização

| Necessidade | Ferramenta | Como representar |
|---|---|---|
| Explorar três variáveis em conjunto | Apache ECharts + ECharts GL | `scatter3D` com os três eixos nomeados e unidades. Use `surface` apenas quando houver uma grade ou uma superfície bem definida. Para uma comparação exata, inclua uma tabela ou uma projeção 2D. |
| Mostrar volume ou intensidade em áreas geográficas | deck.gl | `GeoJsonLayer` com `extruded: true` para polígonos com limites conhecidos, ou `ColumnLayer` para medidas em coordenadas pontuais. Densidade de observações pede agregação, por exemplo `HexagonLayer`, com a medida e o tamanho de célula explicados. |
| Operar filtros, comparar categorias e ler tendências | Gerador HTML existente | Use a visão 3D do gerador se período, categoria e valor forem as três dimensões de interesse. Rankings, tendências e distribuição de partes continuam em 2D. |

## Preparação dos dados

- Geometria em WGS 84, com posições na ordem `[longitude, latitude]`. Valide números finitos, longitude de −180 a 180, latitude de −90 a 90 e a extensão geográfica esperada. Conte os registros com posição ausente, inválida ou sem correspondência.
- Ao cruzar áreas com indicadores, preserve códigos como texto, confira a unicidade da chave no nível de agregação e confira somas antes e depois do cruzamento. Mantenha a mesma população na tabela e na visualização.
- Explique unidade, período, agregação e escala de altura. O exemplo usa dois eixos de medida e um de contagem no gráfico. No mapa, a altura das áreas é proporcional à contagem e funciona como representação visual. Mostre a contagem original na dica e na tabela.
- Para um projeto com mapa-base, use uma fonte cartográfica autorizada, por exemplo MapLibre com um provedor de tiles. Preserve a atribuição e confira licença, conectividade, credenciais e exposição da área consultada. Para uma entrega offline, prefira geometria GeoJSON local e uma camada de referência própria.
- Quando houver filtros, derive o conjunto filtrado uma vez e atualize camada, gráfico e tabela a partir dele. Use texto simples nas dicas, sem interpolar campos de entrada em HTML.

## Dependências e conferência

O par testado é ECharts **5.6.0** com ECharts GL **2.0.9**, carregados nessa ordem. A extensão declara compatibilidade com ECharts 5. O mapa usa deck.gl **9.4.2** e WebGL 2. Use apenas os scripts necessários para o visual solicitado. Para abrir sem rede, salve as distribuições dessas versões na pasta da entrega e substitua os endereços CDN por caminhos relativos. Preserve as licenças ao redistribuir. Se a entrega exigir um único arquivo, incorpore as distribuições e os dados no HTML e teste o arquivo por duplo clique com a rede desligada.

Em um painel próprio, dê ao visual uma altura explícita e redimensione-o quando o contêiner mudar. Evite rotação automática. Confirme no navegador a renderização, dicas, câmera e alternativa tabular, inclusive sem aceleração gráfica. Rode `conferir_painel.py` para contrastes, rolagem, erros de script e capturas. Inspecione as capturas em 1440 e 390 px, nos dois temas. A detecção automática de gráficos vazios cobre Plotly. Confirme o conteúdo dos canvas de ECharts GL e deck.gl e compare a tabela com o agregado de origem.

### Fontes oficiais

- [Apache ECharts](https://github.com/apache/echarts) e [ECharts GL](https://github.com/ecomfe/echarts-gl).
- [deck.gl sem etapa de compilação](https://deck.gl/docs/get-started/using-standalone), [GeoJsonLayer](https://deck.gl/docs/api-reference/layers/geojson-layer) e [ColumnLayer](https://deck.gl/docs/api-reference/layers/column-layer).
