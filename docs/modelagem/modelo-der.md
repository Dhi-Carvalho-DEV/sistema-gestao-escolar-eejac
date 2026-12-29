# DOC-002 — Modelo Entidade-Relacionamento (DER)

**Identificação:** DOC-002  
**Documento:** Modelo Entidade-Relacionamento (DER)  
**Versão:** 1.3  
**Status:** Em elaboração  
**Dependência:** DOC-001 — Modelagem Conceitual  
**Local:** `docs/modelagem/modelo-der.md`

---

## 1. Objetivo

Este documento apresenta a estrutura lógica das entidades que compõem o banco de dados do Sistema de Gestão Escolar, seus atributos, relacionamentos e regras de integridade.

O modelo foi desenvolvido com base na modelagem conceitual aprovada no DOC-001 e nas definições complementares estabelecidas durante a elaboração deste documento.

O objetivo é estabelecer uma estrutura capaz de armazenar e relacionar informações de alunos, responsáveis, funcionários, estrutura escolar, histórico acadêmico, frequência, avaliações, arquivo físico e digital, declarações, usuários e auditoria.

## 2. Diretrizes do modelo

O modelo deverá atender às seguintes diretrizes:

- Centralização dos dados pessoais em uma entidade única.
- Separação entre pessoa, aluno, responsável e funcionário.
- Preservação do histórico escolar e funcional.
- Registro das matrículas por ano letivo e turma.
- Controle de frequência com lançamentos diários e consolidação mensal.
- Controle de disciplinas, avaliações e notas por bimestre.
- Suporte a avaliações regulares, intensificação e recuperação paralela.
- Organização do arquivo físico de alunos e funcionários.
- Organização do arquivo de alunos ativos por turma.
- Armazenamento e consulta de documentos digitais.
- Emissão de declarações integrada ao cadastro escolar.
- Controle de usuários, perfis e permissões.
- Registro de operações relevantes para auditoria.

## 3. Convenções utilizadas

| Convenção | Significado |
|---|---|
| PK | Chave primária |
| FK | Chave estrangeira |
| UK | Restrição de unicidade |
| NN | Campo obrigatório |
| NULL | Campo opcional |

Os identificadores serão representados por campos próprios, utilizando uma estratégia de geração de identificadores compatível com PostgreSQL.

---

# 4. Entidades e atributos

## 4.1. Pessoa

Armazena os dados pessoais comuns a alunos, responsáveis e funcionários.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_pessoa | Identificador | PK | Identificador da pessoa |
| nome_completo | Texto | NN | Nome completo |
| nome_pai | Texto | NULL | Nome do pai |
| nome_mae | Texto | NULL | Nome da mãe |
| data_nascimento | Data | NULL | Data de nascimento |
| naturalidade | Texto | NULL | Cidade de nascimento |
| uf_nascimento | Texto | NULL | Estado de nascimento |
| cpf | Texto | UK, NULL | CPF |
| rg | Texto | NULL | Documento de identidade |
| telefone | Texto | NULL | Telefone |
| email | Texto | NULL | E-mail |
| endereco | Texto | NULL | Endereço |
| ativo | Booleano | NN | Situação do cadastro |

**Observações:**
- Os campos `nome_pai` e `nome_mae` serão opcionais.
- O CPF deverá ser único quando informado.
- Uma pessoa poderá estar vinculada a mais de um papel no sistema.
- A inativação não deverá provocar a exclusão dos dados históricos.

## 4.2. Aluno

Representa o vínculo de uma pessoa com a condição de aluno da instituição.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_aluno | Identificador | PK | Identificador do aluno |
| id_pessoa | Identificador | FK, UK, NN | Pessoa correspondente |
| matricula | Texto | UK, NN | Identificação do aluno |
| data_ingresso | Data | NN | Data de ingresso |
| data_desligamento | Data | NULL | Data de desligamento |
| situacao | Texto | NN | Situação do aluno |

A situação poderá indicar, por exemplo, aluno ativo, transferido, concluinte ou inativo.

## 4.3. Responsável

Representa uma pessoa cadastrada como responsável por um ou mais alunos.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_responsavel | Identificador | PK | Identificador do responsável |
| id_pessoa | Identificador | FK, UK, NN | Pessoa correspondente |
| observacao | Texto | NULL | Observações |

