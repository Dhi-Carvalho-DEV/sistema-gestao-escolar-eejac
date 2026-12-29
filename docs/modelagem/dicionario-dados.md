# DOC-004 — Dicionário de Dados

**Projeto:** Sistema de Gestão Escolar  
**Documento:** DOC-004  
**Versão:** 1.1  
**Status:** Aprovado
**Banco de dados:** PostgreSQL  
**Modelo de armazenamento:** Servidor  

---

## 1. Objetivo

Este documento apresenta o dicionário de dados do Sistema de Gestão Escolar, descrevendo as entidades, seus respectivos atributos, tipos de dados, restrições e relacionamentos.

O dicionário servirá como referência para a elaboração do modelo lógico, criação das tabelas, implementação das migrations e desenvolvimento das operações de persistência do sistema.

## 2. Convenções adotadas

### 2.1. Identificadores

- Todas as tabelas deverão possuir uma chave primária.
- Os identificadores serão representados por `UUID`.
- As chaves estrangeiras deverão utilizar o mesmo tipo de dados da chave primária referenciada.

### 2.2. Tipos de dados

| Tipo | Aplicação |
|---|---|
| UUID | Identificadores e relacionamentos |
| VARCHAR(n) | Textos com tamanho limitado |
| CHAR(n) | Textos com tamanho fixo |
| TEXT | Textos sem limite previamente definido |
| DATE | Datas sem informação de horário |
| TIMESTAMP | Data e horário |
| BOOLEAN | Valores verdadeiro ou falso |
| INTEGER | Números inteiros |
| NUMERIC(p,s) | Valores numéricos com precisão definida |
| JSONB | Dados estruturados em formato JSON |

### 2.3. Campos de controle

Sempre que aplicável, as tabelas deverão possuir:

- `criado_em`: data e horário de criação.
- `atualizado_em`: data e horário da última atualização.
- `ativo`: indica se o registro está ativo, quando houver necessidade de controle de situação.

A exclusão de registros históricos deverá ser evitada. Quando necessário, deverá ser utilizada a inativação ou outra forma de preservação do histórico.

---

## 3. Dicionário de dados

### 3.1. Pessoa

**Finalidade:** Armazenar os dados pessoais compartilhados entre alunos, responsáveis e funcionários.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_pessoa | UUID | Sim | Identificador da pessoa (PK). |
| nome_completo | VARCHAR(200) | Sim | Nome completo. |
| data_nascimento | DATE | Não | Data de nascimento. |
| sexo | VARCHAR(20) | Não | Sexo cadastrado. |
| cpf | VARCHAR(14) | Não | CPF, quando informado. |
| rg | VARCHAR(30) | Não | Documento de identidade. |
| orgao_emissor | VARCHAR(30) | Não | Órgão emissor do documento. |
| naturalidade | VARCHAR(100) | Não | Município de nascimento. |
| uf_naturalidade | CHAR(2) | Não | Estado de nascimento. |
| telefone | VARCHAR(20) | Não | Telefone de contato. |
| email | VARCHAR(150) | Não | Endereço eletrônico. |
| endereco | TEXT | Não | Endereço residencial. |
| criado_em | TIMESTAMP | Sim | Data de criação. |
| atualizado_em | TIMESTAMP | Não | Data da última atualização. |

**Observações:** Os campos de filiação não serão armazenados diretamente nesta tabela. A relação entre alunos e responsáveis será registrada em entidade própria. CPF e RG não deverão ser obrigatórios para todos os tipos de pessoa.

### 3.2. Aluno

**Finalidade:** Registrar informações específicas dos alunos.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_aluno | UUID | Sim | Identificador do aluno (PK). |
| id_pessoa | UUID | Sim | Pessoa correspondente (FK). |
| matricula | VARCHAR(30) | Sim | Número de matrícula institucional. |
| data_ingresso | DATE | Não | Data de ingresso na instituição. |
| situacao | VARCHAR(30) | Sim | Situação atual do aluno. |
| observacao | TEXT | Não | Informações complementares. |
| criado_em | TIMESTAMP | Sim | Data de criação. |
| atualizado_em | TIMESTAMP | Não | Data da última atualização. |

