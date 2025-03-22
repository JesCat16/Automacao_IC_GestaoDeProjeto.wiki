
<img width="709" alt="image" src="https://github.com/user-attachments/assets/1b5daab4-8515-4827-b4a7-22822497890f" />


# UC-01 Verificar Aluno
<table border="1">
<tr>
    <td><b>Caso de Uso</b></td>
    <td><b>Descrição</b></td>
</tr>
<tr>
    <td>Identificador</td>
    <td>UC_01 Verificar Aluno</td>
</tr>
<tr>
    <td>Função</td>
    <td>Verificar alunos para realizarem uma IC</td>
</tr>
<tr>
    <td>Atores</td>
    <td>Professor</td>
</tr>
<tr>
    <td>Pré-Condição</td>
    <td>Estar logado no sistema</td>
</tr>
<tr>
    <td>Pós-Condição</td>
    <td>Saberá se alunos submetidos estão aptos para realizarem uma IC</td>
</tr>
<tr>
    <td>Fluxo Principal</td>
    <td>
        1. O professor seleciona a opção de submeter alunos<br>
        2. O sistema mostra formulário de preenchimento requerendo informações dos alunos que irão desenvolver a IC<br>
        3. O professor preencher o formulário e o envia para o sistema clicando em enviar<br>
        4. O sistema irá analisar se os alunos estão aptos para desenvolver a IC<br>
        5. O sistema verifica se os alunos tem alguma pendência<br>
        6. O sistema informa o professor que os alunos estão aptos e habilita a opção de submeter IC<br>
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo</td>
    <td>
       Repete passos 1 ao 4 <br>
       5. O sistema detecta que algum aluno informado pelo professor não está apto para desenvolver IC <br>
       6. O sistema notifica o professor informando os alunos que não estão aptos<br>
       7. O sistema requere novos alunos para o professor<br>
       Retorna para o passo 3 <br>
    </td>
</tr>
<tr>
    <td>Fluxo de Exceção</td>
    <td>
        Repete passos 1 ao 4 <br>
        5. O sistema detecta que algum aluno informado pelo professor não está cadastrado no banco de dados <br>
        6. O sistema notifica o professor informando que algum aluno informado por ele não está cadastrado <br>
        7. O sistema requere novos alunos para o professor<br>
       Retorna para o passo 3 <br>
    </td>
</tr>
</table>


***

# UC-02 Submeter IC
<table border="1">
<tr>
    <td><b>Caso de Uso</b></td>
    <td><b>Descrição</b></td>
</tr>
<tr>
    <td>Identificador</td>
    <td>UC_02 Submeter IC</td>
</tr>
<tr>
    <td>Função</td>
    <td>Submeter uma iniciação científica para aprovação</td>
</tr>
<tr>
    <td>Atores</td>
    <td>Professor</td>
</tr>
<tr>
    <td>Pré-Condição</td>
    <td>Estar logado no sistema e ter verificado alunos aptos para IC</td>
</tr>
<tr>
    <td>Pós-Condição</td>
    <td>Saberá se poderá fazer a IC</td>
</tr>
<tr>
    <td>Fluxo Principal</td>
    <td>
        1. O professor seleciona a opção de submeter IC<br>
        2. O sistema mostra formulário de preenchimento requerendo informações da IC<br>
        3. O professor preencher o formulário e o envia para o sistema clicando em enviar<br>
        4. O sistema gera o protocolo da IC com os dados inseridos pelo professor e alunos verificados anteriormente<br>
        5. O sistema informa o professor que a IC foi aprovada para desenvolvimento e envia o protocolo para a secretaria<br>
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo</td>
    <td>
        Não há fluxo alternativo
    </td>
</tr>
<tr>
    <td>Fluxo de Exceção</td>
    <td>
        Não há fluxo de exceção
    </td>
</tr>
</table>


***

# UC-03 Visualizar status das ICs
<table border="1">
<tr>
    <td><b>Caso de Uso</b></td>
    <td><b>Descrição</b></td>
</tr>
<tr>
    <td>Identificador</td>
    <td>UC-03 Visualizar status das ICs</td>
</tr>
<tr>
    <td>Função</td>
    <td>Visualizar quais são os status de todas as ICs</td>
</tr>
<tr>
    <td>Atores</td>
    <td>Coordenador de Iniciação Científica ou Secretaria</td>
</tr>
<tr>
    <td>Pré-Condição</td>
    <td>Atores precisam estar logados no sistema e deve existir pelo menos uma IC ativa</td>