## 4.4. Aluno_Responsavel

Entidade associativa que permite relacionar alunos e responsáveis.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_aluno_responsavel | Identificador | PK | Identificador do relacionamento |
| id_aluno | Identificador | FK, NN | Aluno |
| id_responsavel | Identificador | FK, NN | Responsável |
| parentesco | Texto | NN | Grau de parentesco |
| responsavel_principal | Booleano | NN | Indica responsável principal |
| autorizado | Booleano | NN | Indica autorização |

Um aluno poderá possuir vários responsáveis, e um responsável poderá estar vinculado a vários alunos.

## 4.5. Funcionario

Representa o vínculo de uma pessoa com a instituição na condição de funcionário.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_funcionario | Identificador | PK | Identificador do funcionário |
| id_pessoa | Identificador | FK, UK, NN | Pessoa correspondente |
| matricula_funcional | Texto | UK, NN | Matrícula funcional |
| data_cadastro | Data | NN | Data do cadastro |
| situacao | Texto | NN | Situação funcional |

## 4.6. Vinculo_Funcional

Armazena os períodos de atuação do funcionário na instituição.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_vinculo | Identificador | PK | Identificador do vínculo |
| id_funcionario | Identificador | FK, NN | Funcionário |
| cargo | Texto | NN | Cargo |
| funcao | Texto | NN | Função exercida |
| data_inicio | Data | NN | Início do vínculo |
| data_fim | Data | NULL | Encerramento do vínculo |
| tipo_vinculo | Texto | NN | Tipo de contratação |
| situacao | Texto | NN | Situação do vínculo |

Um funcionário poderá possuir vários vínculos funcionais ao longo do tempo.

## 4.7. Ano_Letivo

Representa os anos letivos administrados pelo sistema.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_ano_letivo | Identificador | PK | Identificador do ano letivo |
| ano | Inteiro | UK, NN | Ano letivo |
| data_inicio | Data | NN | Início do ano letivo |
| data_fim | Data | NN | Encerramento do ano letivo |
| situacao | Texto | NN | Situação |

## 4.8. Etapa_Ensino

Representa as etapas de ensino oferecidas pela instituição.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_etapa | Identificador | PK | Identificador da etapa |
| nome | Texto | NN | Nome da etapa |
| descricao | Texto | NULL | Descrição |
| ativo | Booleano | NN | Situação |

## 4.9. Serie_Ano

Representa as séries ou anos vinculados às etapas de ensino.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_serie | Identificador | PK | Identificador da série |
| id_etapa | Identificador | FK, NN | Etapa de ensino |
| nome | Texto | NN | Nome da série ou ano |
| ordem | Inteiro | NN | Ordem de apresentação |
| ativo | Booleano | NN | Situação |

## 4.10. Turma

Representa as turmas criadas para determinado ano letivo.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_turma | Identificador | PK | Identificador da turma |
| id_ano_letivo | Identificador | FK, NN | Ano letivo |
| id_serie | Identificador | FK, NN | Série ou ano |
| nome | Texto | NN | Identificação da turma |
| turno | Texto | NN | Turno |
| modalidade | Texto | NN | Modalidade de ensino |
| capacidade | Inteiro | NULL | Capacidade da turma |
| situacao | Texto | NN | Situação |

## 4.11. Matricula_Escolar

Registra a matrícula do aluno em uma turma de determinado ano letivo.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_matricula | Identificador | PK | Identificador da matrícula |
| id_aluno | Identificador | FK, NN | Aluno |
| id_turma | Identificador | FK, NN | Turma |
| data_matricula | Data | NN | Data da matrícula |
| numero_matricula_ano | Texto | NULL | Número da matrícula no ano |
| situacao | Texto | NN | Situação da matrícula |

A matrícula deverá preservar a turma e o ano letivo correspondentes, mesmo quando o aluno mudar de turma ou deixar a instituição.

## 4.12. Disciplina

Representa as disciplinas oferecidas pela instituição.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_disciplina | Identificador | PK | Identificador da disciplina |
| nome | Texto | NN | Nome da disciplina |
| descricao | Texto | NULL | Descrição |
| carga_horaria | Decimal | NULL | Carga horária |
| ativo | Booleano | NN | Situação |