**Restrições:**
- `id_pessoa` deverá possuir unicidade.
- A matrícula deverá ser única conforme a regra de identificação institucional.
- A situação deverá utilizar valores controlados pelo sistema.

### 3.3. Responsavel

**Finalidade:** Identificar pessoas que exercem responsabilidade sobre alunos.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_responsavel | UUID | Sim | Identificador do responsável (PK). |
| id_pessoa | UUID | Sim | Pessoa correspondente (FK). |
| observacao | TEXT | Não | Informações complementares. |

**Restrições:** Uma pessoa não deverá possuir registros duplicados de responsável.

### 3.4. Aluno_Responsavel

**Finalidade:** Registrar a relação entre alunos e responsáveis.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_aluno_responsavel | UUID | Sim | Identificador do vínculo (PK). |
| id_aluno | UUID | Sim | Aluno relacionado (FK). |
| id_responsavel | UUID | Sim | Responsável relacionado (FK). |
| parentesco | VARCHAR(50) | Não | Relação com o aluno. |
| responsavel_principal | BOOLEAN | Sim | Indica o responsável principal. |
| autorizado_buscar | BOOLEAN | Sim | Indica autorização para buscar o aluno. |
| observacao | TEXT | Não | Informações complementares. |

**Restrições:** A combinação de aluno e responsável deverá ser única.

### 3.5. Funcionario

**Finalidade:** Registrar os dados funcionais dos colaboradores da instituição.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_funcionario | UUID | Sim | Identificador do funcionário (PK). |
| id_pessoa | UUID | Sim | Pessoa correspondente (FK). |
| matricula_funcional | VARCHAR(30) | Não | Identificação funcional. |
| situacao | VARCHAR(30) | Sim | Situação funcional atual. |
| observacao | TEXT | Não | Informações complementares. |

**Restrições:** `id_pessoa` deverá ser único. Os diferentes períodos de trabalho serão registrados em `Vinculo_Funcional`.

### 3.6. Vinculo_Funcional

**Finalidade:** Preservar os períodos de atuação profissional do funcionário.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_vinculo_funcional | UUID | Sim | Identificador do vínculo (PK). |
| id_funcionario | UUID | Sim | Funcionário relacionado (FK). |
| cargo | VARCHAR(100) | Sim | Cargo exercido. |
| funcao | VARCHAR(100) | Não | Função desempenhada. |
| data_inicio | DATE | Sim | Início do vínculo. |
| data_fim | DATE | Não | Encerramento do vínculo. |
| tipo_vinculo | VARCHAR(50) | Não | Tipo de contratação ou vínculo. |
| observacao | TEXT | Não | Informações complementares. |

**Restrições:** A data de encerramento não poderá ser anterior à data de início.

### 3.7. Ano_Letivo

**Finalidade:** Registrar os anos letivos da instituição.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_ano_letivo | UUID | Sim | Identificador (PK). |
| ano | INTEGER | Sim | Ano de referência. |
| data_inicio | DATE | Não | Início do ano letivo. |
| data_fim | DATE | Não | Encerramento do ano letivo. |
| situacao | VARCHAR(30) | Sim | Situação do ano letivo. |
| observacao | TEXT | Não | Informações complementares. |

**Restrições:** O campo `ano` deverá ser único.

### 3.8. Etapa_Ensino

**Finalidade:** Cadastrar as etapas de ensino oferecidas pela instituição.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_etapa_ensino | UUID | Sim | Identificador (PK). |
| nome | VARCHAR(100) | Sim | Nome da etapa. |
| descricao | TEXT | Não | Descrição da etapa. |
| ativo | BOOLEAN | Sim | Situação do cadastro. |

### 3.9. Serie_Ano

**Finalidade:** Registrar as séries ou anos vinculados às etapas de ensino.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_serie_ano | UUID | Sim | Identificador (PK). |
| id_etapa_ensino | UUID | Sim | Etapa correspondente (FK). |
| nome | VARCHAR(100) | Sim | Nome da série ou ano. |
| ordem | INTEGER | Não | Ordem de apresentação. |
| ativo | BOOLEAN | Sim | Situação do cadastro. |

### 3.10. Turma

