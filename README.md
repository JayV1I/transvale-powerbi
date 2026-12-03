# TransVale Logística · Power BI

Três projetos de Power BI sobre uma transportadora fictícia, a **TransVale Logística**. Cada um mostra uma competência:

| Projeto | Foco | Páginas |
|---|---|---|
| 1 · Power Query | Tratamento de dados em M | Visão Geral, Qualidade dos Dados |
| 2 · DAX | Medidas, colunas calculadas e estatística | Visão Geral, Financeiro, Simulação Diesel, Estatística |
| 3 · UX | Design, navegação e interatividade | Visão Geral, Operação, Por que atrasa?, Motorista (drill-through), Dica OTD (tooltip) |

Todos os dados são **100% fictícios**, gerados para este estudo. Nenhuma empresa, cliente ou pessoa real está representada.

![Visão Geral](docs/img/3_visao_geral.png)

## Estrutura

```
pbix/                    os 3 arquivos .pbix prontos para abrir
projetos/                os mesmos projetos em formato PBIP (texto, versionável)
  1_PowerQuery/
  2_DAX/
  3_UX/
TransVale_dados_brutos/  fontes brutas: 12 CSVs mensais de viagens, ocorrências e cadastros em Excel
docs/img/                prints das páginas
tema/                    tema de cores dos relatórios (TransVale_Neutro.json)
```

No formato PBIP o modelo fica em TMDL e o relatório em JSON. Dá para ler as consultas M e as medidas DAX direto aqui no GitHub, em `projetos/*/*.SemanticModel/definition/`.

## Como abrir

1. Instale o Power BI Desktop.
2. Abra um `.pbix` da pasta `pbix/` ou um `.pbip` da pasta `projetos/`.
3. Se for atualizar os dados, ajuste o parâmetro **PastaDados** (Transformar dados > Gerenciar parâmetros) para o caminho da pasta `TransVale_dados_brutos` no seu computador. Depois clique em Atualizar.

## 1 · Power Query

As fontes brutas foram montadas com os problemas típicos de sistemas reais, e o tratamento resolve cada um deles:

- **Datas em 3 formatos diferentes** (`dd/MM/yyyy HH:mm`, `yyyy-MM-dd HH:mm:ss`, `dd-MM-yyyy HH:mm`). A função `fnDataHora` detecta o formato pela posição do ano, sem depender da configuração regional.
- **Separador decimal misturado**, metade dos arquivos com vírgula e metade com ponto. Resolvido pela função `fnNumero`.
- **Placas em grafias diferentes** (`abc-1d23`, ` ABC1D23 `), padronizadas pela função `fnPlaca`.
- **Cliente gravado com nomes diferentes.** Um de-para por nome padronizado, com `Table.Distinct` para o merge não duplicar viagens.
- **BOM no cabeçalho dos CSVs**, removido na promoção de cabeçalhos.
- **Peso vazio**, imputado pela mediana do mesmo tipo de veículo e marcado como imputado.
- **Linhas descartadas com regra explícita:** id de viagem duplicado, viagem de teste (cliente fora do cadastro) e km zerado ou negativo.
- **Combinação dos 12 arquivos mensais** a partir da pasta, com tipagem única.
- **Problemas marcados em vez de apagados.** A tabela `QualidadeDados` conta o que foi corrigido ou descartado em cada regra e mostra o critério, não só o resultado. Ela alimenta a página Qualidade dos Dados.

![Qualidade dos Dados](docs/img/1_qualidade_dos_dados.png)

## 2 · DAX

O modelo tem 59 medidas, organizadas em pastas de exibição: volume e receita, custos e margem, nível de serviço, inteligência de tempo, ranking e simulação, e estatística.

- **Inteligência de tempo:**
  - acumulado do ano;
  - variação contra o mês anterior, em % e em pontos percentuais;
  - média móvel de 3 meses que considera só os meses com viagem.
- **Ranking** de motoristas por OTD, com `RANKX` denso, e de clientes por faturamento.
- **Pareto e curva ABC** de clientes, com participação acumulada.
- **Simulação de preço do diesel** com parâmetro "e se", mostrando o impacto na margem em R$.
- **Formatação condicional por medida:** cor e status do OTD.
- **Colunas calculadas:**
  - faixa de experiência do motorista;
  - faixa de distância;
  - ocupação da carga;
  - margem da viagem;
  - situação da entrega;
  - faixa de atraso.
- **Segurança em nível de linha (RLS):** a função "Gerente Varejo" vê apenas o segmento Varejo. Está no `.pbix`.

![Financeiro](docs/img/2_financeiro.png)

![Simulação do diesel](docs/img/2_simulacao_diesel.png)

### Estatística em DAX

A página Estatística aplica métodos estatísticos dentro do próprio modelo:

- **Regressão linear múltipla** com `LINESTX`. Explica o custo variável da viagem pela distância e pelo peso.
  - R² = 0,893.
  - Coeficientes: R$ 1,92 por km e R$ 32,40 por tonelada.
  - Significância de cada coeficiente pela estatística t (coeficiente ÷ erro padrão). A distância tem t = 245,5.
- **Detecção de anomalias por resíduo.** Uma viagem é marcada quando o custo real passa o custo previsto pela regressão em mais de 2 erros padrão. Foram 261 viagens marcadas.
- **Teste de hipótese de duas proporções (teste z).** Testa se o turno da noite atrasa mais que o dia.
  - Noite com 20,4% de atraso contra 11,9% de dia, z = 10,12 e p < 0,0001. A hipótese de igualdade é rejeitada.
  - Com um filtro que deixa um dos grupos vazio, o teste fica em branco em vez de mostrar um valor sem sentido.
- **Medidas robustas de atraso:** mediana de 4,2 h e P90 de 9,6 h, no lugar da média, que é distorcida pela cauda longa.

![Estatística](docs/img/2_estatistica.png)

## 3 · UX

- **Navegação por botões** e navegador de páginas.
- **Indicadores** que alternam entre gráfico e tabela.
- **Tooltip de página:** passar o mouse sobre uma rota abre a página Dica OTD.
- **Drill-through:** do motorista para uma página de detalhe, com botão de voltar.
- **Previsão de série temporal** de 14 dias, com sazonalidade semanal e intervalo de confiança de 95%.
- **Principais influenciadores**, um modelo de classificação nativo do Power BI que aponta os fatores do atraso: experiência de até 3 anos, turno da noite e distância entre 401 e 800 km.
- **Árvore de decomposição** para explorar esses cortes.
- **Layout para celular** na Visão Geral.
- **Tema próprio** de cores, aplicado aos 3 projetos.

![Operação](docs/img/3_operacao.png)

![Por que atrasa?](docs/img/3_por_que_atrasa.png)
