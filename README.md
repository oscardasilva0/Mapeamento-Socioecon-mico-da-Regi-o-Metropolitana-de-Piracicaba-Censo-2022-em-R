> **Aviso de Uso de Inteligência Artificial:** Este projeto utilizou ferramentas de Inteligência Artificial Generativa (Modelos de Linguagem de Larga Escala — LLMs) como apoio na geração iterativa de código em R, na definição de estrutura de roteiro e na revisão textual desta documentação. Todas as variáveis estatísticas, códigos e saídas visuais foram auditados manualmente em relação às bases oficiais do IBGE.

# Mapeamento Socioeconômico da Região Metropolitana de Piracicaba (Censo 2022 em R)

> **Projeto:** Observatório Econômico da Região Metropolitana de Piracicaba (RMP)  
> **Tema:** Distribuição de Renda Média por Bairro (Censo Demográfico IBGE 2022)  
> **Autor:** Oscar Da Silva Rodrigues  
> **Código-fonte:** [`roteiro_carrossel_rmp_renda.qmd`](roteiro_carrossel_rmp_renda.qmd)  

---

## 1. Contexto e Objetivo

Com a divulgação dos microdados de rendimento domiciliar por setor censitário[^2] e das malhas territoriais de bairros do Censo Demográfico 2022 pelo IBGE[^1], surgiu a demanda no Observatório Econômico da Região Metropolitana de Piracicaba (RMP)[^3] de processar esses dados e gerar mapas de distribuição de renda para divulgação nas redes sociais (Instagram e LinkedIn).

Este repositório documenta o experimento prático de uso de **Engenharia de Prompt**[^4] aplicado à construção do pipeline completo em R — da leitura dos microdados oficiais até a geração automatizada dos mapas em alta resolução.

---

## 2. Linha de Base: Prompt Não Estruturado

Na primeira tentativa, submeteu-se um comando genérico sem contexto territorial nem especificação de variáveis:

```text
Monte um mapa mostrando a renda dos municípios para fazer divulgação nas redes sociais.
```

![Resposta gerada pelo prompt não estruturado](imagens/resposta_erra_caht_gpt.png)

### Falhas observadas:
1. O modelo não gerou o mapa solicitado, retornando apenas uma tabela textual;
2. Não utilizou os microdados oficiais do Censo 2022;
3. Desconsiderou os 24 municípios da Região Metropolitana de Piracicaba (RMP), listando municípios de outras regiões do país.

---

## 3. Decomposição do Experimento em 3 Etapas

Para corrigir as falhas da linha de base, o fluxo foi dividido em três etapas sequenciais:

```mermaid
flowchart LR
    A["Demanda Original"] --> B["1. Prompt de Storytelling"]
    B --> C["2. Dicionário IBGE e Pacotes R"]
    C --> D["3. Prompt Estruturado e Código em R"]
```

### Etapa 1: Criação do Prompt de Storytelling e Recorte Editorial
Antes da escrita do código em R, foi elaborado um **prompt específico para a criação do storytelling** com o objetivo de definir a narrativa visual de divulgação científica para a RMP, fundamentado nos princípios de comunicação visual com dados de **Knaflic (2015)** e no padrão *Persona* catalogado por **White et al. (2023)**:

```text
Atue como divulgador científico de dados. Com base na liberação do Censo 2022 sobre rendimento domiciliar na Região Metropolitana de Piracicaba (RMP), proponha 3 ideias diferentes de roteiro para um carrossel no Instagram focado em engajamento regional e quebra de senso comum.
```

A partir das propostas geradas, selecionou-se uma sequência comparativa sobre a distribuição de renda municipal e intraurbana por bairros na RMP para orientar a etapa de extração e visualização.