**Finalidade:** Registrar as turmas ofertadas em cada ano letivo.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_turma | UUID | Sim | Identificador (PK). |
| id_ano_letivo | UUID | Sim | Ano letivo (FK). |
| id_serie_ano | UUID | Sim | Série ou ano (FK). |
| nome | VARCHAR(50) | Sim | Identificação da turma. |
| turno | VARCHAR(30) | Sim | Turno de funcionamento. |
| modalidade | VARCHAR(100) | Não | Modalidade de ensino. |
| capacidade | INTEGER | Não | Capacidade prevista. |
| ativo | BOOLEAN | Sim | Situação da turma. |

**Restrições:** A identificação da turma deverá ser única dentro do respectivo contexto de ano letivo, série e turno.

### 3.11. Matricula_Escolar

**Finalidade:** Registrar a matrícula do aluno em uma turma e preservar seu vínculo acadêmico em cada ano letivo.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_matricula | UUID | Sim | Identificador (PK). |
| id_aluno | UUID | Sim | Aluno matriculado (FK). |
| id_turma | UUID | Sim | Turma de matrícula (FK). |
| data_matricula | DATE | Sim | Data da matrícula. |
| situacao | VARCHAR(30) | Sim | Situação da matrícula. |
| resultado_final | VARCHAR(30) | Não | Resultado ao final do período. |
| observacao | TEXT | Não | Informações complementares. |

**Restrições:** O histórico de matrículas anteriores deverá ser preservado. Transferências e outras movimentações não deverão apagar os registros originais.

### 3.12. Disciplina

**Finalidade:** Cadastrar as disciplinas utilizadas nas atividades pedagógicas.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_disciplina | UUID | Sim | Identificador (PK). |
| nome | VARCHAR(100) | Sim | Nome da disciplina. |
| descricao | TEXT | Não | Descrição. |
| ativo | BOOLEAN | Sim | Situação do cadastro. |

### 3.13. Turma_Disciplina

**Finalidade:** Relacionar as disciplinas às turmas.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_turma_disciplina | UUID | Sim | Identificador (PK). |
| id_turma | UUID | Sim | Turma relacionada (FK). |
| id_disciplina | UUID | Sim | Disciplina relacionada (FK). |
| id_funcionario | UUID | Não | Funcionário responsável (FK). |

**Restrições:** A combinação de turma e disciplina deverá ser única.

### 3.14. Periodo_Letivo

**Finalidade:** Registrar os períodos de avaliação e acompanhamento do ano letivo.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_periodo_letivo | UUID | Sim | Identificador (PK). |
| id_ano_letivo | UUID | Sim | Ano letivo correspondente (FK). |
| numero_bimestre | INTEGER | Sim | Número do bimestre. |
| data_inicio | DATE | Não | Data inicial. |
| data_fim | DATE | Não | Data final. |

**Restrições:** A combinação de ano letivo e número do bimestre deverá ser única. O planejamento deverá contemplar quatro bimestres por ano letivo.

### 3.15. Historico_Escolar

**Finalidade:** Armazenar informações consolidadas da trajetória acadêmica do aluno.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_historico | UUID | Sim | Identificador (PK). |
| id_aluno | UUID | Sim | Aluno relacionado (FK). |
| id_matricula | UUID | Não | Matrícula de referência (FK). |
| ano_referencia | INTEGER | Sim | Ano escolar correspondente. |
| serie_ano | VARCHAR(100) | Não | Série ou ano cursado. |
| turma | VARCHAR(50) | Não | Turma de referência. |
| turno | VARCHAR(30) | Não | Turno cursado. |
| resultado | VARCHAR(50) | Não | Resultado acadêmico. |
| observacao | TEXT | Não | Informações complementares. |

### 3.16. Registro_Frequencia