## 4.13. Turma_Disciplina

Relaciona as disciplinas às turmas.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_turma_disciplina | Identificador | PK | Identificador do relacionamento |
| id_turma | Identificador | FK, NN | Turma |
| id_disciplina | Identificador | FK, NN | Disciplina |
| carga_horaria | Decimal | NULL | Carga horária da disciplina na turma |
| ativo | Booleano | NN | Situação |

Essa entidade permite que diferentes turmas possuam disciplinas distintas ou configurações específicas de carga horária.

## 4.14. Periodo_Letivo

Representa os períodos de avaliação do ano letivo.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_periodo | Identificador | PK | Identificador do período |
| id_ano_letivo | Identificador | FK, NN | Ano letivo |
| numero_bimestre | Inteiro | NN | Número do bimestre |
| data_inicio | Data | NN | Início do período |
| data_fim | Data | NN | Encerramento do período |
| situacao | Texto | NN | Situação |

**Regra:** cada ano letivo deverá possuir quatro bimestres, numerados de 1 a 4, sem repetição dentro do mesmo ano letivo.

## 4.15. Historico_Escolar

Armazena o resultado consolidado da trajetória do aluno em determinada matrícula.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_historico | Identificador | PK | Identificador do histórico |
| id_matricula | Identificador | FK, UK, NN | Matrícula correspondente |
| resultado_final | Texto | NULL | Resultado final |
| data_encerramento | Data | NULL | Data de encerramento |
| observacao | Texto | NULL | Observações |

O histórico escolar será complementado pelos registros de frequência, notas e movimentações escolares.

## 4.16. Registro_Frequencia

Armazena os lançamentos diários de frequência dos alunos.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_frequencia | Identificador | PK | Identificador do registro |
| id_matricula | Identificador | FK, NN | Matrícula do aluno |
| data_referencia | Data | NN | Data do lançamento |
| quantidade_aulas | Inteiro | NN | Quantidade de aulas no dia |
| presencas | Inteiro | NN | Quantidade de presenças |
| faltas | Inteiro | NN | Quantidade de faltas |
| faltas_justificadas | Inteiro | NN | Quantidade de faltas justificadas |
| observacao | Texto | NULL | Observações |

**Regras:**
- O lançamento será realizado diariamente.
- O sistema deverá permitir a consulta por aluno, turma e período.
- Os dados diários deverão ser utilizados para gerar consolidações mensais automaticamente.
- A consolidação mensal não deverá substituir nem apagar os lançamentos diários.
- A quantidade de presenças e faltas deverá ser compatível com a quantidade de aulas registradas.

A consolidação mensal será obtida por consultas e operações de agregação sobre os registros diários. Não será necessário duplicar os lançamentos em outra tabela apenas para gerar os totais mensais.

## 4.17. Avaliacao

Representa as avaliações realizadas nas disciplinas durante os bimestres.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_avaliacao | Identificador | PK | Identificador da avaliação |
| id_turma_disciplina | Identificador | FK, NN | Disciplina vinculada à turma |
| id_periodo | Identificador | FK, NN | Bimestre |
| descricao | Texto | NN | Descrição da avaliação |
| tipo | Texto | NN | Modalidade da avaliação |
| data_avaliacao | Data | NULL | Data de realização |
| valor_maximo | Decimal | NN | Valor máximo |
| peso | Decimal | NULL | Peso da avaliação |

O campo `tipo` deverá permitir identificar:

- Avaliação regular;
- Intensificação;
- Recuperação paralela.

A estrutura deverá permitir a inclusão de outras modalidades de avaliação futuramente, sem exigir uma alteração estrutural significativa.

## 4.18. Nota

Armazena a nota obtida pelo aluno em determinada avaliação.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_nota | Identificador | PK | Identificador da nota |
| id_avaliacao | Identificador | FK, NN | Avaliação |
| id_matricula | Identificador | FK, NN | Matrícula do aluno |
| valor | Decimal | NN | Nota obtida |
| observacao | Texto | NULL | Observações |

