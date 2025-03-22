# Pontos de UC

UC | UC-01 Submeter Aluno | Justificativa
-- | -- | --
Tipo de interação | 3 | Uso de Interface Gráfica
Regras de negócio | 1 | Contém: Estar logado
Entidades | 1 | Professor
Tipo de manipulação | 1 | Leitura do Status do aluno

UC | UC-02 Submeter IC | Justificativa
-- | -- | --
Tipo de interação | 3 | Uso com interação com interface gráfica
Regras de negócio | 2 | Contém uma regra: estar logado no sistema e ter um aluno apto
Entidades | 1 | Professor
Tipo de manipulação | 2 | Criação de cadastro da IC

UC | UC-03 Visualizar status das ICs | Justificativa
-- | -- | --
Tipo de interação | 3 | Uso de Interface Gráfica
Regras de negócio | 2 | Contém regras: Estar logado no sistema e existir pelo menos uma IC ativa
Entidades | 2 | Coordenador e Secretaria
Tipo de manipulação | 1 | Leitura de dados

UC | UC-04 Selecionar professor | Justificativa
-- | -- | --
Tipo de interação | 3 | Interface gráfica
Regras de negócio | 2 | Contém: Estar logado e ter IC cadastrada sem professor revisor
Entidades | 1 | Coordenador
Tipo de manipulação | 3 | Atualiza a variável de professor corretor

UC | UC-05 Enviar resposta sobre proposta de correção | Justificativa
-- | -- | --
Tipo de interação | 3 | Interface gráfica
Regras de negócio | 2 | Contém: Estar logado e ter IC cadastrada sem professor revisor
Entidades | 1 | Coordenador
Tipo de manipulação | 3 | Atualiza a variável de professor corretor

# Estimativa baseada em PUC

Caso de Uso | Tipo de Interção | Regras de negócio | Entidades | Tipos de Manipulação | Total PNAs | Coeficiente | PA | DA | PUC
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
UC-01 | 3 | 1 | 1 | 1 | 6 | 1 | 6 | 18 | 3
UC-02 | 3 | 2 | 1 | 2 | 8 | 1 | 8 | 18 | 4
UC-03 | 3 | 2 | 2 | 1|8|1|8|18|4
UC-04 | 3 | 2 | 1 | 3 | 9 | 1 | 9 | 18 | 4,5



# Calculos de esforço, prazos e custos
### PUC =  20h/puc 
### Jornada =  8 horas\dia 
### Valor hora = R$ 70,00 