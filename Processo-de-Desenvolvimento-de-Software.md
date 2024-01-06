# Processo de Desenvolvimento de Software

Este documento descreve o processo de desenvolvimento de software adotado pela nossa equipe, incorporando práticas de DevSecOps e TDD (Test-Driven Development).

## Visão Geral do Processo

O processo de desenvolvimento segue um ciclo iterativo e abrangente, que começa desde a ideação até o lançamento e manutenção do software.

```mermaid
graph TD
    A[Início]
    A --> B[Ideação e Conceituação]
    B --> C[Planejamento e Análise de Requisitos Detalhada]
    C --> D[Avaliação de Riscos e Conformidade]
    D --> E[Design e Modelagem]
    E --> |Modelagem de Ameaças| F[Prototipagem e Design Iterativo]
    E --> |Design de Arquitetura| F
    E --> |Design de UI/UX| F
    F --> G[Desenvolvimento e Codificação]
    G --> H1[TDD para Testes Unitários]
    G --> H2[TDD para Testes de Integração]
    H1 --> I[Revisão de Código e QA]
    H2 --> I
    I --> J[Testes de Sistema]
    J --> |Testes de Aceitação do Usuário| K[DevSecOps e Segurança]
    J --> |Testes de Sistema| K
    K --> L[Configuração do Pipeline de CI/CD]
    L --> M[Deploy Automatizado e Entrega Contínua]
    M --> N[Monitoramento e Manutenção]
    N --> O[Feedback e Iteração Pós-Lançamento]
    O --> P[Documentação e Conhecimento]
    P --> Q[Gestão de Projeto]
    Q --> R[Feedback e Avaliação]
    R --> S[Planejamento de Descontinuação]
    S --> T[Próximo Ciclo]
```

## Fases do Processo

### 1. Ideação e Conceituação
Nesta fase inicial, ideias são geradas e conceitos preliminares são explorados. É um momento crucial para entender as necessidades do projeto e definir objetivos claros.

Neste passo, é fundamental identificar as necessidades e problemas que o software atende:
- Identificar o problema ou necessidade que o software pretende resolver, o que pode ter vindo de feedback de usuário, análise de mercado, inovações tecnológicas ou necessidades internas da organização.
- Realizar uma pesquisa de mercado ou na companhia para entender as necessidades dos usuários e identificar as lacunas nos produtos existentes, incluindo análise de concorrentes, tendências de mercado e potencial de mercado.

Também é importante, neste momento, reservar um tempo para a geração de ideias, que pode ser feito de algumas formas:
- Realizando sessões de brainstorming com a equipe e stakeholders. Podem ser incluídos usuários, se possível, gerando uma ampla variedade de ideias, mesmo que não sejam utilizadas, sem julgamentos ou críticas, apenas colocando à mesa.
- Realizar workshops com stakeholders e usuários para co-criar e/ou refinar as ideias. O objetivo é garantir que as necessidades dos usuários estejam no centro do processo de desenvolvimento.   

Analisar e Selecionar as ideias é o passo onde definiremos o que fará parte do software, fazemos isto com 3 passos:
- Analisando a viabilidade técnica, financeira e operacional de cada ideia. Isto inclui considerações sobre tecnologia, custo, recursos necessários e tempo de desenvolvimento.
- Priorizando as ideias com base em critérios como valor para o usuário, alinhamento com objetivos de negócios, inovação e diferenciação competitiva.
- Escolhendo as ideias mais promissoras para desenvolver mais detalhadamente. Em alguns casos, pode ser útil criar protótipos rápidos ou conceitos para testar a viabilidade.

Definir o conceito da aplicação:
- Transformar a ideia selecionada em um conceito claro. Isso deve incluir a definição de funcionalidades chave, público-alvo, objetivos do software e como ele se diferencia de produtos existentes.
- Criar storyboards ou wireframes para visualizar o conceito do software. Isso ajuda a entender o fluxo do usuário e as funcionalidades principais.


### 2. Planejamento e Análise de Requisitos Detalhada
Envolve a coleta e análise detalhada dos requisitos dos stakeholders. Os requisitos funcionais e não funcionais são documentados para formar a base do projeto.

Um fluxo de analise de requisitos modelo pode ser seguinda

