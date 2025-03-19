# UC-01 Submeter IC
<table border="1">
<tr>
    <td><b>Caso de Uso</b></td>
    <td><b>Descrição</b></td>
</tr>
<tr>
    <td>Identificador</td>
    <td>UC_01 Submeter IC</td>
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
    <td>Estar logado no sistema</td>
</tr>
<tr>
    <td>Pós-Condição</td>
    <td>Saberá se poderá fazer a iniciação</td>
</tr>
<tr>
    <td>Fluxo Principal</td>
    <td>
        1. O professor seleciona a opção de submeter IC<br>
        2. O sistema mostra formulário de preenchimento requerindo informações da IC e dos alunos que irão desenvolve-la<br>
        3. O professor preencher o formulário e o envia para o sistema clicando em enviar<br>
        4. O sistema irá analisar se os alunos estão aptos para desenvolver a IC<br>
        5. O sistema submete a IC em definitivo
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo</td>
    <td>
       Repete passos 1 ao 4 <br>
       5. O sistema detecta que algum aluno informado pelo professor não está apto para desenvolver IC <br>
       6. O sistema notifica o professor informando os alunos que estão aptos<br>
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