</tr>
<tr>
    <td>Pós-Condição</td>
    <td>Atores saberão qual status de cada uma das ICs</td>
</tr>
<tr>
    <td>Fluxo Principal</td>
    <td>
        1. O Coordenador ou Secretaria seleciona a opção de verificar status<br>
        2. O sistema mostra todas as IC e seus status<br>
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo</td>
    <td>
        Repete passos 1 e 2
        3. O Coordenador ou Secretaria seleciona uma IC específica<br>
        4. O sistema busca a IC e mostra mais informações sobre o status da IC<br>
    </td>
</tr>
<tr>
    <td>Fluxo de Exceção</td>
    <td>
        Não há fluxo de exceção.
    </td>
</tr>
</table>


***

# UC-04 Selecionar professor revisor
<table border="1">
<tr>
    <td><b>Caso de Uso</b></td>
    <td><b>Descrição</b></td>
</tr>
<tr>
    <td>Identificador</td>
    <td>UC_04 Selecionar professor revisor</td>
</tr>
<tr>
    <td>Função</td>
    <td>Selecionar professor para revisar submissão de iniciação e os seus relatórios após sistema apontar professores mais compatíveis com tema da IC</td>
</tr>
<tr>
    <td>Atores</td>
    <td>Coordenador de Iniciação Científica</td>
</tr>
<tr>
    <td>Pré-Condição</td>
    <td>Coordenador precisa estar logado no sistema e deve existir pelo menos uma IC sem professor revisor</td>
</tr>
<tr>
    <td>Pós-Condição</td>
    <td>Professor escolhido receberá proposta de revisão</td>
</tr>
<tr>
    <td>Fluxo Principal</td>
    <td>
        1. O Coordenador acessa proposta de IC<br>
        2. O sistema mostra os professores mais compatíveis com o tema da IC<br>
        3. O Coordenador irá escolher uma das opções de professores para revisar a IC<br>
        4. O sistema irá enviar a proposta para o professor e aguardará resposta<br>
        5. O professor aceita a proposta<br>
        6. O sistema informa ao Coordenador que o professor aceitou a proposta
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo</td>
    <td>
        Repete passos 1 a 4
        5. O professor recusa a proposta<br>
        6. O sistema informa ao Coordenador que o professor recusou a proposta<br>
        7. O sistema requere novo professor<br>
        Retorna ao passo 3
    </td>
</tr>
<tr>
    <td>Fluxo de Exceção</td>
    <td>
        Não há fluxo de exceção.
    </td>
</tr>
</table>


# UC-05 Enviar resposta sobre proposta de correção
<table border="1">
<tr>
    <td><b>Caso de Uso</b></td>
    <td><b>Descrição</b></td>
</tr>
<tr>
    <td>Identificador</td>
    <td>UC-05 Enviar resposta sobre proposta de correção</td>
</tr>
<tr>
    <td>Função</td>
    <td>Professor informa se aceita ou não a proposta de correção da IC</td>
</tr>
<tr>
    <td>Atores</td>
    <td>Professor</td>
</tr>
<tr>
    <td>Pré-Condição</td>
    <td>Professor ser escolhido para revisar uma IC</td>
</tr>
<tr>
    <td>Pós-Condição</td>
    <td>Professor envia resposta</td>
</tr>
<tr>
    <td>Fluxo Principal</td>
    <td>
        1. O sistema envia e-mail com a proposta de revisão para o professor<br>
        2. O sistema aguarda resposta do professor<br>
        2. O professor recebe proposta de IC pelo e-mail<br>
        3. O professor acessa e loga no sistema<br>
        4. O professor acessa IC<br>
        5. O sistema mostra proposta de correção para o professor<br>
        6. O professor verifica a proposta e envia sua resposta<br>
        7. O sistema informa ao professor que a resposta foi enviada
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo</td>
    <td>
        Repete passo 2
        3. O sistema verifica que o professor não respondeu dentro de uma semana e reenvia o e-mail para o professor<br>
        Retorna ao passo 2
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo 1</td>
    <td>
        Repete passos 2<br>
        3. O sistema verifica que o professor não respondeu dentro de um mês<br>
        4. O sistema envia e-mail avisando professor que a proposta de revisão foi cancelada
    </td>
</tr>
<tr>
    <td>Fluxo de Exceção</td>
    <td>
        Não há fluxo de exceção.
    </td>
</tr>
</table>


***