**Finalidade:** Registrar diariamente a frequência dos alunos, permitindo lançamentos retroativos e preservando o histórico das alterações realizadas.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_registro_frequencia | UUID | Sim | Identificador do registro (PK). |
| id_matricula | UUID | Sim | Matrícula do aluno (FK). |
| data_referencia | DATE | Sim | Data à qual a frequência se refere. |
| situacao | VARCHAR(20) | Sim | Presença, falta ou outra situação prevista. |
| faltas | NUMERIC(5,2) | Não | Quantidade de faltas atribuída ao registro. |
| faltas_abonadas | NUMERIC(5,2) | Não | Quantidade de faltas abonadas. |
| observacao | TEXT | Não | Justificativa ou informação complementar. |
| registrado_por | UUID | Sim | Usuário que realizou o lançamento (FK). |
| data_lancamento | TIMESTAMP | Sim | Data e horário em que o registro foi efetivamente lançado. |
| atualizado_por | UUID | Não | Usuário responsável pela última alteração (FK). |
| atualizado_em | TIMESTAMP | Não | Data e horário da última alteração. |

**Regras de funcionamento:**

1. A frequência será armazenada individualmente por dia.
2. O sistema permitirá realizar lançamentos referentes à data atual e a datas anteriores.
3. A data de referência será independente da data efetiva do lançamento.
4. O sistema deverá identificar o usuário que realizou o lançamento original.
5. Quando houver alteração, deverá identificar o usuário responsável e a data e horário da alteração.
6. As alterações deverão gerar registros na entidade `Registro_Auditoria`, preservando os dados anteriores e posteriores.
7. Os dados mensais serão consolidados automaticamente a partir dos registros diários.
8. A consolidação mensal não deverá substituir os registros originais.
9. As regras de quantidade de aulas, presenças, faltas e faltas abonadas deverão respeitar a rotina da escola.

**Regra de integridade:** A combinação de matrícula e data de referência deverá ser única para evitar lançamentos duplicados de frequência para o mesmo aluno no mesmo dia, conforme a unidade de controle definida pela escola.

### 3.17. Avaliacao

**Finalidade:** Registrar avaliações aplicadas aos alunos.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_avaliacao | UUID | Sim | Identificador (PK). |
| id_turma_disciplina | UUID | Sim | Turma e disciplina (FK). |
| id_periodo_letivo | UUID | Sim | Período letivo (FK). |
| nome | VARCHAR(150) | Sim | Identificação da avaliação. |
| tipo | VARCHAR(40) | Sim | Regular, intensificação ou recuperação paralela. |
| data_avaliacao | DATE | Não | Data de aplicação. |
| valor_maximo | NUMERIC(7,2) | Sim | Valor máximo da avaliação. |
| descricao | TEXT | Não | Orientações e informações. |

**Regras:**

- As avaliações deverão permitir o registro das atividades regulares, de intensificação e de recuperação paralela.
- Os tipos de avaliação deverão respeitar a rotina pedagógica da instituição.
- Não serão definidos neste documento fórmulas de cálculo, médias, pesos ou critérios de composição de notas.

### 3.18. Nota

**Finalidade:** Registrar os resultados dos alunos nas avaliações.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_nota | UUID | Sim | Identificador (PK). |
| id_avaliacao | UUID | Sim | Avaliação correspondente (FK). |
| id_matricula | UUID | Sim | Matrícula do aluno (FK). |
| valor | NUMERIC(7,2) | Não | Nota obtida. |
| situacao | VARCHAR(30) | Não | Situação do registro. |
| observacao | TEXT | Não | Informações complementares. |
| registrado_por | UUID | Não | Usuário responsável (FK). |
| atualizado_em | TIMESTAMP | Não | Data da última atualização. |

**Restrições:**

- A combinação de avaliação e matrícula deverá ser única.
- O valor deverá respeitar o limite máximo definido na avaliação.
- Não serão estabelecidas fórmulas de cálculo de resultados nesta etapa.

### 3.19. Movimentacao_Escolar

**Finalidade:** Registrar movimentações ocorridas na trajetória escolar do aluno.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_movimentacao | UUID | Sim | Identificador (PK). |
| id_matricula | UUID | Sim | Matrícula relacionada (FK). |
| tipo | VARCHAR(50) | Sim | Tipo de movimentação. |
| data_movimentacao | DATE | Sim | Data da movimentação. |
| descricao | TEXT | Não | Detalhamento da ocorrência. |
| registrado_por | UUID | Não | Usuário responsável (FK). |

### 3.20. Arquivo_Fisico