**Regras:**
- Cada nota deverá estar vinculada a uma avaliação e a uma matrícula.
- Não deverá existir mais de uma nota para a mesma matrícula na mesma avaliação, salvo se futuramente houver uma regra específica que justifique múltiplos lançamentos.
- A matrícula deverá corresponder à turma da avaliação.
- A nota não poderá ultrapassar o valor máximo definido para a avaliação.

## 4.19. Movimentacao_Escolar

Registra alterações e ocorrências relacionadas à trajetória escolar do aluno.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_movimentacao | Identificador | PK | Identificador da movimentação |
| id_matricula | Identificador | FK, NN | Matrícula relacionada |
| tipo_movimentacao | Texto | NN | Tipo de movimentação |
| data_movimentacao | Data | NN | Data da movimentação |
| descricao | Texto | NULL | Descrição |
| observacao | Texto | NULL | Observações |

Exemplos de movimentações:

- Transferência;
- Mudança de turma;
- Cancelamento de matrícula;
- Abandono;
- Retorno do aluno.

## 4.20. Arquivo_Fisico

Representa a estrutura física de armazenamento de documentos da instituição.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_arquivo | Identificador | PK | Identificador do arquivo |
| identificacao | Texto | NN | Nome do arquivo ou setor |
| descricao | Texto | NULL | Descrição |
| localizacao | Texto | NULL | Localização física |
| situacao | Texto | NN | Situação |

A entidade permitirá organizar diferentes conjuntos de documentos, como arquivo de alunos, arquivo de funcionários e documentos administrativos.

## 4.21. Categoria_Caixa

Define as categorias utilizadas na organização das caixas físicas.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_categoria_caixa | Identificador | PK | Identificador da categoria |
| nome | Texto | UK, NN | Nome da categoria |
| descricao | Texto | NULL | Descrição |
| ativo | Booleano | NN | Situação |

As categorias deverão contemplar, inicialmente:

- Alunos;
- Funcionários;
- Diários de classe;
- Documentos administrativos;
- Outros documentos.

Para as caixas de alunos e funcionários inativos, a classificação deverá considerar também a letra inicial do nome e o sexo, conforme a organização física definida.

## 4.22. Caixa_Arquivo

Representa cada caixa física utilizada para armazenamento.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_caixa | Identificador | PK | Identificador da caixa |
| id_arquivo | Identificador | FK, NN | Arquivo ao qual pertence |
| id_categoria_caixa | Identificador | FK, NN | Categoria da caixa |
| numero_caixa | Texto | NN | Número de identificação |
| etiqueta | Texto | NULL | Identificação exibida na caixa |
| letra_inicial | Texto | NULL | Letra de organização |
| sexo | Texto | NULL | Masculino ou feminino |
| data_abertura | Data | NULL | Data de abertura |
| situacao | Texto | NN | Situação da caixa |
| observacao | Texto | NULL | Observações |

**Regras de organização:**

Para o arquivo morto de alunos, a identificação deverá seguir a estrutura:

`Alunos - Letra Inicial - Masculino/Feminino`

Exemplo:

- Alunos - A - Masculino;
- Alunos - A - Feminino;
- Alunos - B - Masculino;
- Alunos - B - Feminino.

Para o arquivo morto de funcionários:

- Funcionários - A - Masculino;
- Funcionários - A - Feminino;
- Funcionários - B - Masculino;
- Funcionários - B - Feminino.

As caixas deverão possuir identificação própria, permitindo a existência de Caixa 01, Caixa 02, Caixa 03 e assim sucessivamente dentro de cada classificação.

Para caixas de diários e documentos administrativos, a classificação por letra inicial e sexo não será obrigatória.

**Arquivo de alunos ativos:**

Os alunos ativos deverão ser organizados por turma. A definição detalhada dessa classificação será realizada posteriormente, após o processo de matrícula e a definição das turmas.

A modelagem deverá permitir essa organização sem obrigar que os alunos ativos sigam a mesma classificação utilizada no arquivo morto.

## 4.23. Pasta_Arquivo

Representa a pasta física individual de um aluno ou funcionário no arquivo.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_pasta | Identificador | PK | Identificador da pasta |
| id_caixa | Identificador | FK, NN | Caixa onde está armazenada |
| id_aluno | Identificador | FK, NULL | Aluno relacionado |
| id_funcionario | Identificador | FK, NULL | Funcionário relacionado |
| tipo_pasta | Texto | NN | Tipo da pasta |
| identificacao_pasta | Texto | NN | Identificação física |
| data_arquivamento | Data | NULL | Data do arquivamento |
| observacao | Texto | NULL | Observações |