```mermaid
graph TD
    B[Identificação dos Stakeholders]
    B --> C[Entrevistas e Reuniões]
    C --> D[Analise dos dados obtidos e documentos]
    D --> E[Documentação dos Requisitos]
    E --> F[Priorização dos Requisitos]
    F --> G[Criação de Personas para testes]
    G --> H[Validação dos Requisitos]
    H --> I[Revisões dos Requisitos e continuidade]
    I --> J[Definição das Ferramentas]
    J --> K[Definição da Comunicação]
    K --> L[Planejamento de Manutenção e Ajustes]
```

- Identificação dos Stakeholders: Identifique todas as partes interessadas no projeto, incluindo usuários finais, gerentes, equipe de TI e outras partes que possam influenciar ou ser afetadas pelo projeto, tanto positiva quanto negativamente.

- Entrevistas e Reuniões: Conduza entrevistas e reuniões com os stakeholders para entender suas necessidades e expectativas. Faça perguntas abertas para obter informações detalhadas.

- Análise dos Dados Obtidos e Documentos: Utilize diversas técnicas de elicitação de requisitos, como os dados obtidos nos passos anteriores, análise de documentos existentes, observação, questionários e workshops.

- Documentação dos Requisitos: Registre todos os requisitos coletados. Isso pode incluir requisitos funcionais (o que o software deve fazer), requisitos não funcionais (como desempenho, segurança, usabilidade) e restrições.

- Priorização dos Requisitos: Nem todos os requisitos têm a mesma importância. Trabalhe com os stakeholders para priorizar os requisitos, identificando o que é essencial, desejável ou opcional.

- Criação de Personas para Testes: Desenvolva personas para representar os diferentes tipos de usuários. Isso ajuda a entender melhor como eles interagem com o software e quais funcionalidades são mais importantes para eles.

- Validação dos Requisitos: Apresente os requisitos documentados aos stakeholders para garantir que todos os requisitos importantes foram capturados e estão corretos.

- Revisões dos Requisitos e Continuidade: Os requisitos podem mudar ao longo do tempo devido a mudanças nas necessidades dos negócios ou do mercado. Portanto, é importante revisar e atualizar os requisitos regularmente.

- Definição das Ferramentas: Defina as ferramentas adequadas, tanto para gerenciamento de requisitos como para manter o projeto.

- Definição da Comunicação: Garanta que haja uma comunicação efetiva e contínua entre a equipe de desenvolvimento e os stakeholders para evitar mal-entendidos e garantir que o produto final atenda às expectativas. Defina quem é responsável por cada informação, garanta que seja documentada em local organizado e defina o ChatOps para alertas e comunicação.

- Planejamento de Manutenção e Ajustes: Esteja preparado para fazer ajustes conforme necessário, pois novos requisitos podem surgir e outros podem se tornar obsoletos.


### 3. Avaliação de Riscos e Conformidade
Antes de prosseguir para o design e desenvolvimento, realizamos uma avaliação de riscos e verificamos a conformidade com regulamentações relevantes.4

Para garantir que todos os aspectos críticos sejam considerados e gerenciados de forma eficaz os passos abaixo são recomendados:
 
 ```mermaid
 flowchart TD
    A[Identificação de Requisitos de Conformidade] --> B[Avaliação de Riscos]
    B --> C[Análise de Impacto nos Negócios]
    C --> D[Desenvolvimento de Estratégias de Mitigação]
    D --> E[Implementação e Monitoramento]
    E --> F[Auditoria e Avaliação]
    F --> G[Documentação e Relatórios]
 ```

*Identificação de Requisitos de Conformidade:*
- Levantamento de Normas e Leis Aplicáveis: Identifique todas as normas, leis e regulamentações relevantes para o projeto, incluindo ISO Familia 27000, NIST, SOX, LGPD, GDPR, entre outras.

- Documentação de Requisitos Específicos: Liste os requisitos específicos de cada norma ou lei aplicável ao contexto do projeto.

*Avaliação de Riscos*
- Identificação de Ativos: Identifique todos os ativos que serão afetados pelo projeto (dados, sistemas, processos).

- Análise de Vulnerabilidades: Avalie os ativos para identificar vulnerabilidades potenciais ou existentes.

- Avaliação de Ameaças: Identifique ameaças que podem explorar essas vulnerabilidades.

