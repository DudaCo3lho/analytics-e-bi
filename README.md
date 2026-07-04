# Análise de Desigualdade Educacional com BI e Machine Learning
<p>
  Esse projeto tem como objetivo investigar (e demonstrar) como a desigualdade social e a desigualdade educacional influenciam uma na outra, e como ações governamentais, como o Prouni, tem impactado na democratização da educação no nosso país. Queremos responder as seguintes perguntas:
</p> 

-	O quanto a desigualdade social influencia a desigualdade educacional no país?

- A vulnerabilidade socioeconômica dita o sucesso acadêmico no ENEM?

-	Qual o impacto real e geográfico que políticas públicas de democratização, como o Prouni, têm na mitigação dessa barreira estrutural?

## Arquitetura e Tecnologia
### As Ferramentas utilizadas foram:
- Google Collab
- Power BI
- Base dos Dados
- Python
- SQL
- Pandas
- Scikit-Learn

### A Arquitetura
1.	Fontes de Dados: INEP (ENEM) + MEC(PROUNI) + IBGE(Estados);
2.	Processo ETL:

  	O processo ETL foi realizado em ambiente Google Colab, utilizando Python. Os dados do INEP e IBGE foram importados localmente, enquanto os microdados do Prouni foram extraídos via consulta SQL conectada ao projeto no Google Cloud.

  	Analytics e Machine Learning: No Google Colab, foi implementado o algoritmo de aprendizado não supervisionado K-Means via Scikit-Learn, para segmentar as escolas e estados em clusters de vulnerabilidade, criando perfis analíticos com base no INSE, notas e volume de bolsas.

4.	O pipeline em Python processa e exporta um arquivo estruturado final .csv, contendo a integração de todas as bases e a predição do modelo IA servindo como base única ao BI.
5.	Visualização e apresentação: Power BI, usado para consumir o arquivo gerado e construir os dashboards dinâmicos com indicadores estratégicos.

## Fontes dos Dados
<p>
  Os Dados .csv estados com códigos IBGE foi pego através do repositório comunitário: https://github.com/leogermani/estados-e-municipios-ibge/blob/master/estados.csv
  
  Os Microdados do ENEM por Escola através do site INEP: https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enem-por-escola 
  
  Dados do Prouni pelo site Base dos Dados: https://basedosdados.org/dataset/d2200639-0843-4960-99a2-f844df1fa3d1?table=6463b26b-a8dd-4fb5-895c-117f38dd566b

  Os Dados .csv estados e MICRODADOS_ENEM_ESCOLA estão disponíveis nos arquivos do repositório. O código .ipynb contém o acesso aos dados Prouni pela Base dos Dados
</p>

## Resultados Principais

<img width="963" height="542" alt="Captura de tela 2026-07-03 191935" src="https://github.com/user-attachments/assets/ab8dfe90-0616-4679-b298-f52987df998d" />

### Gráfico de Dispersão e Gráfico de Colunas
<p>
  No Gráfico de Dispersão, podemos ver os pontos colorindo escolas por Estado, mostrando a Média Geral do desempenho de cada uma no ENEM por Grupo do INSE, com 1 e 6 sendo dois extremos: mais vulnerável ao menos vulnerável. O Gráfico demonstra que escolas que se encaixam nos grupos socioeconômicos mais baixos obtiveram um pior desempenho no vestibular em comparação com as escolas em grupos mais altos.
</p>

<p>
  No Gráfico de Colunas, comparamos o desempenho da Média Geral do ENEM x Tipo Administrativo da Escola. Como imaginado, escolas particulares e federais (com as federais tendo as melhores médias) superaram escolas estaduais e municipais.
</p>

---

<img width="957" height="541" alt="Captura de tela 2026-07-03 192009" src="https://github.com/user-attachments/assets/c7d77e72-548a-4360-a51b-2c5bb0d22464" />

### Mapa e Gráfico de Dispersão com K-Means
<p>
  No Mapa, podemos ver o total de bolsas Prouni distribuídas ao redor do país, com maiores bolhas de concentração em regiões urbadas com grande densidade populacional.
</p>

<p>
  O Gráfico de Dispersão utilizando o Aprendizado de Máquina Não Supervisionado K-Means, com Clusters que separam três grupos de Vulnerabilidade (Alta Vulnerabilidade = Laranja, Média Vulnerabilidade = Azul Escuro e Elite Educacional = Azul Claro). Nele, utilizamos as variáveis Total de Bolsas Prouni e Média Geral do ENEM para verificar a distribuição de bolsas com base nos Clusters.

  O Grupo de Média Vulnerabilidade apresenta o maior número de bolsas conquistadas, o que já era esperado. A Elite Educacional apresenta maiores notas e independência do auxílio. O Gráfico aponta que o grupo de maior vulnerabilidade merece atenção e ações voltadas para sua inserção à conquista do benefício.
</p>

## Como Executar o Projeto
<p>
  Recomenda-se iniciar com o arquivo .ipynb no Google Colab, após baixar os arquivos .csv estado e MICRODADOS_ENEM_ESCOLA disponibilizados no repositório, já que eles foram lidos localmente. O processo do arquivo .ipynb cria o arquivo .csv dos Dados Finais utilizados para a visualização dos Dashboards no Porwer BI.
  
  O Arquivo .pbix com as visualizações já prontas também estão em anexo e seus resultados podem ser conferidos.
</p>