**Regras:**
- Uma pasta poderá pertencer a um aluno ou a um funcionário.
- Uma mesma pasta não poderá pertencer simultaneamente a um aluno e a um funcionário.
- A pasta deverá estar vinculada a uma caixa física.
- O tipo da pasta deverá ser compatível com a categoria da caixa.
- O sistema deverá impedir que uma pasta de aluno seja arquivada em uma caixa destinada exclusivamente a funcionários, e vice-versa.

## 4.24. Documento

Armazena os documentos digitais associados aos alunos, funcionários, pastas ou caixas físicas.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_documento | Identificador | PK | Identificador do documento |
| id_aluno | Identificador | FK, NULL | Aluno relacionado |
| id_funcionario | Identificador | FK, NULL | Funcionário relacionado |
| id_caixa | Identificador | FK, NULL | Caixa relacionada |
| id_pasta | Identificador | FK, NULL | Pasta relacionada |
| nome_arquivo | Texto | NN | Nome do arquivo |
| tipo_documento | Texto | NN | Classificação do documento |
| caminho_armazenamento | Texto | NULL | Localização digital |
| data_documento | Data | NULL | Data do documento |
| data_upload | Data/Hora | NN | Data de envio |
| observacao | Texto | NULL | Observações |

A entidade deverá permitir:

- Documentos digitais individuais de alunos;
- Documentos digitais individuais de funcionários;
- Documentos associados a pastas físicas;
- Documentos gerais associados diretamente a caixas, como diários de classe e documentos administrativos.

A localização física e a localização digital deverão ser tratadas de maneira independente, permitindo que um documento digital exista mesmo quando não houver uma pasta física correspondente.

## 4.25. Modelo_Declaracao

Armazena os modelos utilizados para emissão de declarações.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_modelo | Identificador | PK | Identificador do modelo |
| nome | Texto | NN | Nome do modelo |
| finalidade | Texto | NN | Finalidade |
| tipo_destinatario | Texto | NN | Aluno ou funcionário |
| conteudo_modelo | Texto | NN | Estrutura do documento |
| versao | Texto | NN | Versão do modelo |
| ativo | Booleano | NN | Situação |

Modelos iniciais:

- Bolsa-Família;
- Escolaridade;
- Transferência;
- Trabalho.

O sistema deverá permitir cadastrar e atualizar modelos futuramente.

## 4.26. Declaracao_Emitida

Registra as declarações geradas pelo sistema.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_declaracao | Identificador | PK | Identificador da declaração |
| id_modelo | Identificador | FK, NN | Modelo utilizado |
| id_aluno | Identificador | FK, NULL | Aluno destinatário |
| id_funcionario | Identificador | FK, NULL | Funcionário destinatário |
| numero_documento | Texto | UK, NN | Número do documento |
| data_emissao | Data/Hora | NN | Data de emissão |
| conteudo_snapshot | Texto | NN | Conteúdo preservado |
| caminho_arquivo | Texto | NULL | Arquivo gerado |
| emitido_por | Identificador | FK, NN | Usuário responsável |

**Regras:**
- A declaração deverá ser emitida para um aluno ou funcionário.
- Não será permitido informar simultaneamente aluno e funcionário como destinatários da mesma declaração.
- O tipo do destinatário deverá ser compatível com o modelo escolhido.
- Antes da emissão, o sistema deverá verificar se a pessoa já está cadastrada.
- Caso a pessoa não esteja cadastrada, deverá ser realizado o cadastro antes da emissão.
- O conteúdo da declaração deverá ser preservado no momento da emissão, mesmo que os dados cadastrais sejam alterados posteriormente.

## 4.27. Perfil

Representa os perfis de acesso disponíveis no sistema.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_perfil | Identificador | PK | Identificador do perfil |
| nome | Texto | UK, NN | Nome do perfil |
| descricao | Texto | NULL | Descrição |
| ativo | Booleano | NN | Situação |

## 4.28. Permissao

