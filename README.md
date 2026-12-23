# Sistema de Gestão Escolar

Sistema web para gerenciamento de informações escolares, controle de alunos e funcionários, organização do arquivo escolar e emissão de documentos institucionais.

## 1. Sobre o projeto

O Sistema de Gestão Escolar tem como finalidade centralizar e organizar as informações administrativas e escolares de uma instituição de ensino.

A aplicação permitirá gerenciar os registros de alunos e funcionários, controlar seus vínculos com a instituição, preservar históricos escolares e funcionais, organizar documentos físicos e digitais e emitir declarações a partir das informações armazenadas no sistema.

O projeto será desenvolvido inicialmente com tecnologias web fundamentais, mantendo uma arquitetura modular que possibilite sua expansão e evolução tecnológica.

## 2. Objetivos

- Centralizar os cadastros de alunos e funcionários.
- Gerenciar vínculos ativos e inativos.
- Preservar o histórico escolar dos alunos.
- Preservar o histórico funcional dos funcionários.
- Organizar o arquivo escolar e o arquivo-morto.
- Controlar a localização de caixas e pastas físicas.
- Gerenciar documentos digitais.
- Emitir declarações escolares e funcionais.
- Disponibilizar consultas e relatórios administrativos.
- Garantir segurança, integridade e rastreabilidade das informações.

## 3. Funcionalidades previstas

### 3.1. Dashboard
Painel inicial com indicadores e informações administrativas da instituição.

### 3.2. Gestão de alunos
Cadastro, consulta, edição e gerenciamento da situação cadastral dos alunos.

### 3.3. Gestão de funcionários
Cadastro, consulta, edição e gerenciamento dos vínculos funcionais.

### 3.4. Estrutura escolar
Gerenciamento de anos letivos, etapas de ensino, séries, turmas e turnos.

### 3.5. Histórico escolar e funcional
Armazenamento e consulta da trajetória escolar dos alunos e dos vínculos profissionais dos funcionários.

### 3.6. Arquivo escolar
Gerenciamento do arquivo ativo e do arquivo-morto, incluindo localização física e digital dos registros.

### 3.7. Declarações
Geração de documentos institucionais com preenchimento automático a partir dos dados cadastrados.

### 3.8. Relatórios
Consultas e relatórios administrativos e estatísticos.

### 3.9. Administração
Gerenciamento de usuários, perfis, permissões e configurações institucionais.

## 4. Tecnologias

### Frontend
- HTML5
- CSS3
- JavaScript (Vanilla JS)

### Backend
- Node.js
- Express

### Banco de dados
- PostgreSQL

### Ferramentas de desenvolvimento
- Visual Studio Code
- Git
- GitHub

## 5. Arquitetura

O sistema adotará uma arquitetura modular, dividida em três camadas principais:

- **Frontend:** responsável pela interface e interação com os usuários.
- **Backend:** responsável pelas regras de negócio, validações, autenticação e comunicação com o banco de dados.
- **Banco de dados:** responsável pelo armazenamento persistente e integridade das informações.

A comunicação entre frontend e backend será realizada por meio de uma API REST.

## 6. Organização do projeto

```text
sistema-gestao-escolar/
│
├── docs/
│   ├── modelagem/
│   ├── arquitetura/
│   ├── requisitos/
│   ├── api/
│   └── database/
│
├── frontend/
│   ├── pages/
│   └── assets/
│       ├── css/
│       ├── js/
│       └── img/
│
├── backend/
│   └── src/
│       ├── config/
│       ├── database/
│       ├── controllers/
│       ├── services/
│       ├── repositories/
│       ├── routes/
│       ├── middlewares/
│       ├── validators/
│       └── utils/
│
├── database/
│   ├── migrations/
│   ├── seeds/
│   ├── scripts/
│   └── backups/
│
├── AUTHORS.md
├── HISTORY.md
├── INDEX.md
├── README.md
├── .env.example
└── .gitignore
```

## 7. Documentação

A documentação técnica e funcional será mantida no diretório `docs/`.

Os documentos serão organizados por categorias, contemplando requisitos, modelagem de dados, arquitetura, API e banco de dados.

Os arquivos institucionais da raiz serão utilizados para apresentação, identificação dos responsáveis, índice documental e histórico de alterações.

## 8. Diretrizes de desenvolvimento

- Desenvolver cada módulo de maneira independente e organizada.
- Preservar a integridade dos dados.
- Evitar exclusões físicas de registros históricos.
- Documentar as regras de negócio.
- Versionar as alterações utilizando Git.
- Manter um histórico dos documentos e das implementações.
- Priorizar segurança e proteção dos dados pessoais.
- Garantir que a arquitetura permita futuras expansões.

## 9. Situação do projeto

**Fase atual:** Planejamento e modelagem.

**Próximas atividades:**
- Conclusão da modelagem conceitual.
- Elaboração do modelo Entidade-Relacionamento.
- Desenvolvimento dos diagramas UML.
- Elaboração do dicionário de dados.
- Definição do modelo lógico e físico do banco de dados.

## 10. Licença

Licença ainda não definida.