### Etapa 2: Levantamento do Dicionário Oficial e Documentação
Antes de solicitar o código em R ao modelo, consultou-se o dicionário oficial do Censo 2022 diretamente pela função de dicionário do pacote [`censobr`](https://github.com/ipeaGIT/censobr)[^8] e a documentação do [`geobr`](https://github.com/ipeaGIT/geobr)[^9] (**Pereira et al., 2024**), evitando nomes inventados de colunas (**alucinação**[^5]):

* **Função de dicionário de dados:** `censobr::data_dictionary(year = 2022, dataset = "tracts")` (utilizada para inspecionar tabelas e códigos oficiais de variáveis).
* **Tabela de rendimentos:** `dataset = "ResponsavelRenda"` via `censobr::read_tracts()`.
* **Variável `V06004`:** *Valor do rendimento nominal mensal médio das pessoas responsáveis pelo domicílio*.
* **Variável `V06005`:** *Variância do rendimento nominal mensal*.
* **Malha vetorial de bairros:** `geobr::read_neighborhood(code_muni = "SP", year = 2022)`.

### Etapa 3: Prompt Estruturado e Implementação em R

Com os identificadores oficiais e o roteiro de storytelling definidos, o prompt de geração do código em R foi estruturado em quatro blocos (**Papel**, **Contexto**, **Instrução** e **Formato**), com base na composição de padrões (*Persona Pattern*, *Context Manager* e *Output Automator*/*Template*) proposta por **White et al. (2023)** e na anatomia de elementos de prompt (*Instrução*, *Contexto*, *Dados de Entrada* e *Indicador de Saída*) sistematizada por **Saravia (2022)**:

```text
[Papel]: 
Você é um cientista de dados especialista no Censo Brasileiro 2022 e na linguagem R 
(tidyverse, ggplot2 e dados espaciais com sf).

[Contexto]: 
Estamos desenvolvendo uma série de gráficos e mapas para um carrossel do Instagram 
do Observatório Econômico da Região Metropolitana de Piracicaba (RMP). Precisamos 
processar os dados oficiais de rendimento médio por bairro e gerar mapas infográficos 
limpos, modernos e com a identidade visual da Universidade de São Paulo (USP).

[Instrução]: 
Escreva duas funções modulares em R:
1. `processar_dados_renda_censo(codigo_muni, ano)`: Deve carregar os dados de 
   'ResponsavelRenda' via biblioteca `censobr`, filtrar pelo código do município, 
   extrair a variável de rendimento médio 'V06004', calcular a média por bairro/localidade 
   e ordenar decrescente.
2. `gerar_e_salvar_mapa_bairros(codigo_muni, dados_agrupados, ano)`: Deve carregar 
   a malha de bairros via `geobr::read_neighborhood`, destacar o Top bairros com maior 
   renda, calcular centroides na superfície (`st_point_on_surface`), calcular limites 
   geográficos (bounding box) e posicionar rótulos elegantes à esquerda e à direita do 
   mapa com setas (`geom_segment(arrow = ...)`), evitando que as linhas se cruzem sobre o polígono.
Use a paleta de cores institucional: Azul (#003366), Dourado (#FFC72C / #C59B27) e fundo suave (#EBF0F5).

[Formato]: 
Código em R pronto para Quarto Document (.qmd), documentado com comentários técnicos 
explicando cada bloco e configurado para salvar as imagens em 300 DPI na pasta './graficos_top5/'.
```

#### Ajustes realizados após a geração inicial:
* **Filtro de cobertura espacial:** Dos 24 municípios da RMP, apenas 4 possuem malha oficial de bairros disponível no `geobr` para 2022 (**Anhembi**, **Piracicaba**, **Rio Claro** e **Santa Gertrudes**), sendo filtrados dinamicamente via `name_muni %in% rpm`.
* **Tratamento de nulos e seleção:** Conversão explícita de tipos numéricos (`V06004`, `V06005`, `code_neighborhood`), fallback para `name_subdistrict` quando ausente e seleção dos 4 bairros de maior rendimento médio por município (`slice_head(n = 4)`).
* **Layout e exportação:** Posicionamento lateral dos rótulos ordenado por latitude (`Y`), aplicação da paleta institucional (`#003366`, `#C59B27`, `#EBF0F5`) e exportação em `8x8` polegadas a `300 DPI` em [`graficos_top5/`](graficos_top5/).

---

## 4. Resultados Obtidos

O pipeline implementado em [`roteiro_carrossel_rmp_renda.qmd`](roteiro_carrossel_rmp_renda.qmd) processou os microdados do Censo 2022 e gerou automaticamente os mapas dos bairros de maior rendimento médio nominal mensal para os municípios da RMP com malha de bairros no `geobr`:

### Piracicaba
![Mapa Top Bairros Piracicaba](graficos_top5/Piracicaba_2022_top5.png)

### Rio Claro
![Mapa Top Bairros Rio Claro](graficos_top5/Rio_Claro_2022_top5.png)

### Santa Gertrudes
![Mapa Top Bairros Santa Gertrudes](graficos_top5/Santa_Gertrudes_2022_top5.png)

### Anhembi
![Mapa Top Bairros Anhembi](graficos_top5/Anhembi_2022_top5.png)

---

## 5. Síntese dos Resultados do Experimento

* **Efeito da especificação prévia no prompt:** Enquanto o prompt genérico falhou no recorte geográfico e não produziu código ou mapa utilizável, a injeção explícita das variáveis oficiais (`ResponsavelRenda`, `V06004`, `V06005`) e das funções dos pacotes (`censobr`, `geobr`, `sf`[^7], `ggplot2`[^6]) permitiu gerar funções modulares executáveis sobre os microdados reais do IBGE.
* **Cobertura territorial observada:** O cruzamento automatizado identificou que, dos 24 municípios da RMP, 4 dispõem de polígonos oficiais de bairros no `geobr` em 2022 (Anhembi, Piracicaba, Rio Claro e Santa Gertrudes), evidenciando a importância da validação empírica da base antes de assumir cobertura regional completa.
* **Limitações visuais identificadas na saída:** Mesmo ordenando os rótulos por latitude nas bordas esquerda e direita, geometrias com bairros centrais próximos à borda oposta (como em Piracicaba e Santa Gertrudes) ainda apresentaram cruzamento pontual de setas sobre polígonos ou entre linhas, indicando que o refinamento cartográfico fino depende de ajuste manual ou algoritmos dedicados de roteamento de rótulos.

---

## 6. Estrutura do Repositório

```text
Mapeamento-Socioecon-mico-da-Regi-o-Metropolitana-de-Piracicaba-Censo-2022-em-R/
├── README.md
├── roteiro_carrossel_rmp_renda.qmd     # Pipeline completo em R / Quarto
├── graficos_top5/                      # Mapas gerados em 300 DPI (Piracicaba, Rio Claro, Santa Gertrudes, Anhembi)
├── imagens/                            # Figuras auxiliares (mapa da RMP e resposta de linha de base)
└── apresentacao/                       # Slides em LaTeX Beamer (.tex/.pdf) e roteiro complementar
```

---

## 7. Referências

1. **IBGE.** *Censo Demográfico 2022: Microdados e Agregados por Setores Censitários*. Rio de Janeiro: IBGE, 2024.
2. **KNAFLIC, Cole Nussbaumer.** *Storytelling with Data: A Data Visualization Guide for Business Professionals*. Hoboken: Wiley, 2015.
3. **PEREIRA, Rafael H. M. et al.** *censobr: An R package to download data from the Brazilian Population Census*. IPEA, 2024.
4. **PEREIRA, Rafael H. M. et al.** *geobr: Download Official Spatial Data Sets of Brazil*. IPEA, 2024.
5. **SARAVIA, Elvis.** *Prompt Engineering Guide*. DAIR.AI, 2022. Disponível em: [promptingguide.ai](https://www.promptingguide.ai).
6. **WHITE, Jules et al.** *A Prompt Pattern Catalog to Enhance Prompt Engineering with ChatGPT*. arXiv:2302.11382, 2023.
7. **WICKHAM, Hadley.** *ggplot2: Elegant Graphics for Data Analysis*. Springer-Verlag, 2016.

---

## 8. Glossário

[^1]: **IBGE:** Instituto Brasileiro de Geografia e Estatística.
[^2]: **Setor Censitário:** Unidade territorial de coleta e agregação dos dados censitários do IBGE.
[^3]: **RMP:** Região Metropolitana de Piracicaba, composta por 24 municípios paulistas.
[^4]: **Engenharia de Prompt:** Estruturação sistemática de instruções, contexto e restrições fornecidas a modelos generativos.
[^5]: **Alucinação:** Geração de informações, variáveis ou códigos inexistentes por um modelo generativo.
[^6]: **ggplot2:** Pacote de visualização de dados em R baseado na Gramática dos Gráficos.
[^7]: **sf:** Pacote em R (*Simple Features*) para manipulação de dados espaciais vetoriais.
[^8]: **censobr:** Pacote em R desenvolvido pelo IPEA para acesso aos microdados dos Censos do IBGE.
[^9]: **geobr:** Pacote em R para download das malhas territoriais oficiais do Brasil.
