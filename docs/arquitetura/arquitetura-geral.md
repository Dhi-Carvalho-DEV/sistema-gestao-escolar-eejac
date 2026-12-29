# DOC-005 — Arquitetura Geral

**Código:** DOC-005  
**Título:** Arquitetura Geral do Sistema  
**Versão:** 1.0  
**Status:** Aprovada 
**Diretório:** `docs/arquitetura/`  
**Arquivo:** `arquitetura-geral.md`  
**Data:** 2026-12-29

---

## 1. Objetivo

Este documento define a arquitetura geral do Sistema de Gestão Escolar, estabelecendo sua organização técnica, os componentes principais, a comunicação entre as camadas e os princípios que orientarão o desenvolvimento.

A arquitetura deverá proporcionar uma estrutura organizada, segura, modular e de fácil manutenção, permitindo que os módulos sejam desenvolvidos e evoluídos sem comprometer o funcionamento dos demais.

O documento também servirá como referência para os documentos específicos de arquitetura do frontend, backend e banco de dados.

## 2. Visão geral da arquitetura

O sistema adotará uma arquitetura cliente-servidor, organizada em três camadas principais:

1. **Frontend:** responsável pela interface com os usuários e pela interação com as funcionalidades do sistema.
2. **Backend:** responsável pelas regras de negócio, validações, autenticação, autorização e processamento das solicitações.
3. **Banco de dados:** responsável pelo armazenamento centralizado e persistente das informações.

A comunicação entre frontend e backend será realizada por meio de uma API REST. O backend será o único responsável por acessar diretamente o banco de dados.

### 2.1. Representação da arquitetura

```mermaid
flowchart TB
    U["Usuários do Sistema"]

    subgraph CLIENTE["Camada de Apresentação"]
        F["Frontend<br/>HTML5, CSS3 e JavaScript"]
        UI["Interfaces e módulos"]
        F --> UI
    end

    subgraph SERVIDOR["Camada de Aplicação"]
        API["API REST<br/>Node.js + Express"]
        AUTH["Autenticação e autorização"]
        CTRL["Controllers"]
        SERVICE["Services<br/>Regras de negócio"]
        REPO["Repositories<br/>Acesso aos dados"]

        API --> AUTH
        AUTH --> CTRL
        CTRL --> SERVICE
        SERVICE --> REPO
    end

    subgraph DADOS["Camada de Persistência"]
        DB[("PostgreSQL")]
    end

    U --> F
    UI <-->|"Requisições e respostas HTTP"| API
    REPO --> DB
```

A representação apresenta a separação de responsabilidades entre as camadas. O frontend não terá acesso direto ao PostgreSQL, e as regras de negócio serão executadas no backend.

## 3. Tecnologias adotadas

As tecnologias inicialmente definidas para o projeto são:

| Camada | Tecnologia | Responsabilidade |
|---|---|---|
| Frontend | HTML5 | Estrutura das páginas |
| Frontend | CSS3 | Estilização e responsividade |
| Frontend | JavaScript | Interatividade e comunicação com a API |
| Backend | Node.js | Ambiente de execução JavaScript |
| Backend | Express | Estruturação do servidor e das rotas |
| Comunicação | API REST | Integração entre frontend e backend |
| Banco de dados | PostgreSQL | Persistência dos dados |
| Versionamento | Git | Controle de versões |
| Repositório | GitHub | Hospedagem e colaboração no código |

Bibliotecas auxiliares poderão ser incorporadas durante o desenvolvimento, desde que sua utilização seja justificada e documentada.

A seleção de bibliotecas específicas para autenticação, validação, testes e documentação da API será detalhada nos documentos de arquitetura correspondentes.

## 4. Organização arquitetural

O sistema será desenvolvido com uma arquitetura modular, na qual cada módulo representa um conjunto de funcionalidades relacionadas a uma área da gestão escolar.

A modularização deverá organizar o código sem transformar cada módulo em uma aplicação independente. Inicialmente, o sistema será uma aplicação única, com backend centralizado e banco de dados compartilhado.

