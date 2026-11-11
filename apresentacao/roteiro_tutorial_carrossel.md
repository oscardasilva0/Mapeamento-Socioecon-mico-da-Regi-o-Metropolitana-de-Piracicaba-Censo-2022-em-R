<!--
================================================================================
REGISTRO DE USO DE INTELIGÊNCIA ARTIFICIAL E ESCOPO DO DOCUMENTO
================================================================================
Este documento relata o experimento prático de Engenharia de Prompt aplicada à
análise de dados reais do Censo Demográfico 2022 (IBGE), com apoio de Modelos de
Linguagem de Larga Escala (LLMs) para estruturação e revisão textual.

AUTOR: Oscar Da Silva Rodrigues
PROJETO: Observatório Econômico da Região Metropolitana de Piracicaba (RMP)
CURSO: Análise e Desenvolvimento de Sistemas (ADS)
================================================================================
-->

# Experimento: Engenharia de Prompt Aplicada à Análise e Visualização do Censo 2022 em R

> **Projeto:** Observatório Econômico da Região Metropolitana de Piracicaba (RMP)  
> **Tema:** Distribuição de Renda e Poder Aquisitivo Municipal (Censo IBGE 2022)  
> **Autor:** Oscar Da Silva Rodrigues  
> **Notebook de Referência:** [`roteiro_carrossel_rmp_renda.qmd`](../roteiro_carrossel_rmp_renda.qmd)  

---

## 1. Contexto e Objetivo do Experimento

Com a divulgação dos microdados de rendimento domiciliar por setor censitário[^2] e das malhas territoriais de bairros do Censo Demográfico 2022 pelo IBGE[^1], surgiu a demanda no Observatório Econômico da Região Metropolitana de Piracicaba (RMP)[^3] de processar esses dados e produzir mapas e gráficos de distribuição de renda para divulgação científica em redes sociais (Instagram e LinkedIn).

Como experimento técnico vinculado à graduação em Análise e Desenvolvimento de Sistemas (ADS), este trabalho documenta o desenvolvimento do pipeline de extração, geoprocessamento e visualização em R, avaliando o uso sistemático da **Engenharia de Prompt**[^4] em Modelos de Linguagem de Larga Escala (LLMs)[^5] desde a especificação do roteiro até a geração e validação do código final.

---

## 2. Premissa Metodológica: Especificação de Problemas vs. Implementação

No desenvolvimento de software e análise de dados, a escrita de código (em R, Python, SQL ou Java) corresponde apenas à etapa final de implementação. A qualidade do resultado depende da definição prévia de três elementos:

1. A pergunta analítica exata a ser respondida;
2. A identificação das fontes de dados e da documentação técnica oficial;
3. A decomposição do problema em etapas menores, sequenciais e verificáveis.

Sem essa especificação prévia, o uso de Modelos de Linguagem de Larga Escala tende a produzir código incompatível com os dados reais ou análises incorretas. Neste experimento, a Inteligência Artificial Generativa foi empregada como ferramenta auxiliar de implementação, subordinada à especificação técnica e à validação humana.

---

## 3. Funcionamento Técnico de Modelos de Linguagem (LLMs)

Modelos de Linguagem de Larga Escala (LLMs) não executam raciocínio lógico nem consultam implicitamente bases estatísticas externas: operam como **modelos estatísticos de predição sequencial de tokens**[^6]. Seu funcionamento pode ser resumido como:

$$\text{Entrada (Contexto)} \;\longrightarrow\; \text{Cálculo Estatístico de Probabilidade} \;\longrightarrow\; \text{Próximo Token Mais Provável}$$

Quando o comando de entrada carece de especificações técnicas (como nomes exatos de pacotes, tabelas e variáveis), o modelo preenche as lacunas com base em padrões estatísticos genéricos, gerando afirmações ou códigos inexistentes (**alucinação**[^7]).

---

## 4. Ferramentas Avaliadas e Critério de Validação

