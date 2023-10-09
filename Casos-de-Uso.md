# Casos de uso Completos

## **CDU01 - CRIA COMPETIÇÃO**

**Ator:** Usuário administrador da competição

**Garantia de sucesso:** Sistema garante que nova competição será criada

**Fluxo Principal** 
* Usuário administrador da competição informa a modalidade, numero de equipes e premiação
* Usuário informa que se trata de competição mata-mata
* Sistema exibe chaveamento e solicita que administrador cadastre as equipes
* Sistema solicita que administrador data do sorteio

**Fluxo alternativo**
* Se usuário informar que se trata de competição de pontos corridos, sistema exibe tabela da competição
* Se usuário não informar algumas das informações obrigatórias, exibir erro


## **CDU02 - CADASTRAR EQUIPE NA COMPETIÇÃO**

**Ator:** Usuário administrador da competição

**Garantia de sucesso:** Garante que o administrador inclua nova equipe e autentique representante da equipe.

**Fluxo Principal** 
* Usuário administrador cadastra nova equipe na competição
* Usuário administrador cadastra dados do representante da equipe: nome e email
* Sistema cria a conta com as informações inseridas
* Sistema envia e-mail para representante da equipe com senha para primeiro acesso
 
**Fluxo Alternativo**
* Se os dados da equipe já existirem, exibir mensagem de erro
* Se representante já estiver vinculado a outra equipe, exibir mensagem de erro

## **CDU03 - CADASTRAR MEMBROS EQUIPE**

**Ator:** Representante da equipe 

**Garantia de sucesso:** representante da equipe devidamente autenticado

**Fluxo principal**
* Sistema exibe opção para inclusão dos membros da equipe, incluindo jogadores, comissão técnica e equipe médica
* Sistema exibe se a equipe já possui alguma pessoa cadastrada
* Representante preenche as informações solicitadas, incluindo, nome e função do membro da equipe
* Sistema solicita que o representante da equipe confirme a inclusão do novo membro para que seja submetido a posterior validação pela
comissão do campeonato
* Sistema permite que novos membros sejam cadastrados até o limite definido, respeitando os limites de cada área de atuação do membro da equipe
* Sistema envia os dados cadastrados para validação e exibe status das solicitações de cadastramento (em processamento, aceito, recusado)

**Fluxo alternativo**
* Se o número mínimo de membros da equipe não for atingido, o sistema exibe erro

## **CDU04 - GERAÇÃO AUTOMÁTICA DE PARTIDAS:**

**Ator:** Usuário administrador do campeonato

**Garantia de sucesso:** O sistema gera partidas de acordo com as regras do campeonato

**Fluxo principal** 
* O administrador do campeonato seleciona a opção "Gerar Partidas" para o campeonato em questão
* O sistema exibe uma lista de times ou participantes inscritos no campeonato
* O administrador do campeonato define os critérios de geração de partidas
* O sistema utiliza os critérios definidos para criar automaticamente as partidas
* O sistema gera um cronograma de partidas com datas, horários e locais para cada jogo, levando em consideração as restrições de disponibilidade dos participantes e locais de jogo.
* O administrador do campeonato revisa o cronograma de partidas gerado pelo sistema para garantir que esteja correto e atenda às necessidades do campeonato.

**Fluxo alternativo**
* Se houver algum conflito na geração de partidas devido à disponibilidade de times ou locais, o sistema notificará o administrador do Campeonato e permitirá que ele ajuste manualmente as datas, horários ou locais das partidas afetadas
* Se o administrador do campeonato identificar algum erro no cronograma de partidas, ele terá a opção de editar manualmente as partidas ou os detalhes das partidas no sistema para corrigir qualquer problema

## **CDU05 - GESTÃO DE PREMIAÇÃO:**

**Ator:** Usuário administrador do campeonato 

**Garantia de sucesso:** O sistema deve permitir que o administrador do campeonato defina e gerencie as premiações, garantindo que as premiações sejam corretamente configuradas e distribuídas aos vencedores do campeonato

