# Assistente de Planejamento com IA — Planner no Notion

> Projeto desenvolvido como atividade prática para demonstrar como um
> objetivo pode ser transformado em um plano de execução e acompanhado
> com o apoio de habilidades de IA (*AI Skills*).
>
> **Observação:** o cenário apresentado neste repositório é inteiramente
> fictício. A persona utilizada é Marina, e os dados não representam uma
> pessoa real.

## 1. Problema

Transformar um objetivo em ações concretas exige mais do que uma lista
de tarefas. É necessário organizar etapas, prazos, prioridades,
disponibilidade, obstáculos e critérios de sucesso. Além disso, depois
de iniciar a execução, é importante comparar o que foi planejado com o
que realmente aconteceu e decidir como ajustar o próximo ciclo.

O desafio deste projeto foi construir um Planner no Notion e utilizar
duas habilidades de IA para apoiar esses momentos:

-   **Planejamento:** transformar um objetivo em um plano de
    implementação estruturado.
-   **Acompanhamento:** revisar o progresso, identificar desvios e
    recomendar ajustes para o próximo ciclo.

## 2. Objetivo fictício utilizado

A demonstração utiliza o objetivo:

**"Conseguir a primeira vaga de analista de dados júnior."**

O cenário considera uma persona fictícia com trabalho administrativo em
período integral, conhecimento intermediário de Excel, conhecimentos
básicos de SQL, orçamento zero para cursos e disponibilidade aproximada
de 7 a 8 horas semanais.

O objetivo possui prazo definido para **09/06/2027** e critérios de
sucesso registrados no Planner:

-   Concluir um curso de SQL.
-   Publicar dois projetos no GitHub.
-   Enviar dez candidaturas por mês.
-   Realizar pelo menos três entrevistas até o prazo.

Esses dados foram criados exclusivamente para testar o funcionamento do
assistente.

## 3. Ferramentas e recursos utilizados

-   **Notion:** criação do Planner, páginas, bases de dados e relações.
-   **IA conversacional:** execução das habilidades, análise do contexto
    e geração das recomendações.
-   **ai-planning-strategist:** habilidade responsável por estruturar o
    plano de implementação.
-   **progress-review-strategist:** habilidade responsável por revisar o
    progresso e recomendar o próximo ciclo.

As habilidades foram utilizadas como fluxos de trabalho especializados.
A primeira grava seu resultado na base `AI Implementation Plans`; a
segunda apresenta a revisão no chat e, por padrão, não altera os
registros do Planner.

## 4. Estrutura do Planner

O Planner foi criado em uma página privada e separada do Planner
pessoal.

