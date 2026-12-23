# DOC-001 — Modelagem Conceitual do Sistema de Gestão Escolar

**Projeto:** Sistema de Gestão Escolar  
**Documento:** Modelagem Conceitual  
**Versão:** 1.0  
**Status:** Em análise  
**Abrangência:** Uma instituição de ensino

## 1. Introdução

Este documento apresenta a primeira proposta de modelagem conceitual do Sistema de Gestão Escolar, identificando as principais entidades, seus relacionamentos e as regras de negócio necessárias para o funcionamento da aplicação.

O objetivo é estabelecer uma estrutura de dados capaz de atender às necessidades administrativas da instituição, preservando informações históricas e permitindo sua utilização na emissão de documentos escolares e funcionais.

## 2. Domínios do sistema

O sistema será dividido nos seguintes domínios:

### 2.1. Gestão de pessoas
Responsável pelos dados pessoais e pela identificação das pessoas cadastradas na instituição.

### 2.2. Gestão de alunos
Responsável pelas informações escolares, matrículas, vínculos, turmas e histórico acadêmico.

### 2.3. Gestão de funcionários
Responsável pelas informações funcionais, cargos, funções, vínculos e histórico profissional.

### 2.4. Estrutura escolar
Responsável pelo gerenciamento de anos letivos, etapas de ensino, séries, turmas e turnos.

### 2.5. Arquivamento
Responsável pelo controle dos documentos físicos e digitais, localização de pastas, caixas e registros históricos.

### 2.6. Documentação
Responsável pela criação, emissão, armazenamento e consulta de declarações.

### 2.7. Administração
Responsável pelos usuários, permissões, configurações institucionais e auditoria.

## 3. Entidades conceituais

### 3.1. Pessoa
Armazena os dados de identificação pessoal.

A entidade será compartilhada pelos cadastros de alunos e funcionários, evitando duplicação de informações.

Principais atributos:
- Identificador.
- Nome completo.
- CPF.
- RG.
- Data de nascimento.
- Sexo.
- Naturalidade.
- UF de nascimento.
- Endereço.
- Telefone.
- E-mail.

### 3.2. Aluno
Representa o vínculo de uma pessoa com a instituição na condição de estudante.

Principais atributos:
- Identificador.
- Número de matrícula.
- Data de cadastro.
- Situação cadastral.
- Observações.

### 3.3. Responsável
Representa uma pessoa responsável pelo aluno.

Principais atributos:
- Identificador.
- Pessoa vinculada.
- Tipo de parentesco.
- Responsável legal.
- Responsável financeiro, quando aplicável.

### 3.4. Funcionário
Representa o vínculo profissional de uma pessoa com a instituição.

Principais atributos:
- Identificador.
- Matrícula funcional.
- Data de cadastro.
- Situação funcional.

### 3.5. Vínculo funcional
Registra cada período de trabalho de um funcionário na instituição.

Principais atributos:
- Identificador.
- Funcionário.
- Cargo.
- Função.
- Tipo de vínculo.
- Data de admissão.
- Data de desligamento.
- Motivo do desligamento.

### 3.6. Ano letivo
Representa um período escolar.

Principais atributos:
- Identificador.
- Ano.
- Data de início.
- Data de encerramento.
- Situação.

### 3.7. Etapa de ensino
Representa a modalidade ou etapa de ensino ofertada.

### 3.8. Série/Ano
Representa a etapa específica cursada pelo aluno.

### 3.9. Turma
Representa o agrupamento de alunos durante determinado período letivo.

Principais atributos:
- Identificador.
- Identificação da turma.
- Turno.
- Ano letivo.
- Série/Ano.
- Capacidade.

### 3.10. Matrícula escolar
Registra cada ingresso ou renovação de vínculo escolar.

Principais atributos:
- Identificador.
- Aluno.
- Ano letivo.
- Turma.
- Data da matrícula.
- Data de encerramento.
- Situação.
- Motivo de encerramento.

### 3.11. Histórico escolar
Representa os registros acadêmicos produzidos durante a trajetória do aluno na instituição.

Deverá preservar informações como:
- Ano letivo.
- Série/Ano.
- Turma.
- Turno.
- Modalidade.
- Resultado final.
- Situação ao término do período.

O histórico deverá ser construído a partir dos registros acadêmicos, sem depender exclusivamente da matrícula atual.

### 3.12. Arquivo físico
Representa a organização dos documentos em caixas e pastas.