Essa abordagem reduz a complexidade operacional e facilita a manutenção, mantendo a possibilidade de evolução futura.

### 4.1. Módulos funcionais

| Código | Módulo | Responsabilidades |
|---|---|---|
| MOD-001 | Dashboard | Indicadores, resumos e informações gerais |
| MOD-002 | Alunos | Cadastro, consulta e gerenciamento de alunos |
| MOD-003 | Funcionários | Cadastro e gerenciamento de funcionários e vínculos funcionais |
| MOD-004 | Estrutura Escolar | Anos letivos, etapas, séries, turmas, turnos e disciplinas |
| MOD-005 | Histórico | Histórico escolar, frequência, avaliações, notas e movimentações |
| MOD-006 | Arquivo | Arquivo ativo, arquivo morto e localização física de documentos |
| MOD-007 | Declarações | Modelos, emissão e gerenciamento de declarações |
| MOD-008 | Relatórios | Consultas, relatórios e documentos gerenciais |
| MOD-009 | Administração | Usuários, perfis, permissões e configurações |

Os módulos deverão respeitar as dependências entre as funcionalidades e compartilhar informações por meio das interfaces internas do backend.

### 4.2. Separação de responsabilidades

A arquitetura deverá observar as seguintes responsabilidades:

- **Frontend:** apresentar dados, receber informações dos usuários e realizar solicitações à API.
- **Controllers:** receber as requisições HTTP, organizar os parâmetros e encaminhar as operações.
- **Services:** executar as regras de negócio e coordenar operações.
- **Repositories:** centralizar as operações de leitura e escrita no banco de dados.
- **Middlewares:** executar verificações intermediárias, como autenticação e autorização.
- **Validators:** verificar a validade dos dados recebidos.
- **Database:** manter a conexão e os recursos relacionados à persistência.

Nenhuma regra de negócio importante deverá depender exclusivamente de validações realizadas no frontend.

## 5. Comunicação entre as camadas

A comunicação entre frontend e backend ocorrerá por meio de requisições HTTP utilizando a API REST.

As respostas serão estruturadas em JSON, exceto quando uma funcionalidade exigir outro formato, como a geração ou disponibilização de arquivos.

### 5.1. Fluxo básico de comunicação

1. O usuário realiza uma ação na interface.
2. O frontend valida os campos necessários para melhorar a experiência de utilização.
3. O frontend envia uma requisição HTTP para a API.
4. O backend recebe a requisição e verifica autenticação e permissões.
5. O controller encaminha a operação para o service correspondente.
6. O service executa as regras de negócio.
7. O repository realiza as operações necessárias no PostgreSQL.
8. O backend retorna uma resposta ao frontend.
9. O frontend apresenta o resultado ao usuário.

### 5.2. Padrão de comunicação

A API deverá seguir convenções REST, utilizando métodos HTTP conforme a finalidade da operação.

| Método | Finalidade | Exemplo |
|---|---|---|
| GET | Consultar informações | `GET /api/alunos` |
| POST | Criar registros | `POST /api/alunos` |
| PUT | Atualizar integralmente um recurso | `PUT /api/alunos/15` |
| PATCH | Atualizar parcialmente um recurso | `PATCH /api/alunos/15` |
| DELETE | Remover ou solicitar remoção de um recurso | `DELETE /api/alunos/15` |

A utilização de `DELETE` deverá respeitar as regras de preservação do histórico escolar e dos registros administrativos. A exclusão física de registros históricos não deverá ser realizada quando comprometer a integridade das informações.

## 6. Arquitetura de armazenamento

O PostgreSQL será o banco de dados relacional oficial do sistema.

O armazenamento será centralizado no servidor, garantindo que os usuários autorizados consultem e atualizem uma base de dados consistente.

### 6.1. Diretrizes

- O banco de dados será acessado exclusivamente pelo backend.
- As operações deverão respeitar as restrições de integridade.
- Operações que envolvam múltiplas alterações relacionadas deverão utilizar transações quando necessário.
- Os dados históricos deverão ser preservados conforme as regras de negócio.
- As informações sensíveis deverão receber proteção adequada.
- Deverão existir rotinas de backup e procedimentos de recuperação.
- A estrutura do banco será controlada por migrations versionadas.