Durante o experimento, diferentes ferramentas baseadas em LLMs foram utilizadas conforme suas características operacionais:

| Ferramenta | Especialização Principal | Aplicação no Experimento |
| :--- | :--- | :--- |
| **Claude (Anthropic)** | Leitura de documentos extensos e geração de código estruturado. | Estruturação da sequência analítica e validação lógica do pipeline. |
| **ChatGPT (OpenAI)** | Geração rápida de texto e variações de estrutura. | Geração de alternativas de roteiro para divulgação em carrossel. |
| **Gemini (Google)** | Janela de contexto extensa e consulta à web. | Verificação cruzada com relatórios oficiais e metadados do IBGE. |
| **GitHub Copilot / Cursor** | Preenchimento contextual integrado à IDE. | Refatoração e escrita das funções em R (`ggplot2`[^8] e `sf`[^9]). |

### Critério de Controle e Validação Humana

Todo código e texto gerado por IA foi submetido à auditoria e depuração manual. A delegação passiva de geração de código ou análise compromete a confiabilidade estatística dos resultados, uma vez que apenas a revisão humana garante a aderência aos microdados oficiais, o tratamento correto de exceções espaciais e a justificativa metodológica das decisões adotadas.

---

## 5. Definição Operacional de Engenharia de Prompt

A **Engenharia de Prompt** consiste na técnica de estruturar, contextualizar e restringir as instruções fornecidas a um modelo generativo para reduzir a variabilidade probabilística da saída. Um prompt estruturado direciona o modelo a operar exclusivamente dentro do vocabulário técnico, das variáveis oficiais, do formato de saída e das restrições definidas pelo projeto.

---

## 6. O Experimento Prático: Pipeline do Censo 2022 para Carrossel

### Escopo Definido
* **Tema:** Rendimento domiciliar na Região Metropolitana de Piracicaba (RMP);
* **Base de dados:** Censo Demográfico 2022 (IBGE);
* **Formato de entrega:** Mapas e gráficos adaptados para carrossel no Instagram e LinkedIn.

![Mapa da Região Metropolitana de Piracicaba](../imagens/rpm.png)

### 6.1 Linha de Base: Prompt Não Estruturado ("Prompt Ingênuo")

Na primeira tentativa do experimento, foi submetido um comando genérico sem contexto técnico ou referência de variáveis:

```text
[Prompt Ingênuo]:
"Monte um mapa mostrando a renda dos municípios para fazer divulgação nas redes sociais."
```

![Saída gerada pelo prompt não estruturado](../imagens/resposta_erra_caht_gpt.png)

#### Falhas observadas na saída de linha de base:
1. O modelo gerou valores numéricos fictícios (**alucinação**);
2. Não utilizou os microdados oficiais do Censo 2022;
3. Produziu visualização em biblioteca inadequada e ilegível para a proporção de tela de redes sociais;
4. Desconsiderou a composição oficial dos 24 municípios da RMP.

---

## 7. Decomposição do Problema em 3 Etapas

Para corrigir as falhas da linha de base, o problema foi decomposto em três etapas sequenciais:

```mermaid
flowchart LR
    A["Demanda Bruta"] --> B["1. Roteiro Analítico"]
    B --> C["2. Dicionário de Dados"]
    C --> D["3. Código em R e Refinamento"]
```

---

### Etapa 1: Definição do Roteiro Analítico

Antes da implementação em R, definiu-se a estrutura informacional das peças visuais por meio do seguinte prompt:

> *"Atue como divulgador científico de dados. Com base na liberação do Censo 2022 sobre rendimento domiciliar na Região Metropolitana de Piracicaba (RMP), proponha **3 ideias diferentes de roteiro** para um carrossel no Instagram focado em engajamento regional e quebra de senso comum."*

Após avaliação técnica das três propostas geradas, selecionou-se uma sequência em 6 blocos:

1. **Bloco 1 (Capa):** Apresentação da pergunta central sobre a distribuição geográfica do alto poder aquisitivo na região, contrastando a cidade-polo com os demais municípios.
2. **Bloco 2 (Ranking de Proporção):** Comparação percentual de domicílios de alta renda, evidenciando municípios turísticos e de menor porte populacional em posição superior aos grandes centros em termos proporcionais.
3. **Bloco 3 (Comparação Temporal):** Evolução dos indicadores entre 2010 e 2022.
4. **Bloco 4 (Absoluto vs. Relativo):** Contraste entre o volume absoluto de pessoas e a densidade percentual no território urbano.
5. **Bloco 5 (Média vs. Mediana):** Distinção estatística entre rendimento médio (sensível a valores extremos) e rendimento mediano.
6. **Bloco 6 (Síntese Regional):** Relação entre a distribuição espacial da renda, a malha viária e a dinâmica econômica da RMP.

---

### Etapa 2: Levantamento do Dicionário de Dados e Documentação Oficial

Para impedir a alucinação de nomes de colunas e tabelas (como `renda_media` ou `salario_total`), realizou-se consulta prévia ao dicionário oficial do Censo 2022 e à documentação dos pacotes em R [`censobr`](https://github.com/ipeaGIT/censobr)[^10] e [`geobr`](https://github.com/ipeaGIT/geobr)[^11]:

* **Tabela oficial de rendimentos:** `dataset = "ResponsavelRenda"`.
* **Variável `V06004` (Descrição Oficial IBGE):** *Valor do rendimento nominal mensal médio das pessoas responsáveis pelo domicílio*.
* **Variável `V06005`:** *Variância do rendimento nominal mensal*.
* **Malha vetorial oficial dos bairros:** pacote `geobr`, função `read_neighborhood()`.

A injeção desses identificadores exatos no prompt eliminou erros de referência de esquema nas gerações subsequentes.

---

### Etapa 3: Geração de Código em R com Prompt Estruturado em 4 Pilares

Com o roteiro (Etapa 1) e os identificadores técnicos (Etapa 2) definidos, estruturou-se o prompt final em quatro componentes:
* **[Papel]:** Especialidade técnica atribuída ao modelo;
* **[Contexto]:** Objetivo do projeto e restrições de aplicação;
* **[Instrução]:** Especificação modular das funções e parâmetros;
* **[Formato]:** Estrutura de arquivo e padrão de saída esperados.

#### Prompt Estruturado Aplicado ao Notebook em R:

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

---

## 8. Intervenção Humana e Refinamento Pós-Geração

Embora o prompt estruturado tenha gerado a base funcional do script em segundos, o código não estava apto para publicação direta. Foram necessárias intervenções manuais em três frentes:

1. **Validação de Dados e Escopo:** Conferência dos valores agregados com a realidade socioeconômica dos municípios da RMP e filtragem das localidades válidas.
2. **Padronização Visual:** Aplicação consistente da paleta institucional (Azul USP `#003366` e Dourado `#FFC72C`/`#C59B27`), revisão textual dos títulos e ajuste tipográfico para legibilidade em telas móveis.
3. **Orquestração Técnica:** Ajustes nas bibliotecas espaciais (`sf`, `geobr`), correção manual/geométrica de posicionamento de rótulos para evitar sobreposição com polígonos urbanos e calibração da exportação em 300 DPI.

---

## 9. Resultados Obtidos

A execução do pipeline no notebook [`roteiro_carrossel_rmp_renda.qmd`](../roteiro_carrossel_rmp_renda.qmd) produziu as peças gráficas finais utilizadas na apresentação e divulgação:

### Card 1: Capa do Carrossel
![Slide 1 - Capa do Carrossel](../imagens/slide1_usp.png)

### Mapa de Renda dos Bairros (Piracicaba)
![Mapa Top Bairros Piracicaba](../graficos_top5/Piracicaba_2022_top5.png)

### Card 2: Ranking de Proporção Relativa
![Slide 2 - Gráfico de Proporção](../imagens/slide2_usp.png)

---

## 10. Conclusões do Experimento

Os resultados do experimento indicam que a aplicação estruturada de Engenharia de Prompt reduz o tempo de implementação inicial do código em R, mas sua eficácia depende diretamente da capacidade prévia do pesquisador ou desenvolvedor de:

1. Decompor o problema antes de acionar o modelo;
2. Consultar a documentação oficial e injetar os nomes exatos de pacotes, tabelas e variáveis (`censobr`, `geobr`, `ResponsavelRenda`, `V06004`);
3. Auditar, corrigir e validar estatisticamente e visualmente os resultados produzidos.

### Material Complementar de Estudo
* **Engenharia Avançada de Prompts para Todos** — Prof. Dr. Jules White (Universidade Vanderbilt / Parceria USP / Coursera): [Advanced Prompt Engineering for Everyone](https://www.coursera.org/organizations/c4c-universidade-de-sao-paulo-br/learn/advanced-prompt-engineering-for-everyone)

---

## 11. Referências Acadêmicas e Técnicas

1. **WHITE, Jules et al.** *A Prompt Pattern Catalog to Enhance Prompt Engineering with ChatGPT*. arXiv preprint arXiv:2302.11382, 2023.
2. **VASWANI, Ashish et al.** *Attention Is All You Need*. Advances in Neural Information Processing Systems (NeurIPS), 2017.
3. **JI, Ziwei et al.** *Survey of Hallucination in Natural Language Generation*. ACM Computing Surveys, 2023.
4. **PEREIRA, Rafael H. M. et al.** *censobr: An R package to download data from the Brazilian Population Census*. R package version 2024.
5. **PEREIRA, Rafael H. M. et al.** *geobr: Download Official Spatial Data Sets of Brazil*. R package version 2024.
6. **INSTITUTO BRASILEIRO DE GEOGRAFIA E ESTATÍSTICA (IBGE).** *Censo Demográfico 2022: Microdados e Agregados por Setores Censitários*. Rio de Janeiro: IBGE, 2024.
7. **WICKHAM, Hadley.** *ggplot2: Elegant Graphics for Data Analysis*. Springer-Verlag New York, 2016.

---

## 12. Glossário Técnico

[^1]: **IBGE:** Instituto Brasileiro de Geografia e Estatística, órgão governamental oficial responsável pelas pesquisas censitárias e geoespaciais no Brasil.
[^2]: **Setor Censitário:** Unidade territorial elementar de trabalho do IBGE para a coleta e agregação dos dados censitários.
[^3]: **RMP:** Região Metropolitana de Piracicaba, compreendendo 24 municípios do interior paulista.
[^4]: **Engenharia de Prompt:** Conjunto de técnicas sistemáticas para projetar e estruturar comandos e contextos para modelos de IA generativa.
[^5]: **LLM (Large Language Model):** Modelo de Linguagem de Larga Escala baseado em redes neurais profundas treinado para predição probabilística sequencial.
[^6]: **Token:** Fragmento atômico de texto (caractere, sílaba ou palavra) processado computacionalmente pelos modelos de linguagem.
[^7]: **Alucinação:** Geração de afirmações, códigos ou dados factualmente incorretos ou inexistentes por um modelo generativo.
[^8]: **ggplot2:** Biblioteca para a linguagem R desenvolvida por Hadley Wickham, baseada na Gramática dos Gráficos.
[^9]: **sf (Simple Features):** Pacote do ecossistema R que implementa o padrão ISO para manipulação computacional de dados espaciais vetoriais.
[^10]: **censobr:** Pacote em R desenvolvido pelo IPEA para download e tratamento dos microdados dos Censos do IBGE.
[^11]: **geobr:** Pacote em R que disponibiliza as malhas cartográficas oficiais de estados, municípios e bairros brasileiros.