Armazena as permissões disponíveis para controle de acesso aos módulos e funcionalidades.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_permissao | Identificador | PK | Identificador da permissão |
| nome | Texto | UK, NN | Nome da permissão |
| descricao | Texto | NULL | Descrição |
| modulo | Texto | NN | Módulo relacionado |

## 4.29. Perfil_Permissao

Relaciona os perfis às permissões disponíveis.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_perfil_permissao | Identificador | PK | Identificador do relacionamento |
| id_perfil | Identificador | FK, NN | Perfil |
| id_permissao | Identificador | FK, NN | Permissão |

Um perfil poderá possuir várias permissões, e uma permissão poderá estar associada a vários perfis.

## 4.30. Usuario

Representa os usuários autorizados a acessar o sistema.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_usuario | Identificador | PK | Identificador do usuário |
| id_perfil | Identificador | FK, NN | Perfil associado |
| nome | Texto | NN | Nome do usuário |
| email | Texto | UK, NN | E-mail de acesso |
| senha_hash | Texto | NN | Senha armazenada em formato seguro |
| ativo | Booleano | NN | Situação |
| data_criacao | Data/Hora | NN | Data de criação |

**Regra:** cada usuário deverá possuir exatamente um perfil. Um perfil poderá estar associado a vários usuários.

## 4.31. Registro_Auditoria

Armazena registros das operações relevantes realizadas no sistema.

| Atributo | Tipo lógico | Restrição | Descrição |
|---|---|---|---|
| id_auditoria | Identificador | PK | Identificador do registro |
| id_usuario | Identificador | FK, NN | Usuário responsável |
| acao | Texto | NN | Operação realizada |
| modulo | Texto | NN | Módulo relacionado |
| entidade | Texto | NN | Entidade afetada |
| id_registro_afetado | Texto | NULL | Identificador do registro afetado |
| data_hora | Data/Hora | NN | Data e hora |
| detalhes | Texto | NULL | Informações adicionais |

O registro de auditoria deverá permitir identificar quem realizou determinada operação, quando ela ocorreu e qual informação foi afetada.

---

# 5. Relacionamentos entre entidades