**Finalidade:** Registrar as estruturas de organização do arquivo físico.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_arquivo_fisico | UUID | Sim | Identificador (PK). |
| nome | VARCHAR(150) | Sim | Nome da organização. |
| descricao | TEXT | Não | Descrição. |
| tipo_arquivo | VARCHAR(50) | Sim | Tipo de arquivo. |
| ativo | BOOLEAN | Sim | Situação da organização. |

### 3.21. Categoria_Caixa

**Finalidade:** Identificar as categorias de documentos armazenados nas caixas.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_categoria_caixa | UUID | Sim | Identificador (PK). |
| nome | VARCHAR(100) | Sim | Nome da categoria. |
| descricao | TEXT | Não | Descrição. |
| ativo | BOOLEAN | Sim | Situação da categoria. |

Categorias iniciais previstas:

- Pastas de alunos.
- Pastas de funcionários.
- Diários de classe.
- Outros documentos.

### 3.22. Caixa_Arquivo

**Finalidade:** Controlar a localização e identificação das caixas físicas.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_caixa | UUID | Sim | Identificador (PK). |
| id_arquivo_fisico | UUID | Sim | Organização de arquivo (FK). |
| id_categoria_caixa | UUID | Sim | Categoria da caixa (FK). |
| numero_caixa | INTEGER | Sim | Número de identificação. |
| letra_inicial | CHAR(1) | Não | Inicial utilizada na organização. |
| sexo | VARCHAR(20) | Não | Classificação masculino/feminino, quando aplicável. |
| descricao | TEXT | Não | Informações complementares. |
| localizacao | VARCHAR(150) | Não | Local físico de armazenamento. |
| situacao | VARCHAR(30) | Sim | Situação da caixa. |

**Regras:**

- A organização do arquivo morto deverá permitir a classificação por categoria, inicial e sexo, quando aplicável.
- A organização do arquivo ativo de alunos deverá permitir a identificação por turma, com detalhamento a ser definido na etapa de implementação do módulo.
- A identificação da caixa deverá permitir localizar fisicamente as pastas e documentos nela armazenados.

### 3.23. Pasta_Arquivo

**Finalidade:** Registrar as pastas físicas individuais de alunos e funcionários.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_pasta | UUID | Sim | Identificador (PK). |
| id_caixa | UUID | Sim | Caixa correspondente (FK). |
| id_aluno | UUID | Não | Aluno relacionado (FK). |
| id_funcionario | UUID | Não | Funcionário relacionado (FK). |
| identificacao | VARCHAR(100) | Sim | Identificação da pasta. |
| data_arquivamento | DATE | Não | Data do arquivamento. |
| observacao | TEXT | Não | Informações complementares. |
| situacao | VARCHAR(30) | Sim | Situação da pasta. |

**Restrições:**

- Cada pasta deverá estar associada a um único aluno ou a um único funcionário, nunca aos dois simultaneamente.
- A pessoa vinculada deverá ser compatível com a categoria da caixa.
- A localização da pasta deverá permitir identificar a caixa física correspondente.

### 3.24. Documento

**Finalidade:** Registrar documentos digitais ou digitalizados relacionados à instituição, às pessoas e aos arquivos físicos.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_documento | UUID | Sim | Identificador (PK). |
| id_pasta | UUID | Não | Pasta física relacionada (FK). |
| id_aluno | UUID | Não | Aluno relacionado (FK). |
| id_funcionario | UUID | Não | Funcionário relacionado (FK). |
| nome | VARCHAR(200) | Sim | Nome do documento. |
| tipo_documento | VARCHAR(100) | Sim | Classificação documental. |
| caminho_arquivo | TEXT | Não | Localização do arquivo digital. |
| formato | VARCHAR(20) | Não | Formato do arquivo. |
| data_documento | DATE | Não | Data do documento. |
| descricao | TEXT | Não | Descrição. |
| criado_em | TIMESTAMP | Sim | Data de registro. |

**Regras:**