### 6.2. Documentos digitais

O sistema deverá permitir o registro e gerenciamento de documentos digitais relacionados aos alunos, funcionários e demais processos administrativos.

Os arquivos poderão ser armazenados em diretório controlado no servidor ou em serviço de armazenamento compatível, conforme a decisão técnica detalhada na arquitetura do banco de dados e na implementação do módulo de arquivos.

O PostgreSQL armazenará os metadados e os relacionamentos dos documentos, enquanto o arquivo digital poderá permanecer em armazenamento próprio.

Quando existir uma cópia física, o registro deverá permitir identificar a pasta e a caixa correspondentes, conforme definido no dicionário de dados.

## 7. Segurança da aplicação

A segurança deverá ser considerada desde o início do desenvolvimento.

O sistema deverá implementar:

- Autenticação individual dos usuários.
- Controle de acesso baseado em perfis e permissões.
- Proteção das rotas e operações da API.
- Validação dos dados recebidos.
- Proteção contra consultas SQL inseguras, utilizando consultas parametrizadas.
- Armazenamento seguro de credenciais, utilizando hash apropriado para senhas.
- Comunicação protegida por HTTPS no ambiente de produção.
- Gerenciamento seguro de sessões ou tokens de autenticação.
- Registro de operações relevantes para auditoria.

### 7.1. Controle de acesso

Cada usuário terá exatamente um perfil, conforme definido na modelagem aprovada.

As permissões associadas ao perfil determinarão quais módulos, funcionalidades e operações estarão disponíveis.

A autorização deverá ser verificada no backend, não sendo suficiente ocultar opções ou botões na interface.

## 8. Auditoria e rastreabilidade

O sistema deverá manter registros de operações relevantes para garantir a rastreabilidade das alterações realizadas.

A auditoria deverá contemplar, entre outras operações:

- Inclusão de registros.
- Alteração de informações cadastrais.
- Alterações em frequência e avaliações.
- Movimentações escolares.
- Emissão de declarações.
- Operações relacionadas ao arquivo.
- Alterações em usuários, perfis e permissões.

Os registros de auditoria deverão identificar, quando aplicável:

- Usuário responsável.
- Tipo de operação.
- Entidade ou registro afetado.
- Data e horário.
- Valores anteriores e posteriores, quando necessário.

A auditoria deverá respeitar as regras de acesso e proteção dos dados armazenados.

## 9. Histórico e preservação dos dados

O sistema deverá preservar a trajetória escolar e funcional dos registros, evitando que alterações cadastrais ou mudanças de situação eliminem informações históricas.

Para os alunos, deverão ser mantidas informações sobre matrículas, turmas, anos letivos, frequência, avaliações, notas e movimentações.

Para os funcionários, deverão ser preservados os vínculos funcionais e seus respectivos períodos.

A mudança de situação de um aluno ou funcionário não deverá implicar automaticamente a exclusão de seus registros.

## 10. Geração de declarações e relatórios

A geração de declarações será integrada ao sistema e deverá utilizar informações cadastradas e relacionadas aos registros escolares e funcionais.

O sistema deverá:

- Disponibilizar modelos configuráveis de declaração.
- Permitir a seleção do tipo de declaração.
- Recuperar os dados necessários do cadastro e do histórico.
- Gerar documentos para visualização, impressão ou exportação.
- Registrar as declarações emitidas.
- Preservar os dados utilizados no momento da emissão.

Os dados da declaração emitida deverão representar um retrato das informações utilizadas naquele momento, conforme a modelagem aprovada.

Os relatórios deverão utilizar consultas controladas pelo backend, respeitando as permissões do usuário.

## 11. Ambientes de execução

O desenvolvimento deverá considerar, inicialmente, dois ambientes:

| Ambiente | Finalidade |
|---|---|
| Desenvolvimento | Construção, testes e validação das funcionalidades |
| Produção | Utilização do sistema pela escola |

O ambiente de desenvolvimento deverá permitir a execução local do frontend, backend e PostgreSQL.