| Entidade de origem | Entidade de destino | Cardinalidade | Descrição |
|---|---|---|---|
| Pessoa | Aluno | 1 : 0..1 | Uma pessoa poderá possuir um cadastro de aluno |
| Pessoa | Responsável | 1 : 0..1 | Uma pessoa poderá possuir um cadastro de responsável |
| Pessoa | Funcionario | 1 : 0..1 | Uma pessoa poderá possuir um cadastro funcional |
| Aluno | Aluno_Responsavel | 1 : N | Um aluno poderá possuir vários responsáveis |
| Responsável | Aluno_Responsavel | 1 : N | Um responsável poderá estar relacionado a vários alunos |
| Funcionario | Vinculo_Funcional | 1 : N | Um funcionário poderá possuir vários vínculos |
| Etapa_Ensino | Serie_Ano | 1 : N | Uma etapa poderá possuir várias séries |
| Ano_Letivo | Turma | 1 : N | Um ano letivo poderá possuir várias turmas |
| Serie_Ano | Turma | 1 : N | Uma série poderá possuir várias turmas |
| Aluno | Matricula_Escolar | 1 : N | Um aluno poderá possuir várias matrículas ao longo dos anos |
| Turma | Matricula_Escolar | 1 : N | Uma turma poderá possuir várias matrículas |
| Turma | Turma_Disciplina | 1 : N | Uma turma poderá possuir várias disciplinas |
| Disciplina | Turma_Disciplina | 1 : N | Uma disciplina poderá estar em várias turmas |
| Ano_Letivo | Periodo_Letivo | 1 : 4 | Um ano letivo possuirá quatro bimestres |
| Matricula_Escolar | Historico_Escolar | 1 : 0..1 | Uma matrícula poderá possuir um registro consolidado de histórico |
| Matricula_Escolar | Registro_Frequencia | 1 : N | Uma matrícula poderá possuir vários lançamentos diários |
| Turma_Disciplina | Avaliacao | 1 : N | Uma disciplina em uma turma poderá possuir várias avaliações |
| Periodo_Letivo | Avaliacao | 1 : N | Um bimestre poderá possuir várias avaliações |
| Avaliacao | Nota | 1 : N | Uma avaliação poderá possuir várias notas |
| Matricula_Escolar | Nota | 1 : N | Uma matrícula poderá possuir várias notas |
| Matricula_Escolar | Movimentacao_Escolar | 1 : N | Uma matrícula poderá possuir várias movimentações |
| Arquivo_Fisico | Caixa_Arquivo | 1 : N | Um arquivo poderá possuir várias caixas |
| Categoria_Caixa | Caixa_Arquivo | 1 : N | Uma categoria poderá classificar várias caixas |
| Caixa_Arquivo | Pasta_Arquivo | 1 : N | Uma caixa poderá possuir várias pastas |
| Aluno | Pasta_Arquivo | 1 : N | Um aluno poderá possuir pastas de arquivo |
| Funcionario | Pasta_Arquivo | 1 : N | Um funcionário poderá possuir pastas de arquivo |
| Caixa_Arquivo | Documento | 1 : N | Uma caixa poderá possuir documentos gerais |
| Pasta_Arquivo | Documento | 1 : N | Uma pasta poderá possuir vários documentos |
| Aluno | Documento | 1 : N | Um aluno poderá possuir documentos digitais |
| Funcionario | Documento | 1 : N | Um funcionário poderá possuir documentos digitais |
| Modelo_Declaracao | Declaracao_Emitida | 1 : N | Um modelo poderá gerar várias declarações |
| Aluno | Declaracao_Emitida | 1 : N | Um aluno poderá receber várias declarações |
| Funcionario | Declaracao_Emitida | 1 : N | Um funcionário poderá receber várias declarações |
| Usuario | Declaracao_Emitida | 1 : N | Um usuário poderá emitir várias declarações |
| Perfil | Usuario | 1 : N | Um perfil poderá estar associado a vários usuários |
| Perfil | Perfil_Permissao | 1 : N | Um perfil poderá possuir várias permissões |
| Permissao | Perfil_Permissao | 1 : N | Uma permissão poderá estar associada a vários perfis |
| Usuario | Registro_Auditoria | 1 : N | Um usuário poderá possuir vários registros de auditoria |

---

# 6. Regras de negócio e integridade

## 6.1. Cadastro de pessoas

- Toda pessoa deverá possuir um cadastro centralizado.
- Alunos, responsáveis e funcionários deverão estar associados a uma pessoa.
- Uma pessoa poderá desempenhar mais de um papel.
- Os dados pessoais deverão ser mantidos mesmo após a inativação do cadastro.

## 6.2. Matrículas e histórico escolar

- Cada matrícula deverá estar associada a um aluno e a uma turma.
- A turma deverá pertencer a um ano letivo e a uma série.
- O histórico deverá preservar os dados de cada matrícula.
- Mudanças de turma e outras ocorrências deverão ser registradas.
- O encerramento de uma matrícula não deverá apagar seu histórico.

## 6.3. Frequência

- A frequência será lançada diariamente.
- Cada lançamento deverá estar associado a uma matrícula e a uma data.
- O sistema deverá consolidar automaticamente os dados por mês.
- Os registros originais deverão ser preservados.
- A consolidação deverá permitir consultas por aluno, turma, mês e ano letivo.

## 6.4. Avaliações e notas

- As avaliações deverão estar vinculadas a uma disciplina, turma e bimestre.
- O sistema deverá identificar avaliações regulares, de intensificação e de recuperação paralela.
- Cada nota deverá estar associada a uma avaliação e à matrícula do aluno.
- O sistema deverá validar a compatibilidade entre a turma da avaliação e a matrícula do aluno.
- A regra de cálculo de médias, recuperação e resultado final será detalhada posteriormente.

## 6.5. Organização do arquivo

- O sistema deverá controlar caixas, pastas e documentos.
- As caixas de alunos e funcionários inativos deverão seguir a classificação por letra inicial e sexo.
- A identificação deverá distinguir o arquivo de alunos do arquivo de funcionários.
- As caixas de diários e documentos administrativos deverão possuir categorias próprias.
- As pastas individuais deverão pertencer a um aluno ou funcionário.
- O arquivo de alunos ativos deverá permitir organização por turma.
- A definição detalhada da organização dos alunos ativos ficará para uma etapa posterior, após as matrículas.