1. O cadastro digital deverá permitir identificar a localização física do documento, quando houver uma versão física arquivada.
2. Quando associado a uma pasta, o sistema deverá permitir identificar também a caixa física por meio do relacionamento entre `Documento`, `Pasta_Arquivo` e `Caixa_Arquivo`.
3. Documentos exclusivamente digitais poderão não possuir localização física.
4. A associação de um documento a uma pasta ou pessoa deverá respeitar as regras de consistência do modelo.
5. A estratégia de armazenamento dos arquivos digitais será detalhada na arquitetura do banco de dados e na arquitetura geral.

### 3.25. Modelo_Declaracao

**Finalidade:** Cadastrar os modelos utilizados na emissão de declarações.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_modelo_declaracao | UUID | Sim | Identificador (PK). |
| nome | VARCHAR(150) | Sim | Nome do modelo. |
| tipo_destinatario | VARCHAR(30) | Sim | Aluno ou funcionário. |
| finalidade | VARCHAR(100) | Sim | Finalidade da declaração. |
| conteudo_modelo | TEXT | Sim | Estrutura textual do modelo. |
| versao | INTEGER | Sim | Versão do modelo. |
| ativo | BOOLEAN | Sim | Situação do modelo. |
| criado_em | TIMESTAMP | Sim | Data de criação. |
| atualizado_em | TIMESTAMP | Não | Data de atualização. |

### 3.26. Declaracao_Emitida

**Finalidade:** Preservar o registro das declarações emitidas pelo sistema.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_declaracao | UUID | Sim | Identificador (PK). |
| id_modelo_declaracao | UUID | Sim | Modelo utilizado (FK). |
| id_aluno | UUID | Não | Aluno destinatário (FK). |
| id_funcionario | UUID | Não | Funcionário destinatário (FK). |
| numero_documento | VARCHAR(50) | Não | Número de identificação. |
| conteudo_emitido | TEXT | Sim | Conteúdo preservado da emissão. |
| data_emissao | TIMESTAMP | Sim | Data e horário da emissão. |
| emitido_por | UUID | Sim | Usuário responsável (FK). |
| observacao | TEXT | Não | Informações complementares. |

**Restrições:**

- A declaração deverá estar vinculada a um aluno ou funcionário, conforme o tipo de destinatário do modelo.
- O conteúdo emitido deverá ser preservado mesmo que o modelo original seja alterado posteriormente.
- A emissão de declaração para pessoa ainda não cadastrada deverá ser precedida do cadastro correspondente.

### 3.27. Perfil

**Finalidade:** Definir os perfis de acesso dos usuários.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_perfil | UUID | Sim | Identificador (PK). |
| nome | VARCHAR(100) | Sim | Nome do perfil. |
| descricao | TEXT | Não | Descrição das responsabilidades. |
| ativo | BOOLEAN | Sim | Situação do perfil. |

### 3.28. Permissao

**Finalidade:** Cadastrar as permissões disponíveis no sistema.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_permissao | UUID | Sim | Identificador (PK). |
| codigo | VARCHAR(100) | Sim | Código único da permissão. |
| nome | VARCHAR(100) | Sim | Nome da permissão. |
| descricao | TEXT | Não | Descrição da permissão. |
| modulo | VARCHAR(100) | Sim | Módulo relacionado. |

### 3.29. Perfil_Permissao

**Finalidade:** Relacionar perfis às permissões disponíveis.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_perfil_permissao | UUID | Sim | Identificador (PK). |
| id_perfil | UUID | Sim | Perfil relacionado (FK). |
| id_permissao | UUID | Sim | Permissão relacionada (FK). |

**Restrições:** A combinação de perfil e permissão deverá ser única.

### 3.30. Usuario

**Finalidade:** Registrar os usuários autorizados a acessar o sistema.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_usuario | UUID | Sim | Identificador (PK). |
| id_pessoa | UUID | Não | Pessoa relacionada (FK). |
| id_perfil | UUID | Sim | Perfil de acesso (FK). |
| nome_usuario | VARCHAR(100) | Sim | Identificação de acesso. |
| email | VARCHAR(150) | Não | E-mail do usuário. |
| senha_hash | TEXT | Sim | Hash da senha. |
| situacao | VARCHAR(30) | Sim | Situação da conta. |
| ultimo_acesso | TIMESTAMP | Não | Data do último acesso. |
| criado_em | TIMESTAMP | Sim | Data de criação. |
| atualizado_em | TIMESTAMP | Não | Data da última atualização. |

