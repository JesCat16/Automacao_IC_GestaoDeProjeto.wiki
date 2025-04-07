# Backlog

**História de Usuário**

ID | Descrição | Prioridade
-- | -- | --
H1 | Como professor, quero cadastrar   ICs novas no sistema de cadastramento para que seja enviado para o   Coordenador de Iniciação Científica para avaliação | Média
H2 | Como Coordenador, quero   visualizar as opções de professores disponíveis para poder avaliar a IC para   que seja enviado para um professor condizente para avaliação | Alta
H3 | Como Secretaria e Coordenação, quero poder   visualizar, com maior facilidade, o status atual de todas as iniciações científicas de forma facilitada para que consiga fazer o Coordenador e a Secretaria ter um feedack mais rápido quanto ao status e pendências | Alta
H4 | Como Coordenador e Secretaria,   quero poder filtrar as informações de acordo com o tempo de pendência para   poder visualizar o atraso no envio com mais facilidade e cobrar com mais   facilidade | Baixa
H5 | Como Professor, quero visualizar   a disponibilidade do aluno para realizar a IC por causa de algum status   negativo que possa impedir de realizar a pesquisa para poder visualizar   quaisquer restrições antes de cadastrar. | Alta





**Critério de Aceitação**




ID | Descrição | Dado | Quando | Então
-- | -- | -- | -- | --
H1 | Como professor, quero cadastrar   ICs novas no sistema de cadastramento para que seja enviado para o   Coordenador de Iniciação Científica para avaliação | Dado que o Professor esteja   logado no sistema | Ele cadastra uma IC | É enviada para o Coordenador de   Iniciação Científica
H2 | Como Coordenador, quero   visualizar as opções de professores disponíveis para poder avaliar a IC para   que seja enviado para um professor condizente para avaliação | Dado que o Coordenador esteja   logado no sistema | Ele visualiza as opções de   professores disponíveis | Ele escolhe o professor que mais   se encaixa
H3 | Como Secretaria e Coordenação, quero poder   visualizar, com maior facilidade, o status atual de todas as iniciações   científicas de forma facilitada para que consiga fazer o Coordenador tenha um   feedack mais rápido quanto ao status | Dado que a Secretaria ou a Coordenação esteja logado no sistema | Ela visualiza as informações de   status das ICs cadastradas | Consiga dar o feedback com mais   facilidade e rapidez
H4 | Como Coordenador e Secretaria,   quero poder filtrar as informações de acordo com o tempo de pendência para   poder visualizar o atraso no envio com mais facilidade e cobrar com mais   facilidade | Dado que o Coordenador e a   Secretaria esteja logado no sistema | Eles visualizarem os status das   ICs cadastradas | Consiga filtrar de acordo com o   tempo de pendência
H5 | Como Professor, quero visualizar   a disponibilidade do aluno para realizar a IC por causa de algum status   negativo que possa impedir de relizar a pesquisa para poder visualizar   quaisquer restrições antes de cadastrar. | O professor esteja cadastrando   uma IC | Ele for cadastrar o aluno | Mostra se há alguma restrição


***

# Pontos de UC

UC | UC-01 Verificar Aluno | Justificativa
-- | -- | --
Tipo de interação | 5 | Possui interação com o usuário via UI e se comunicar via rede com API do banco de dados
Regras de negócio | 2 | Contém 2 regras: Professor precisa estar logado e alunos informados precisam estar aptos para realizar IC
Entidades | 1 | Aluno
Tipo de manipulação | 1 | Leitura do Status do aluno
Total | 9 

UC | UC-02 Submeter IC | Justificativa
-- | -- | --
Tipo de interação | 5 | Possui interação com o usuário via UI e se comunicar via rede com API do banco de dados
Regras de negócio | 2 | Contém 2 regras: estar logado no sistema e alunos informados precisam estar aptos para realizar IC
Entidades | 1 | IC
Tipo de manipulação | 2 | Escrita do banco de dados para registro do protocolo da IC
Total | 10 

UC | UC-03 Visualizar status das ICs | Justificativa
-- | -- | --
Tipo de interação | 5 | Uso de Interface Gráfica e se comunicar via rede com API do banco de dados
Regras de negócio | 2 | Contém regras: Estar logado no sistema e existir pelo menos uma IC ativa
Entidades | 1 | IC
Tipo de manipulação | 1 | Leitura dos status das ICs
Total | 9 

UC | UC-04 Selecionar professor | Justificativa
-- | -- | --
Tipo de interação | 5 | Uso de Interface Gráfica, se comunicar via rede com API do banco de dados, se comunicar via rede com API do Lattes
Regras de negócio | 2 | Contém: Estar logado e ter IC cadastrada sem professor revisor
Entidades | 2 | Professor e IC
Tipo de manipulação | 3 | Atualiza a variável de professor corretor no protocolo da IC
Total | 12

UC | UC-05 Enviar resposta sobre proposta de correção | Justificativa
-- | -- | --
Tipo de interação | 5 | Uso de Interface Gráfica, se comunicar via rede com API do banco de dados
Regras de negócio | 2 | Contém 2 regras: Estar logado e professor precisa ter sido escolhido pelo coordenador
Entidades | 1 | IC
Tipo de manipulação | 3 |  Atualiza a variável de professor corretor no protocolo da IC
Total | 11

# Estimativa baseada em PUC

Caso de Uso | Tipo de Interção | Regras de negócio | Entidades | Tipos de Manipulação | Total PNAs | Coeficiente | PA | DA | PUC
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
UC-01 | 5 | 2 | 1 | 1 | 9 | 1 | 9 | 18 | 4,5
UC-02 | 5 | 2 | 1 | 2 | 10 | 1 | 10 | 18 | 5
UC-03 | 5 | 2 | 1 | 1|9|1|9|18|4,5
UC-04 | 5 | 2 | 2 | 3 | 12 | 1 | 12 | 18 | 6
UC-05 | 5|2|1|3|11|1|11|18|5,5

**Total PUC = 25,5**

# Calculos de esforço, prazos e custos
### PUC =  20h/puc 
TOTAL DE HORAS = 510 HORAS
### Jornada =  8 horas\dia
TOTAL DE DIAS = 64 DIAS 
### Valor hora = R$ 70,00 
TOTAL DE HORAS = R$ 35700,00


***


# Cronograma e quadro Kanbam

## Cronograma
![image](https://github.com/user-attachments/assets/3f3ac550-4db5-4a94-9545-f2e44808409a)
![image](https://github.com/user-attachments/assets/37414aaa-319b-4a48-ba88-b045735710b0)
## Custos
![image](https://github.com/user-attachments/assets/e073e63c-1e3f-4e90-91d1-4b1bd7101e13)
## Quadro Kanban
![image](https://github.com/user-attachments/assets/b09e1a75-7257-4703-83fc-992f0ffd44b8)


