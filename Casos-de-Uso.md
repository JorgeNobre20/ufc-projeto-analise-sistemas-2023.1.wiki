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

# Casos de uso Informais 

# Casos de uso Resumidos 