O ambiente de produção deverá utilizar servidor configurado adequadamente, com proteção de acesso, HTTPS, backups e monitoramento operacional.

A definição de infraestrutura, hospedagem, domínio e estratégia de implantação será detalhada posteriormente.

## 12. Versionamento e evolução

O projeto utilizará Git para controle de versões.

As alterações deverão ser organizadas em commits que identifiquem claramente a finalidade da mudança.

A estrutura do banco de dados deverá evoluir por meio de migrations, permitindo acompanhar as alterações realizadas ao longo do desenvolvimento.

Os documentos técnicos deverão acompanhar a evolução da implementação, mantendo coerência entre os requisitos, modelos de dados e arquitetura.

## 13. Manutenção e expansão futura

A arquitetura deverá permitir:

- Inclusão de novos módulos.
- Evolução das funcionalidades existentes.
- Ampliação dos relatórios.
- Inclusão de novos modelos de documentos.
- Aperfeiçoamento das permissões.
- Integração futura com outros sistemas, quando necessário.

Embora o escopo inicial seja de uma única escola, a organização interna deverá evitar dependências desnecessárias que dificultem uma futura ampliação.

A possibilidade de expansão não deverá introduzir complexidade desnecessária na primeira versão.

## 14. Decisões arquiteturais consolidadas

| Código | Decisão | Definição |
|---|---|---|
| ARQ-001 | Estilo arquitetural | Cliente-servidor |
| ARQ-002 | Organização | Arquitetura em três camadas |
| ARQ-003 | Frontend | HTML5, CSS3 e JavaScript |
| ARQ-004 | Backend | Node.js e Express |
| ARQ-005 | Comunicação | API REST |
| ARQ-006 | Banco de dados | PostgreSQL |
| ARQ-007 | Persistência | Centralizada no servidor |
| ARQ-008 | Organização interna | Aplicação modular |
| ARQ-009 | Escopo inicial | Uma escola |
| ARQ-010 | Controle de acesso | Perfis e permissões |
| ARQ-011 | Auditoria | Registro de operações relevantes |
| ARQ-012 | Versionamento | Git |

## 15. Decisões técnicas pendentes

Algumas decisões deverão ser detalhadas nos próximos documentos ou durante a implementação.

| Assunto | Situação | Documento ou etapa |
|---|---|---|
| Organização interna do frontend | A detalhar | DOC-006 |
| Estratégia de componentes e serviços frontend | A detalhar | DOC-006 |
| Organização de controllers, services e repositories | A detalhar | DOC-007 |
| Estratégia de autenticação e gerenciamento de tokens | A detalhar | DOC-007 |
| Padrão de tratamento de erros da API | A detalhar | DOC-007 |
| Estratégia de migrations | A detalhar | DOC-008 |
| Índices e restrições do banco | A detalhar | DOC-008 |
| Armazenamento físico dos arquivos digitais | A definir tecnicamente | DOC-008 |
| Política e periodicidade de backups | A definir | Etapa de implantação |
| Hospedagem e infraestrutura de produção | A definir | Etapa de implantação |

As decisões pendentes não impedem a definição da arquitetura geral, mas deverão ser resolvidas antes das respectivas implementações.

## 16. Documentos relacionados

| Código | Documento | Relação |
|---|---|---|
| DOC-001 | Modelagem Conceitual | Define as entidades e os conceitos do domínio |
| DOC-002 | Modelo Entidade-Relacionamento | Define os relacionamentos entre entidades |
| DOC-003 | Diagrama UML | Representa a organização estrutural do sistema |
| DOC-004 | Dicionário de Dados | Define os atributos e características dos dados |
| DOC-006 | Arquitetura Frontend | Detalha a camada de apresentação |
| DOC-007 | Arquitetura Backend | Detalha a camada de aplicação |
| DOC-008 | Arquitetura do Banco de Dados | Detalha a camada de persistência |

---

**Fim do DOC-005 — Arquitetura Geral**

**Responsável:** [AUT-001](../AUTHORS.md)

**Status:** Aprovada