# Histórico de Alterações

Este documento registra as alterações realizadas no Sistema de Gestão Escolar, incluindo criação e atualização de documentos, implementação de funcionalidades, correções e decisões técnicas.

Cada alteração deverá possuir um identificador sequencial e seguir o padrão estabelecido neste documento.

---

## C-0001

**Data:** 2026-12-23

**Tipo:** Estruturação

**Commit**

```text
docs: cria estrutura inicial do projeto
```

**Documento**

| Arquivo | Versão |
|---|---|
| README.md | 1.0 |
| AUTHORS.md | 1.0 |
| INDEX.md | 1.0 |
| HISTORY.md | 1.0 |

**Descrição**

- Criação da documentação institucional inicial do projeto.
- Definição dos objetivos e escopo geral do sistema.
- Identificação do responsável pelo projeto.
- Organização do índice de documentação técnica.
- Criação do histórico de alterações.
- Definição da estrutura inicial de diretórios.

**Responsável:** [AUT-001](AUTHORS.md)

**Status:** Em elaboração

---

## Padrão de identificação

Os registros deverão utilizar identificadores sequenciais, iniciando em `C-0001`.

Exemplos:

- C-0001
- C-0002
- C-0003

## Orientações

- Cada alteração relevante deverá possuir um registro próprio.
- Os registros existentes não deverão ser removidos.
- As datas deverão corresponder à realização da alteração.
- O campo **Commit** deverá apresentar a mensagem utilizada no Git.
- O campo **Documento** deverá identificar os arquivos modificados e suas respectivas versões.
- O status deverá indicar a situação da alteração.
- Os registros deverão seguir rigorosamente este modelo.

## C-0004

**Data:** 2026-12-23

**Tipo:** Modelagem

**Commit**

```text
docs: aprova modelagem conceitual
```

**Documento**

| Arquivo | Versão |
|---|---|
| docs/modelagem-conceitual.md | 1.0 |

**Descrição**

- Aprovação da modelagem conceitual do Sistema de Gestão Escolar.
- Definição dos domínios e entidades principais.
- Estabelecimento dos relacionamentos conceituais.
- Definição das regras de negócio preliminares.
- Autorização para elaboração do modelo Entidade-Relacionamento.

**Responsável:** [AUT-001](../AUTHORS.md)

**Status:** ✅ Aprovado


## C-005

**Data:** 2026-12-29

**Tipo:** Modelagem de Dados

**Commit**

```text
docs: adiciona modelo entidade-relacionamento
```

**Documento**

| Arquivo | Versão |
|---|---|
| `docs/modelagem/modelo-der.md` | 1.3 |

**Descrição**

- Adiciona o modelo entidade-relacionamento do Sistema de Gestão Escolar.
- Define as entidades, atributos, chaves e relacionamentos.
- Contempla cadastros de alunos, responsáveis e funcionários.
- Estrutura o histórico escolar, frequência diária e avaliações.
- Define a organização do arquivo físico e digital.
- Contempla declarações, usuários, permissões e auditoria.
- Registra as regras de negócio e restrições de integridade.

**Responsável:** [AUT-001](../AUTHORS.md)

**Status:** ✅ Aprovado


## C-006

**Data:** 2026-12-29

**Tipo:** Modelagem UML

**Commit**

```text
docs: adiciona diagramas UML do sistema
```

**Documento**

| Arquivo | Versão |
|---|---|
| `docs/modelagem/diagrama-uml.md` | 1.0 |

**Descrição**

- Adiciona os diagramas UML do Sistema de Gestão Escolar.
- Representa as classes de cadastro e estrutura escolar.
- Representa os relacionamentos da vida acadêmica.
- Estrutura os diagramas de arquivo físico, digital e declarações.
- Representa usuários, perfis, permissões e auditoria.
- Documenta as responsabilidades das classes e regras gerais de relacionamento.

**Responsável:** [AUT-001](../AUTHORS.md)

**Status:** ✅ Aprovado


## C-007

**Data:** 2026-12-29

**Tipo:** Modelagem de Dados

**Commit**

```text
docs: adiciona dicionario de dados
```

**Documento**

| Arquivo | Versão |
|---|---|
| docs/modelagem/dicionario-dados.md | 1.1 |

**Descrição**

- Criação do dicionário de dados do Sistema de Gestão Escolar.
- Definição dos atributos, tipos de dados e restrições das entidades.
- Documentação dos registros diários de frequência e lançamentos retroativos.
- Definição do controle de alterações e auditoria da frequência.
- Documentação das avaliações e notas sem fórmulas de cálculo definidas.
- Definição da relação entre documentos digitais, pastas e caixas físicas.

**Responsável:** [AUT-001](../AUTHORS.md)

**Status:** ✅ Aprovado


## C-008

**Data:** 2026-12-29

**Tipo:** Arquitetura de Sistema

**Commit**

```text
docs: adiciona arquitetura geral do sistema
```

**Documento**

| Arquivo | Versão |
|---|---|
| docs/arquitetura/arquitetura-geral.md | 1.0 |

**Descrição**

- Documento de arquitetura geral elaborado e aprovado.
- Definida a arquitetura cliente-servidor em três camadas.
- Estabelecida a aplicação modular como organização inicial do sistema.
- Definidas as tecnologias principais do projeto.
- Estabelecidas diretrizes de comunicação, armazenamento, segurança e auditoria.
- Registradas as decisões técnicas que serão detalhadas nos próximos documentos.

**Responsável:** [AUT-001](../AUTHORS.md)

**Status:** ✅ Aprovado


## C-009

**Data:** 2026-12-29

**Tipo:** Arquitetura Frontend

**Commit**

```text
docs: adiciona arquitetura frontend
```

**Documento**

| Arquivo | Versão |
|---|---|
| docs/arquitetura/arquitetura-frontend.md | 1.0 |

**Descrição**

- Documento de arquitetura frontend elaborado e aprovado.
- Definido o uso de HTML5, CSS3 e JavaScript puro.
- Estabelecida a organização modular do frontend.
- Definida a estrutura de páginas, componentes, serviços e utilitários.
- Estabelecidas diretrizes de comunicação com a API REST.
- Documentados padrões de responsividade, acessibilidade, segurança e testes.
- Mantida a decisão de não utilizar frameworks frontend nesta etapa.

**Responsável:** [AUT-001](../AUTHORS.md)

**Status:** ✅ Aprovado