## 6.6. Documentos

- Um documento poderá estar associado a um aluno, funcionário, pasta ou caixa.
- Documentos gerais poderão ser vinculados diretamente a uma caixa.
- Documentos individuais poderão ser vinculados à pessoa e à respectiva pasta.
- O armazenamento digital deverá ser independente da localização física.
- O sistema deverá preservar os documentos e seus vínculos históricos.

## 6.7. Declarações

- A emissão deverá utilizar um modelo previamente cadastrado.
- O destinatário deverá ser um aluno ou funcionário.
- Caso a pessoa não esteja cadastrada, deverá ser cadastrada antes da emissão.
- O sistema deverá preservar o conteúdo exato utilizado na emissão.
- A declaração deverá registrar o usuário responsável pela emissão.

## 6.8. Usuários e permissões

- Cada usuário deverá possuir exatamente um perfil.
- Cada perfil poderá possuir várias permissões.
- As permissões deverão controlar o acesso aos módulos e funcionalidades.
- Usuários inativos não deverão acessar o sistema.

## 6.9. Auditoria

- Operações relevantes deverão ser registradas.
- O registro deverá identificar o usuário, a ação, a entidade e a data.
- Os registros de auditoria deverão ser preservados para consulta.

---

# 7. Restrições técnicas e validações

As seguintes restrições deverão ser consideradas durante a implementação do banco de dados:

1. CPF e e-mail deverão possuir unicidade quando informados.
2. Uma pessoa não poderá possuir dois cadastros do mesmo papel.
3. O número do bimestre deverá estar entre 1 e 4.
4. Não deverá existir repetição do número de bimestre dentro do mesmo ano letivo.
5. A matrícula e a avaliação deverão pertencer à mesma turma.
6. A nota não poderá ultrapassar o valor máximo da avaliação.
7. Uma pasta deverá estar associada a somente um aluno ou funcionário.
8. Uma declaração deverá possuir somente um tipo de destinatário.
9. O tipo do destinatário deverá ser compatível com o modelo de declaração.
10. Uma caixa deverá possuir uma categoria de organização.
11. A classificação por letra inicial e sexo deverá ser aplicada às caixas de arquivo morto de alunos e funcionários.
12. Os documentos deverão possuir vínculos coerentes com sua localização física e digital.

As regras que dependem de mais de uma entidade deverão ser implementadas por validações na aplicação e, quando apropriado, por restrições, índices ou mecanismos do PostgreSQL.

---

# 8. Pontos reservados para detalhamento posterior

Os seguintes aspectos não serão definidos definitivamente nesta versão:

| Assunto | Definição pendente |
|---|---|
| Cálculo de médias | Fórmulas e critérios utilizados pela instituição |
| Intensificação | Critérios e impacto das avaliações no resultado |
| Recuperação paralela | Critérios e impacto das avaliações no resultado |
| Frequência | Regras específicas de cálculo e apresentação dos percentuais |
| Disciplinas | Variação de disciplinas conforme série ou etapa |
| Movimentações | Detalhamento dos campos de origem e destino em transferências e mudanças de turma |
| Arquivo de alunos ativos | Organização detalhada após a definição das matrículas |
| Documentos | Lista completa de tipos documentais e classificações |
| Arquivo físico | Capacidade das caixas e detalhes adicionais de localização |

Esses pontos deverão ser detalhados nas etapas seguintes de levantamento de requisitos, regras de negócio e modelagem lógica, sem comprometer as definições já estabelecidas.

---

# 9. Considerações finais

O modelo apresentado estabelece a estrutura de dados necessária para o funcionamento do Sistema de Gestão Escolar, contemplando os cadastros institucionais, a trajetória escolar e funcional, a frequência, as avaliações, o arquivo físico e digital, as declarações e o controle de acesso.

A estrutura também considera a preservação dos registros históricos e a possibilidade de evolução dos módulos conforme as necessidades da instituição.

A aprovação deste documento permitirá avançar para a elaboração do DOC-003 — Diagrama UML, respeitando as definições estabelecidas neste modelo.

**Responsável:** AUT-001

**Status:** Aprovado.