- Determinação do Impacto: Avalie o impacto potencial de cada ameaça identificada.

*Análise de Impacto nos Negócios*
- Avaliação do Impacto Financeiro: Estime o impacto financeiro em caso de não conformidade ou falhas de segurança.

- Impacto na Reputação: Considere o impacto na reputação da empresa em casos de violação de dados ou não conformidade.

*Desenvolvimento de Estratégias de Mitigação*
- Definição de Controles: Estabeleça controles de segurança apropriados para mitigar riscos identificados.

- Plano de Resposta a Incidentes: Desenvolva um plano para responder a incidentes de segurança.

*Implementação e Monitoramento*
- Implementação de Controles: Implemente os controles de segurança.

- Monitoramento Contínuo: Monitore regularmente durante todo o projeto a eficácia dos controles e a aderência às normas.

*Auditoria e Avaliação*
- Auditorias Regulares: Realize auditorias periódicas durante todo o projeto para verificar a conformidade com as normas.

- Avaliação Contínua: Avalie continuamente os riscos e atualize as estratégias de mitigação conforme necessário.

*Documentação e Relatórios*
- Documentação Detalhada: Mantenha uma documentação completa das análises de risco, estratégias de mitigação e registros de auditorias.

- Relatórios para Stakeholders: Prepare relatórios regulares para stakeholders sobre o status da conformidade e gestão de riscos.

### 4. Design e Modelagem
Esta fase envolve a modelagem de ameaças, o design da arquitetura do software e o design da interface do usuário (UI/UX). Ela define a estrutura geral do sistema e como os usuários interagirão com ele.

Vamos detalhar cada parte deste processo:

*Processo de Design de Arquitetura de Software*

Compreensão dos Requisitos: 
* O que fazer: Analisar e entender o que o sistema precisa fazer e quais são as limitações (como orçamento e tempo).
* Por que é importante: Isso ajuda a garantir que a arquitetura atenda às necessidades do projeto e se encaixe nas condições existentes.

Definição de Objetivos e Restrições Arquiteturais: 
* O que fazer: Definir o que se espera alcançar com a arquitetura e considerar limitações técnicas como escalabilidade e segurança.
* Por que é importante: Garante que a arquitetura seja eficaz e viável, atendendo às expectativas do negócio e dos usuários.

Seleção de Estilo e Padrões Arquiteturais: 
* O que fazer: Escolher um modelo de organização para o software, como microserviços ou MVC (Model-View-Controller).
* Por que é importante: Facilita o desenvolvimento, manutenção e expansão futura do sistema.

Modelagem de Componentes: 
* O que fazer: Identificar e definir as diferentes partes do sistema e como elas interagem.
* Por que é importante: Ajuda a organizar o desenvolvimento e garante que todas as partes do sistema funcionem juntas de forma harmoniosa.

Análise e Validação: 
* O que fazer: Verificar se a arquitetura proposta atende aos requisitos e identificar possíveis problemas.
* Por que é importante: Previne erros e problemas no futuro, garantindo que o sistema seja construído corretamente desde o início.

Documentação da Arquitetura: 
* O que fazer: Documentar detalhadamente a arquitetura, incluindo desenhos e justificativas.
* Por que é importante: Facilita a comunicação dentro da equipe e serve como um guia durante o desenvolvimento.

Revisão e Feedback: 
* O que fazer: Compartilhar a arquitetura com outros membros da equipe para obter opiniões e sugestões.
* Por que é importante: Permite aprimorar a arquitetura com base em diferentes perspectivas e conhecimentos.

Prototipagem (Opcional): 
* O que fazer: Criar um modelo simplificado do sistema para testar aspectos da arquitetura.
* Por que é importante: Auxilia na identificação e resolução de problemas antes que o desenvolvimento completo comece.

Iteração e Melhoria: 
* O que fazer: Continuar refinando e ajustando a arquitetura ao longo do desenvolvimento.
* Por que é importante: Assegura que a arquitetura permaneça relevante e eficaz, mesmo com mudanças no projeto.

