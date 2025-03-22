# Tarefas
Nome   da Tarefa | Submeter Aluno
-- | --
Dados   de entrada | RA Aluno
Detalhamento   do paso a paso da tarefa: | 1. O Professor acessa o sistema na função Buscar Aluno e insere o RA do Aluno;    <br> 2. O Sistema verifica a existência do aluno e o status de matricula e   devolve a mensagem:  <br>   - Aluno está apto;   <br>  - Aluno não está disponível;  <br>   - Aluno tem uma Dependência;
Dados   de Saída: | Status do Aluno

Nome   da Tarefa | Submeter IC
-- | --
Dados   de entrada | Tema, Resumo, Palavras Chave e   PDF
Detalhamento   do paso a paso da tarefa: | 1. O Sitema recebe as   informações;  <br>   2. O Sistema criará o protocolo;  <br>   3. O Sistema enviará para a Secretaria e o Professor o protocolo;
Dados   de Saída: | Protocolo de criação

Nome   da Tarefa | Receber Iniciação
-- | --
Dados   de entrada | Tema IC
Detalhamento   do paso a paso da tarefa: | 1. O Sistema receberá o tema da   IC; <br>    2. O Sistema analizará o tema;   <br>  3. O Sistema buscará os Professores correlacionados ao tema;   <br> 4. O Sistema enviará os Professores correlacionados;
Dados   de Saída: | Professores correlacionados

Nome   da Tarefa | Selecionar Corretor
-- | --
Dados   de entrada | Professor Selacionado
Detalhamento   do paso a paso da tarefa: | 1. O Sistema recebe o   Professor;  <br>   2. O Sistema encontra as informações do Professor;  <br>   3. O Sistema envia o e-mail para o Professor com a Secretaria em cópia;
Dados   de Saída: | E-mail

Nome   da Tarefa | Enviar Resposta
-- | --
Dados   de entrada | Resposta
Detalhamento   do paso a paso da tarefa: | 1. O Professor loga no   Sistema; <br>    2. O Professor envia a resposta da possibilidade de correção; <br>    3. O Sistema recebe a resposta;  <br>   4. O Sistema atualiza a variável de Professor Corretor;   <br>  5. O Sistema atualiza o Coordenador;
Dados   de Saída: | Resposta ao Coordenador

Nome   da Tarefa | Visualizar Status
-- | --
Dados   de entrada | IC
Detalhamento   do paso a paso da tarefa: | 1. O Coordenador ou a Secretaria   loga no sistema;  <br>   2. O Usuário interage na IC que quer verificar Status;   <br>  3. O Sistema busca a IC;  <br>   4. O Sistema retorna o Status da IC;
Dados   de Saída: | Status da IC

