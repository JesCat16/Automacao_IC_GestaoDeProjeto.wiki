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