```mermaid
graph TD
    A[Interface do Usuário] -->|Solicitações de UI| B[Controlador]
    B -->|Lógica de Negócio| C[Serviço]
    C -->|Acesso a Dados| D[Banco de Dados]
    C -->|Integração Externa| E[APIs Externas]
    D -->|Armazenamento de Dados| F[Sistema de Arquivos/DB]
    E -->|Comunicação com Serviços Externos| G[Serviços de Terceiros]
```
Este diagrama ilustra a estrutura de um aplicativo web, mostrando a interação entre a interface do usuário, o controlador, os serviços, o banco de dados e as APIs externas. É uma representação simplificada e pode ser adaptada e expandida de acordo com as necessidades específicas do projeto.

*Processo de Design de Interface e Experiência de Usuário (UI/UX)*

Idealização
- Com auxílio das informações coletadas nos items anteriores providas dos feedbacks dos usuários, pesquisa de mercado e dos encontros com os stackholders, é necessário definir com clareza os objetivos do software. O que você vai criar e qual o problema resolve? 

Pesquisa
- Para entender melhor o problema, é necessário efetuar uma série de processos de pesquisa. Neste ponto, é possível abordar diversos tipos de abordagem para alinhar suas expectativas.
- Organize seus processos de criação usando uma timeline, documente de forma detalhada e mantenha organizadas as informações coletadas. Utilize de entrevistas com usuários, se possível, para um panorama mais completo do problema, mantenha se atento aos problemas e comportamentos dos usuários.
- Disponha-se de ferramentas como Mapa de Empatia e Pontos de dor do usuário. Essas ferramentas unidas a um universo amostral significativo, permite ampliar a visão a partir da maneira como o usuário se comporta, chegando assim à um resultado mais satisfatório para o consumidor.
- Para uma elucidação completa do público alvo, efetue pesquisas etnográficas que resultem em indicadores como idade, escolaridade, objetivos, dores, motivações e afinidade tecnológica, isso inclui quais são os aparelhos mais acessíveis ao público e sua afinidade com eles.
- Com os dados coletados, defina uma linha lógica de pensamento usando a metodologia de Jornada de Usuário, gerando um passo a passo para executar as tarefas que o software se propõe a resolver.
- Se possível, analise os concorrentes no seguimento para promover uma experiência que se adapte melhor ao seu público definido nos processos anteiores.
- Utilize de pesquisas qualitativas e quantitantivas para entender o problema sob vários aspectos.

Arquitetura da Informação
- Para pensar na arquitetura da informação e ergodesign é necessário criar priorizar quais informações serão relevantes na perspectiva do usuário. A ideia é diminuir o esforço cognitivo no processo de tomada de descisão.
- Utilize de Sitemaps para criar a vizualização do fluxo de dados, de usuários com diferentes permissões. Isso vai permitir entender o fluxo de ações de cada tipo de usuário no sistema, com permissionamentos e informações customizadas. Resumidamente, é uma forma de classificar que páginas e funcionalidades estarão dispostas a determinados níveis de usuário.
- Use User Flow (fluxo de usuário) para dispor em forma de diagrama o processo de cada funcionalidade, isso permite encontrar problemas lógicos e corrigi-los o mais cedo possível. Outra função do fluxo de usuário é apresentar aos desenvolvedores e stackholders como deve ser o caminho percorrido pelo usuário dentro da interface.

Wireframe
- Wireframes são esboços e representações gráficas de como a solução deve se parecer, podendo ser feito a mão, em papel, ou de forma digital.
- Devem ser feitas de forma simples, sendo uma maneira rápida de validar e testar as funcionalidades propostas nos processos anteriores.
- Não tenha apego por wireframes, faça e refaça quantas vezes for necessário para encontrar o meio mais viável para a solução.
- Wireframes podem ser de baixa, média, ou alta fidelidade. Wireframes de baixa fidelidade representam estruturas simples, como linhas e blocos, geralmente em preto e branco. Enquanto isso, wireframes de média fidelidade, possuem detalhes a mais, algumas cores e funcionalidades melhor definidas que podem ser incluídas no projeto final. Por fim, um wireframe de alta fidelidade é um trabalho que passou por uma maior renderização, tendo cores, tipografia e funcionalidades bem definidas e detalhadas. Um wireframe de alta fidelidade é o mais próximo de como se parecerá a aplicação real.
- Leve sempre em consideração acessibilidade e boas práticas, respeitando as eurísticas e mantendo o projeto saudável tanto para o projetista como para o usuário.
- Ferramentas como Figma, Whimsical, Marvel, Adobe XD podem auxiliar no processo de construção de wireframe.

