# Casos de uso Completos

## **CDU01 - CRIA COMPETIÇÃO**

**Ator:** Usuário administrador da competição

**Garantia de sucesso:** Sistema garante que nova competição será criada

**Fluxo Principal** 
* Usuário administrador da competição informa a modalidade, numero de equipes e premiação
* Usuario informa que se trata de competição mata-mata
* Sistema exibe chaveamento e solicita que administrador cadastre as equipes
* Sistema solicita que administrador data do sorteio

**Fluxo altenativo**
* Se usuário informar que se trata de competição de pontos corridos, sistema exibe tabela da competição
* Se usuário não informar algumas das informações obrigatorias, exibir erro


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

**Garantia de sucesso:** representante da equipe devidamente auteticado

**Fluxo principal**
* Sistema exibe opção para inclusão dos membros da equipe, incluindo jogadores, comissão técnica e equipe médica
* Sistema exibe se a equipe já possui alguma pessoa cadastrada
* Representante prenche as informações solicitadas, incluindo, nome e função do membro da equipe
* Sistema solicita que representate da equipe confirme a inclusão do novo membro para que seja submetido a posterior validação pela
comissão do campeonato
* Sistema permite que novos membros sejam cadastrados até o limite definido, respeitando os limities de cada aréa de atuação do membro da equipe
* Sistema envia os dados cadastrados para validação e exibe status das solicitações de cadastramento (em processamento, aceito, recusado)

**Fluxo alternativo**
* Se o número mínimo de membros da equipe não for atingido, o sistema exibe erro


# Casos de uso Informais 

# Casos de uso Resumidos 