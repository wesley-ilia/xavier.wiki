Aqui iremos apresentar a arquitetura de dados do Xavier.

A proposta inicial está descrita na figura abaixo.
É uma visão ampla que poderá ser alterada com o tempo durante o refinamento das atividades do projeto.

# Visão Geral da Arquitetura de Dados
![Arquitetura de Dados Xavier](https://docs.google.com/drawings/d/e/2PACX-1vRITPytE8sciamXG1fzBTbPd5EKMGULvaTA6Noua0PkFUyCA4XymCeyvmWeZk-MwHcMvtUKNFVXvTZC/pub?w=960&h=720)

# Componentes da Arquitetura

## Origem dos dados
O projeto será desenhado para receber dados de diferentes fontes de sistemas, tanto em relação a sua origem, como em relação ao seu formato.
Uma característica importante do projeto é que teremos algumas fontes não estruturadas ou semi-estruturadas que serão extraídas usando técnicas de web scrapping.

Com o tempo, poderemos também interagir com APIs de diferentes sistemas que também poderão fornecer dados para o sistema.

## Extração dos Dados

No primeiro instante, o foco será sobretudo na parte de extração de dados usando web scrapping.

A linguagem de programação será Python e a principal biblioteca usado para referência será o selenium.

Os scripts quando estiverem prontos serão executados usando o serviço AWS Lambda. A execução desses scripts será iniciada pelo serviço AWS CloudWatch.

## Data Lake

Os dados brutos serão armazenados em um bucket do serviço AWS S3. De preferência usando o formato parquet.
Caso não haja a disponibilidade ou inviabilidade de usar esse formato, poderá ser usado outros como .csv ou .json.

Os dados brutos serão regularmente analisado, limpos, transformados (processados) e então carregados em um banco de dados relacional usando o serviço AWS RDS.

O script de processamento desses dados serão executados usando o AWS Lambda que será iniciado por chamadas do AWS CloudWatch.

## Data Viz

Usaremos ferramentas como metabase ou kibana ou grafana para visualizar os dados que estão armazenados no banco de dados relacional.

Eventualmente, essa ferramenta pode evoluir para ser uma das interações dos usuários finais.


## Backend

Usaremos a biblioteca fastapi do python para desenvolver os endpoints que farão a interação com o banco de dados relacional.

O ambiente de deploy desse componente ainda está em aberto. Poderá ser um AWS Lambda ou AWS EC2 ou AWS EKS ou AWS API Gateway.

Dependerá muito da evolução e das descobertas do projeto.

O fastapi é simples e permite uma interação muito simples com banco de dados relacionais como MariaDB, Postgres, ou outros.

## Frontend

A definir.
Dependerá de experiência que iremos criar com os usuários.


## Advanced Analytics

A medida que o projeto conseguir coletar e organizar dados, eventualmente, poderemos encontrar um modelo de ML que possa gerar inteligência ao processo.

Se for o caso, poderemos fazer o deploy do modelo usando fastapi.