Prototipação
- No processo de prototipação, wireframes de alta fidelidade se tornam demonstrações interativas que simula o uso real da aplicação, como deve parecer e como deve se comportar. O objetivo desse passo é que o designer possa conduzir testes mais próximos a realidade com o usuário, além de dar a perspectiva completa do funcionamento pro time de desenvolvimento.
- Ferramentas como InVision e Figma podem ser usadas para esse passo.

Teste
- Antes de começar o desenvolvimento, é importante por em prática Testes de Usabilidade. Testes de Usabilidade são maneiras de identificar como o usuário se comporta com a aplicação, é um passo importante para identificar problemas e propor melhorias. Observe e peça feedbacks aos usuários, utilize de reuniões, formulários e testes assistidos.
- Caso os testes apontem problemas, volte para o passo de wireframe na feature com problema em específico, e teste novamente para garantir que o problema foi solucionado.
- Ferramentas de teste como Google Forms, Miro e InVision são adequadas para esse processo.

Entrega e Iteração
- Uma vez revisado todo o processo, documente e alinhe as expectativas com o time de desenvolvimento, seja ativo e esteja disponível para responder as dúvidas.
- Design é um processo cíclico e de melhoria contínua, então novos problemas e funcionalidades surgirão para ser corrigidas e implementadas.

```mermaid
graph TD
    B[Início]
    B --> C[Idealização]
    C --> D[Pesquisa]
    D --> E[Arquitetura da Informação]
    E --> F[Wireframe]
    F --> G[Prototipação]
    G --> H[Testes]
    H --> I[Entrega]
    I --> J[Iteração]
    J --> K[Recomeça o ciclo]
```

*Processo de Modelagem de Ameaças*

A modelagem de ameaça é uma metodologia proativa e sistemática usada para identificar, avaliar e priorizar potenciais ameaças à segurança em sistemas de informação. Esse processo envolve o entendimento detalhado do sistema ou aplicação, incluindo sua arquitetura, funcionalidades, fluxo de dados e interações com outros sistemas ou usuários.

Durante a modelagem de ameaça, são identificados diferentes tipos de ameaças potenciais, como acesso não autorizado, exposição de dados, interrupção do serviço, entre outros. Essas ameaças são então avaliadas com base no seu impacto potencial e na probabilidade de ocorrência, o que permite priorizar as ações de mitigação.

O principal objetivo da modelagem de ameaça é antecipar e mitigar riscos antes que eles se concretizem, integrando a segurança no design e no desenvolvimento do sistema. Isso é alcançado por meio da criação de medidas de proteção, como políticas de segurança, controles técnicos e práticas de desenvolvimento seguro.

Em suma, a modelagem de ameaça é uma parte crítica do desenvolvimento seguro e da gestão de riscos em TI, permitindo que as organizações abordem proativamente as vulnerabilidades e fortaleçam a segurança de seus sistemas e aplicações.

Para fazer a modelagem de ameaça, siga os seguintes passos:

```mermaid
graph TD;
    A[1. Entender o Sistema] -->|Análise e Compreensão| B[2. Criar Representações do Aplicativo];
    B -->|Diagramação e Visualização| C[3. Identificar Ameaças];
    C -->|Uso de Modelos e Análise| D[4. Priorizar Ameaças];
    D -->|Avaliação de Impacto e Probabilidade| E[5. Desenvolver e Implementar Mitigações];
    E -->|Criação e Aplicação de Estratégias| F[6. Revisar e Ajustar];
    F -->|Revisão Periódica e Ajustes| G[Retorno ao Início];
    G --> A;
```

Entenda o que está sendo desenvolvido: Ter uma visão clara do sistema ajuda a identificar áreas potencialmente vulneráveis a ameaças
- Faça uma análise funcional para compreender bem as funçoes do sistema
- Identifique os componentes críticos, como servidores, banco de dados e interfaces com usuários
- Entenda o fluxo de dados, como toda informação se movimenta dentro do sistema.