**Fluxo principal**
* O administrador do campeonato seleciona a opção "Gestão de Premiação"
* O sistema exibe uma lista de campeonatos registrados no sistema
* O administrador seleciona o campeonato para o qual deseja gerenciar as premiações
* O administrador seleciona a opção "Configurar Premiação" para o campeonato selecionado
* O sistema permite que o administrador adicione, edite ou exclua categorias de premiação
* O administrador define os critérios de elegibilidade para cada categoria de premiação, como a posição final da equipe no campeonato ou o desempenho individual dos jogadores
* O administrador atribui prêmios específicos a cada categoria, como troféus, medalhas, dinheiro ou prêmios personalizados
* O sistema registra as premiações configuradas e as torna visíveis para os participantes do campeonato

**Fluxo alternativo**
* Se o administrador selecionar a opção "Visualizar Premiações", o sistema exibirá uma lista das premiações configuradas para o campeonato, permitindo ao administrador revisar as informações existentes
* Se o administrador não definir critérios de elegibilidade para uma categoria de premiação, o sistema exibirá uma mensagem de erro e impedirá que o administrador salve a configuração até que critérios apropriados sejam definidos

# Casos de uso Informais 
## **CDU06 - Cadastrar-se como jogador**

- O usuário que deseja se cadastrar como jogador entra na área de cadastro de jogador, informa nome, email, senha e foto de perfil. Após isso, um e-mail de confirmação de cadastro é enviado e o usuário só terá sua conta validada após fazer essa confirmação. Caso o email que o usuário digitou já esteja em uso por outro usuário, o sistema informa que o email já está em uso.

## **CDU07 - Listar times do jogador**

- Após se autenticar no sistema, o jogador entra em uma área específica que lista todos os times em que é integrante. Caso o jogador não participe de nenhum time, o usuário deverá ser alertado sobre isso.

## **CDU08 - Negar solicitação de participação no time**

- Após se autenticar no sistema, o jogador acessa a área de solicitações de participação e vê detalhes sobre o time no qual foi incluído. Nessa mesma área junto com as detalhes do time deve ser mostrado a opção "Rejeitar Solicitação", após selecionar essa opção e informar o motivo da rejeição, um email deve ser enviado ao representante da equipe informando a rejeição de ingresso no time e também o motivo.


## **CDU09 - Remover partição do time em uma competição**

- O administrador da competição entra na área de competições, seleciona a competição desejada, seleciona o time que deseja remover da competição, informa o motivo e faz a solicitação de remoção. Após isso, o representante da equipe é notificado sobre o motivo da solicitação de remoção da participação e confirma a remoção tal que o time é removido totalmente da competição e todos os membros da equipe são notificados sobre o motivo da remoção.

# Casos de uso Resumidos 
## **CDU10 - Exibir status das competições**

*  Seleciona-se a aba de status de competições
*  Sistema exibe as competições em andamento e as recém finalizadas
*  Caso o usuário esteja logado, sistema exibe opção de filtro para competições em que o usuário esteja participando
*  Seleciona-se uma das competições 
*  Sistema exibe características do andamento da competição, resultados de rodadas, eliminados etc.

## **CDU11 - Mudanças na competição**

*  Usuário administrador da competição seleciona aba de edição de características da competição
*  Usuário efetua mudanças no andamento da competição, como, cancelamento, adiamento, outro chaveamento etc.
*  Usuário informa o motivo das mudanças
*  Sistema solicita confirmação para efetuar as mudanças
*  Sistema envia e-mail para todos os participantes do motivo e das mudanças efetuadas

## **CDU12 - Competição finalizada**

*  Competição em andamento teve um fim
*  Sistema envia e-mail para os participantes da mesma, informando sua colocação e os vencedores

## **CDU13 - Visualizar Estatísticas da Competição**

*  O usuário pode selecionar uma competição específica na aba de status das competições.
*  O sistema exibe estatísticas detalhadas da competição, como média de pontos por partida, número de punições, maiores pontuadores individuais, entre outros dados relevantes.
* Isso permite aos usuários acompanhar o desempenho das equipes e jogadores ao longo da competição.