**Restrições:**

- Cada usuário deverá possuir exatamente um perfil.
- O nome de usuário deverá ser único.
- A senha deverá ser armazenada exclusivamente em formato de hash seguro.

### 3.31. Registro_Auditoria

**Finalidade:** Registrar operações relevantes realizadas pelos usuários, preservando o histórico de alterações nos dados do sistema.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id_auditoria | UUID | Sim | Identificador da auditoria (PK). |
| id_usuario | UUID | Não | Usuário responsável pela operação (FK). |
| entidade | VARCHAR(100) | Sim | Entidade afetada. |
| id_registro | VARCHAR(100) | Não | Identificação do registro afetado. |
| operacao | VARCHAR(50) | Sim | Tipo de operação realizada. |
| dados_anteriores | JSONB | Não | Dados anteriores à operação. |
| dados_novos | JSONB | Não | Dados posteriores à operação. |
| data_hora | TIMESTAMP | Sim | Data e horário da operação. |
| endereco_ip | VARCHAR(45) | Não | Endereço IP de origem. |

**Regras de auditoria:**

1. Alterações relevantes deverão gerar registros de auditoria.
2. O histórico deverá preservar os dados anteriores e posteriores à alteração, quando aplicável.
3. Os lançamentos e as correções de frequência deverão ser auditados.
4. O registro deverá identificar o usuário responsável pela operação.
5. A data e o horário da operação deverão ser armazenados independentemente da data à qual o dado original se refere.
6. Os registros de auditoria não deverão ser alterados ou excluídos por operações comuns do sistema.

---

## 4. Regras gerais de integridade

As seguintes regras deverão ser observadas na implementação do banco:

1. Todas as chaves primárias deverão ser obrigatórias e únicas.
2. As chaves estrangeiras deverão garantir a integridade dos relacionamentos.
3. Registros históricos não deverão ser excluídos quando sua remoção comprometer a trajetória escolar ou funcional.
4. As datas deverão respeitar a ordem cronológica dos eventos, observadas as exceções previstas para lançamentos retroativos.
5. Os campos de situação e classificação deverão utilizar valores controlados.
6. Os registros de frequência deverão manter a informação diária original.
7. O lançamento retroativo deverá ser permitido e identificado separadamente da data de referência.
8. As alterações de frequência deverão preservar o histórico anterior e posterior.
9. As notas deverão estar relacionadas a avaliações e matrículas válidas.
10. As avaliações deverão estar vinculadas a uma turma, disciplina e período letivo.
11. As declarações emitidas deverão preservar o conteúdo efetivamente gerado.
12. Os documentos digitais deverão permitir a identificação de sua localização física quando possuírem versão arquivada.
13. As permissões deverão ser atribuídas aos perfis, e cada usuário deverá possuir um único perfil.
14. As operações relevantes deverão ser registradas para auditoria.

## 5. Pontos que deverão ser detalhados nas próximas etapas

Algumas definições dependem de decisões de implementação e não devem ser presumidas neste documento:

- Regras de unicidade e formato da matrícula dos alunos.
- Estrutura definitiva das modalidades e etapas de ensino.
- Organização do arquivo ativo de alunos por turma.
- Detalhamento das movimentações escolares e seus possíveis destinos.
- Critérios de consolidação de frequência e tratamento de faltas abonadas.
- Fórmulas e critérios de cálculo dos resultados acadêmicos.
- Associação de disciplinas às séries e anos escolares.
- Política de armazenamento, versionamento e acesso aos documentos digitais.
- Regras de retenção e consulta dos registros de auditoria.
- Perfis autorizados a realizar lançamentos retroativos e alterações de frequência.

## 6. Considerações finais

Este dicionário de dados estabelece a referência inicial para a estrutura de informações do Sistema de Gestão Escolar.

Os tipos e restrições apresentados deverão orientar o modelo lógico, mas poderão receber refinamentos técnicos durante sua elaboração, desde que não contrariem as decisões aprovadas nos documentos anteriores.

A implementação física das tabelas deverá ocorrer somente após a aprovação das etapas de modelagem e arquitetura correspondentes.