Crie a representação do sistema: A representação gráfica do sistema facilita a identificação de pontos onde as ameaças podem ocorrer e ajuda a comunicar o design do sistema a outros
- Desenvolva diagramas de arquitetura, fluxogramas e esquemas de banco de dados
- Represente as interfaces ilustrando como o sistema interage com outros sistemas, redes ou usuários.

Identifique ameaças: Reconhecer potenciais ameaças à segurança do sistema é fundamental para o desenvolvimento de medidas de proteções eficazes
- Aplique modelos de ameaças como STRIDE para identificar tipos diferentes de ameaças
- Analise os riscos externos e internos considerando ameaças internas tambem como erros de software
- Utilize de ferramentas para design de ameaças, há varias no mercado que são pagas e também free como a OWASP Threat Dragon (https://owasp.org/www-project-threat-dragon/)

Priorize as ameaças: Avalie e classifique cada ameaça encontrada de acordo com a severidade e a probabildiade, assim a equipe de desenvolvimento pode se concentrar nas ameaças mais criticas, otimizando o uso de recursos
- Avalie o impacto determinando o potencial dano de cada ameaça.
- Avalie a probabilidade estimando quão provável é que cada ameaça ocorra.

Desenvolver e implementar mitigações: Crie e aplique estratégias para reduzir ou eliminar as ameaças identificadas para reduzir a exposição do sistema a riscos identificados, fortalecendo sua segurança.
- Desenvolva as soluções projetando soluções técnicas, como criptografia, autenticação e backups.
- Implemente controles aplicando medidas de segurança como firewalls, patches e políticas de acesso.

Revise e Reajuste: Desta forma você assegura que a modelagem de ameaça permaneça relevante e eficaz ao longo do tempo mantendo a segurança do sistema atualizada e eficiente frente às ameaças dinâmicas e em evolução.
- Revise periodicamente a modelagem de ameaça para novas vulnerabilidades ou mudanças no sistema.
- Ajuste continuamente modificando a abordagem de segurança conforme necessário para abordar novas ameaças ou mudanças tecnológicas.

### 5. Desenvolvimento e Codificação
Onde a codificação do software acontece. Aplicamos a metodologia TDD para garantir que o código seja robusto e testável desde o início.

#### TDD para Testes Unitários
Testes unitários são escritos antes do código para validar cada parte isoladamente.

#### TDD para Testes de Integração
Testes de integração são usados para garantir que diferentes módulos ou serviços funcionem bem em conjunto.

### 6. Revisão de Código e QA
Após o desenvolvimento, o código é revisado e passa por um rigoroso processo de garantia de qualidade.

### 7. Testes de Sistema
Realizamos testes de sistema abrangentes para verificar o comportamento e desempenho do sistema como um todo.

### 8. DevSecOps e Segurança
Integramos práticas de segurança em todas as fases do desenvolvimento, garantindo a segurança do sistema desde o início.

### 9. Configuração do Pipeline de CI/CD
Estabelecemos e configuramos o pipeline de integração e entrega contínua para automatizar o processo de lançamento.

### 10. Deploy Automatizado e Entrega Contínua
Automatizamos o deploy das aplicações nos ambientes de produção ou staging, visando rapidez e confiabilidade.

### 11. Monitoramento e Manutenção
Monitoramos o sistema em produção para garantir a sua saúde e desempenho, fazendo manutenções conforme necessário.

### 12. Feedback e Iteração Pós-Lançamento
Coletamos feedback dos usuários e iteramos o produto para melhorias contínuas.

### 13. Documentação e Conhecimento
Mantemos a documentação atualizada e compartilhamos conhecimento dentro da equipe.

### 14. Gestão de Projeto
Gerenciamos o projeto utilizando metodologias ágeis, adaptando-nos às mudanças e garantindo a entrega eficiente.

### 15. Feedback e Avaliação
Avaliamos o projeto regularmente para identificar áreas de melhoria e adaptar estratégias.

### 16. Planejamento de Descontinuação
Para projetos de longa duração, planejamos com antecedência a descontinuação do software.

### 17. Próximo Ciclo
Após a conclusão de um ciclo, o processo recomeça, incorporando os aprendizados e melhorias.

## Conclusão

Este processo de desenvolvimento é projetado para ser flexível e adaptável, garantindo que possamos responder efetivamente às mudanças de requisitos e desafios ao longo do projeto.