**Página:** [Planner de Exemplo (FICTÍCIO) --- Assistente de
Planejamento](https://app.notion.com/p/431f571eb4bd81a088b3ccc370cda5f5)

### Bases de dados

  ---------------------------------------------------------------------
  Base                               Finalidade
  ---------------------------------- ----------------------------------
  Objetivos                          Registrar o objetivo, seu
                                     contexto, prazo e critérios de
                                     sucesso.

  Plano de Ação                      Organizar tarefas, marcos,
                                     prioridades, prazos, status e
                                     esforço estimado.

  Rotina                             Registrar os blocos semanais
                                     disponíveis e relacioná-los às
                                     tarefas.

  Obstáculos                         Mapear riscos, probabilidade,
                                     impacto e planos alternativos.

  Acompanhamento                     Registrar revisões periódicas e o
                                     progresso observado.

  AI Implementation Plans            Armazenar os planos gerados pela
                                     `ai-planning-strategist`.
  ---------------------------------------------------------------------

As bases utilizam relações para conectar tarefas, rotina, obstáculos,
acompanhamentos e planos ao objetivo correspondente.

### Organização do Plano de Ação

As tarefas foram distribuídas em três marcos:

1.  **Fundamentos:** desenvolvimento da base de SQL.
2.  **Portfólio:** criação e publicação de projetos demonstráveis.
3.  **Candidaturas:** preparação do currículo, candidaturas e simulações
    de entrevista.

O Planner contém 12 tarefas fictícias, com propriedades de prioridade,
prazo, status e esforço estimado.

### Rotina e obstáculos

A rotina contém cinco blocos semanais, incluindo um bloco curto durante
o almoço como alternativa para semanas com horas extras.

Também foram cadastrados quatro obstáculos, cada um com probabilidade,
impacto e plano B. Isso permite que o planejamento considere limitações
reais do cenário, em vez de apresentar apenas uma sequência ideal de
tarefas.

### Visão geral do Planner

![Visão geral do Planner fictício no Notion](docs/images/01-planner-visao-geral.png)

### Objetivo e contexto

![Objetivo fictício e contexto da persona Marina](docs/images/02-objetivo-contexto.png)

### Bases e organização das tarefas

![Bases de dados e tarefas organizadas por marcos](docs/images/03-bases-e-plano-de-acao.png)

## 5. Habilidades de IA

### 5.1. ai-planning-strategist

**Responsabilidade:** transformar o objetivo em um plano de
implementação executável, considerando o contexto, os recursos
disponíveis, os marcos, as tarefas existentes e os obstáculos.

A habilidade também avalia onde a IA pode ajudar e onde a validação
humana é necessária.

**Execução realizada:**

-   Leitura do contexto do objetivo e das bases relacionadas.
-   Análise dos marcos e das tarefas já cadastradas.
-   Organização de recomendações por etapa.
-   Definição de oportunidades de uso da IA e respectivos limites.
-   Criação de prompts de apoio para estudo, análise de dados, revisão
    de portfólio, candidaturas e entrevistas.
-   Registro do resultado na base `AI Implementation Plans`.

**Resultado:** foi criada a página **"Plano de implementação ---
Primeira vaga de analista de dados júnior"**, vinculada ao objetivo da
Marina e marcada como **Em validação**.

Link direto: [Abrir plano de implementação no
Notion](https://app.notion.com/p/431f571eb4bd81a2a64ec6c0dda33377)

![Captura do plano de implementação gerado pela
ai-planning-strategist](docs/images/04-ai-planning-strategist.png)

### 5.2. progress-review-strategist

**Responsabilidade:** comparar o progresso registrado com o que havia
sido planejado, identificar obstáculos e recomendar ajustes para o
próximo ciclo.

A habilidade foi executada com foco na **Semana 2**, cujo registro
indicava duas de cinco tarefas concluídas.

**Principais pontos identificados:**

-   A Semana 2 estava registrada com 40% de conclusão.
-   Horas extras no trabalho prejudicaram dois períodos de estudo.
-   O bloco curto de almoço ainda não havia sido testado.
-   A seleção do dataset do primeiro projeto estava concluída.
-   O estudo dos módulos seguintes de SQL e o dashboard ainda precisavam
    de continuidade.

**Recomendações geradas:**

1.  Priorizar a conclusão dos módulos 3 e 4 de SQL.
2.  Testar o bloco de almoço como plano alternativo.
3.  Validar a pergunta de negócio e o dataset do primeiro projeto.
4.  Reduzir temporariamente o volume de exercícios para uma quantidade
    compatível com a disponibilidade.
5.  Manter a rotina atual, evitando aumentar a carga semanal.

**Resultado:** a revisão foi apresentada no chat, sem modificar tarefas,
prazos, status ou registros de acompanhamento no Notion.

![Captura da revisão de progresso realizada pela
progress-review-strategist](docs/images/05-progress-review-strategist.png)

## 6. Fluxo de funcionamento

O processo demonstrado pode ser resumido em duas etapas:

``` text
                 PLANNER NO NOTION
                        |
                        v
              Objetivo + Contexto
                        |
                        v
              ai-planning-strategist
                        |
                        v
             Plano de implementação
                        |
                        v
              AI Implementation Plans
                        |
                        v
              Execução das tarefas
                        |
                        v
              Registro do progresso
                        |
                        v
             progress-review-strategist
                        |
                        v
             Diagnóstico + Recomendações
                        |
                        v
              Próximo ciclo de execução
```

A primeira habilidade transforma o objetivo em um plano estruturado e
registra o resultado no Notion. A segunda utiliza os registros de
acompanhamento para analisar o andamento e sugerir ajustes.

## 7. Cuidados e validação humana

A IA atua como apoio ao planejamento e à tomada de decisão, não como
substituta da pessoa responsável pelo objetivo.

Foram considerados os seguintes cuidados:

-   Conferir prazos, status e informações antes de aceitar
    recomendações.
-   Não tratar sugestões da IA como fatos sem evidência.
-   Validar métricas e conclusões de projetos de dados diretamente nas
    fontes.
-   Não permitir que a IA invente experiências, competências ou
    resultados em currículos e candidaturas.
-   Não compartilhar credenciais ou informações pessoais desnecessárias.
-   Manter a revisão de progresso separada da alteração automática do
    Planner.

A `progress-review-strategist` foi utilizada em modo de recomendação: a
resposta foi entregue no chat e não houve alteração dos registros do
Planner.

A base de Acompanhamento registra o total de tarefas concluídas na
Semana 2, mas não associa individualmente cada tarefa àquela semana. Por
isso, a revisão considerou o percentual registrado e o contexto
disponível, sem presumir uma correspondência individual entre cada
tarefa e o período.

## 8. Resultado alcançado

A atividade demonstrou um fluxo de planejamento assistido por IA com
duas responsabilidades complementares:

-   Um Planner estruturado no Notion, com objetivo, tarefas, rotina,
    obstáculos e acompanhamento.
-   Uma habilidade que transforma o objetivo em um plano de
    implementação e registra o resultado em uma base própria.
-   Uma segunda habilidade que revisa o progresso e recomenda
    prioridades para o próximo ciclo, sem modificar os dados por padrão.

O resultado é um exemplo de como habilidades especializadas podem
trabalhar em conjunto com uma estrutura de organização, mantendo a
pessoa responsável no controle das decisões.

## 9. Como reproduzir a demonstração

1.  Criar uma página privada no Notion para o cenário fictício.
2.  Criar as bases de dados e as relações descritas neste documento.
3.  Cadastrar um objetivo com contexto, critérios de sucesso e prazo.
4.  Adicionar tarefas, marcos, rotina, obstáculos e registros de
    acompanhamento.
5.  Executar a `ai-planning-strategist` para gerar o plano e registrá-lo
    em `AI Implementation Plans`.
6.  Executar a `progress-review-strategist` com base em uma semana de
    acompanhamento.
7.  Conferir se a revisão foi apresentada sem alterações não autorizadas
    no Planner.
8.  Registrar a demonstração com capturas de tela.

------------------------------------------------------------------------

## 10. Estrutura do repositório

Depois de adicionar as capturas, o repositório pode ficar organizado
assim:

``` text
.
├── README.md
└── docs/
    └── images/
        ├── 01-planner-visao-geral.png
        ├── 02-objetivo-contexto.png
        ├── 03-bases-e-plano-de-acao.png
        ├── 04-ai-planning-strategist.png
        └── 05-progress-review-strategist.png
```

**Importante:** os arquivos de imagem precisam existir nesses caminhos
para que apareçam corretamente no GitHub. Se escolher outros nomes ou
pastas, atualize os caminhos nas referências de imagem deste README.