Principais atributos:
- Identificador.
- Tipo de arquivo.
- Identificação.
- Localização.
- Situação.

### 3.13. Pasta de arquivo
Representa a unidade física de arquivamento de um aluno ou funcionário.

Principais atributos:
- Identificador.
- Tipo de registro.
- Identificação do titular.
- Caixa.
- Número da pasta.
- Data de arquivamento.

### 3.14. Documento
Representa um documento digital associado a um aluno, funcionário ou registro institucional.

Principais atributos:
- Identificador.
- Tipo documental.
- Nome do arquivo.
- Data de emissão.
- Localização digital.
- Situação.

### 3.15. Modelo de declaração
Representa os modelos utilizados para gerar documentos.

Principais atributos:
- Identificador.
- Nome.
- Finalidade.
- Conteúdo do modelo.
- Versão.
- Situação.

### 3.16. Declaração emitida
Registra cada documento efetivamente emitido.

Principais atributos:
- Identificador.
- Número de controle.
- Modelo utilizado.
- Titular.
- Data de emissão.
- Usuário responsável.
- Dados utilizados na emissão.
- Situação.

### 3.17. Usuário
Representa as pessoas autorizadas a acessar o sistema.

### 3.18. Perfil e permissão
Controlam as funcionalidades que cada usuário pode acessar e executar.

### 3.19. Registro de auditoria
Armazena informações sobre operações relevantes realizadas no sistema.

## 4. Relacionamentos conceituais

1. Uma Pessoa pode possuir um cadastro de Aluno.
2. Uma Pessoa pode possuir um cadastro de Funcionário.
3. Um Aluno pode possuir vários Responsáveis.
4. Uma Pessoa pode ser responsável por vários Alunos.
5. Um Funcionário pode possuir vários Vínculos Funcionais ao longo do tempo.
6. Um Ano Letivo pode possuir várias Turmas.
7. Uma Série/Ano pode possuir várias Turmas.
8. Uma Turma pertence a um Ano Letivo e a uma Série/Ano.
9. Um Aluno pode possuir várias Matrículas Escolares ao longo de sua trajetória.
10. Uma Matrícula Escolar pertence a um Ano Letivo e a uma Turma.
11. Um Aluno pode possuir vários registros históricos.
12. Um registro arquivístico pertence a um titular.
13. Uma Caixa de Arquivo pode conter várias Pastas.
14. Uma Pasta de Arquivo está associada a um titular.
15. Um Modelo de Declaração pode originar várias Declarações Emitidas.
16. Uma Declaração Emitida possui um titular e um usuário responsável pela emissão.
17. Um Usuário pode realizar várias operações registradas na Auditoria.

## 5. Regras de negócio preliminares

### RN-001 — Preservação cadastral
Cadastros de alunos e funcionários não deverão ser excluídos fisicamente quando seus vínculos forem encerrados.

### RN-002 — Histórico escolar
Toda matrícula deverá preservar os dados referentes ao respectivo período letivo.

### RN-003 — Histórico funcional
Toda alteração de vínculo funcional deverá preservar o período e as informações anteriores.

### RN-004 — Situação do aluno
A situação atual do aluno deverá refletir seus vínculos escolares, mas não poderá apagar sua trajetória acadêmica.

### RN-005 — Situação do funcionário
O encerramento de um vínculo funcional não deverá excluir o cadastro da pessoa nem seu histórico profissional.

### RN-006 — Arquivo-morto
A transferência de um registro para o arquivo-morto deverá preservar sua identificação e histórico.

### RN-007 — Declarações
Toda declaração emitida deverá possuir registro histórico próprio, incluindo o conteúdo utilizado na emissão.

### RN-008 — Integridade
Não será permitido associar matrículas a turmas inexistentes ou períodos letivos incompatíveis.

### RN-009 — Segurança
Operações administrativas deverão respeitar as permissões do usuário autenticado.

### RN-010 — Auditoria
Alterações relevantes deverão registrar usuário, data, operação e identificação do registro afetado.

## 6. Considerações finais

A modelagem apresentada estabelece a estrutura inicial do domínio do Sistema de Gestão Escolar.

O modelo deverá ser validado antes da elaboração do diagrama Entidade-Relacionamento e da definição das estruturas físicas do banco de dados.

Novas entidades e atributos poderão ser incorporados durante o refinamento dos requisitos, desde que preservadas as regras de integridade e o histórico institucional.