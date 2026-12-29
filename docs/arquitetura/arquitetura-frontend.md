# DOC-006 — Arquitetura Frontend

**Código:** DOC-006  
**Título:** Arquitetura Frontend  
**Versão:** 1.0  
**Status:** Aprovado  
**Diretório:** `docs/arquitetura/`  
**Arquivo:** `arquitetura-frontend.md`  
**Data:** 2026-12-29

---

## 1. Objetivo

Este documento define a arquitetura da camada frontend do Sistema de Gestão Escolar, estabelecendo sua organização, tecnologias, estrutura de diretórios, padrões de desenvolvimento e comunicação com o backend.

O frontend será responsável pela apresentação das informações, interação com os usuários e solicitação das operações disponibilizadas pela API REST.

A estrutura deverá ser modular, reutilizável, responsiva e de fácil manutenção, permitindo que os módulos funcionais sejam desenvolvidos e evoluídos de maneira organizada.

## 2. Tecnologias adotadas

O desenvolvimento do frontend utilizará exclusivamente as tecnologias fundamentais da Web, sem a adoção de frameworks JavaScript nesta etapa.

| Tecnologia | Responsabilidade |
|---|---|
| HTML5 | Estrutura e organização semântica das páginas |
| CSS3 | Estilização, identidade visual e responsividade |
| JavaScript puro | Interatividade, manipulação da interface e comunicação com a API |
| Fetch API | Comunicação HTTP com o backend |
| ES Modules | Organização e reutilização dos arquivos JavaScript |

### 2.1. Diretrizes tecnológicas

O projeto deverá observar as seguintes diretrizes:

- Não utilizar React, Vue, Angular, Next.js ou outros frameworks frontend.
- Organizar o JavaScript em módulos independentes.
- Utilizar recursos nativos dos navegadores sempre que possível.
- Evitar dependências externas sem necessidade técnica justificada.
- Priorizar compatibilidade com navegadores modernos.
- Manter separação entre estrutura, apresentação e comportamento.

A eventual adoção de novas tecnologias deverá ser avaliada e documentada antes de sua implementação.

## 3. Responsabilidades do frontend

O frontend será responsável por:

1. Apresentar as interfaces do sistema.
2. Disponibilizar os formulários de cadastro e consulta.
3. Capturar e organizar os dados informados pelos usuários.
4. Realizar validações iniciais dos formulários.
5. Enviar requisições à API REST.
6. Apresentar os resultados recebidos do backend.
7. Exibir mensagens de sucesso, erro e confirmação.
8. Controlar os elementos visuais conforme as permissões do usuário.
9. Disponibilizar interfaces responsivas e acessíveis.
10. Facilitar a navegação entre os módulos.

O frontend não será responsável por executar regras de negócio críticas, acessar diretamente o PostgreSQL ou substituir as validações realizadas pelo backend.

## 4. Organização arquitetural

O frontend adotará uma organização modular baseada em páginas, componentes reutilizáveis, serviços e utilitários.

Cada módulo funcional possuirá seus próprios arquivos e responsabilidades, evitando que toda a lógica da aplicação fique concentrada em um único arquivo JavaScript.

A navegação inicial será baseada em páginas HTML independentes, compartilhando recursos visuais e funcionalidades comuns.

Essa abordagem permite manter uma estrutura simples, sem exigir a implementação de uma Single Page Application (SPA).

### 4.1. Representação da arquitetura

```mermaid
flowchart TB
    USER["Usuário"]

    subgraph FRONT["Frontend"]
        PAGES["Páginas HTML"]
        CSS["CSS global e modular"]
        APP["app.js"]
        COMPONENTS["Componentes reutilizáveis"]
        MODULES["Módulos funcionais"]
        SERVICES["Serviços de comunicação"]
        UTILS["Utilitários"]

        PAGES --> APP
        APP --> COMPONENTS
        APP --> MODULES
        MODULES --> SERVICES
        MODULES --> UTILS
        COMPONENTS --> CSS
    end

    subgraph BACK["Backend"]
        API["API REST"]
    end

    USER --> PAGES
    SERVICES <-->|"HTTP / JSON"| API
```

A estrutura apresenta a relação entre as páginas, os recursos compartilhados, os módulos funcionais e a comunicação com o backend.

## 5. Estrutura de diretórios

O frontend seguirá a seguinte organização:

```text
frontend/
├── index.html
│
├── pages/
│   ├── dashboard.html
│   ├── alunos.html
│   ├── funcionarios.html
│   ├── turmas.html
│   ├── arquivo.html
│   ├── declaracoes.html
│   ├── relatorios.html
│   └── configuracoes.html
│
└── assets/
    ├── css/
    │   ├── global.css
    │   ├── layout.css
    │   ├── components.css
    │   └── responsive.css
    │
    ├── js/
    │   ├── app.js
    │   │
    │   ├── config/
    │   │   ├── api.js
    │   │   └── environment.js
    │   │
    │   ├── services/
    │   │   ├── api.service.js
    │   │   └── auth.service.js
    │   │
    │   ├── utils/
    │   │   ├── formatters.js
    │   │   ├── validators.js
    │   │   └── helpers.js
    │   │
    │   ├── components/
    │   │   ├── sidebar.js
    │   │   ├── header.js
    │   │   ├── modal.js
    │   │   ├── table.js
    │   │   ├── notification.js
    │   │   └── pagination.js
    │   │
    │   └── modules/
    │       ├── dashboard/
    │       │   └── dashboard.js
    │       ├── alunos/
    │       │   └── alunos.js
    │       ├── funcionarios/
    │       │   └── funcionarios.js
    │       ├── estrutura-escolar/
    │       │   └── estrutura-escolar.js
    │       ├── historico/
    │       │   └── historico.js
    │       ├── arquivo/
    │       │   └── arquivo.js
    │       ├── declaracoes/
    │       │   └── declaracoes.js
    │       ├── relatorios/
    │       │   └── relatorios.js
    │       └── configuracoes/
    │           └── configuracoes.js
```

Essa estrutura representa a organização de referência. Arquivos adicionais poderão ser criados conforme a necessidade de cada módulo, mantendo o padrão estabelecido.

### 5.1. Arquivos HTML

Cada página deverá representar uma área funcional do sistema.

Responsabilidades:

- Definir a estrutura semântica da página.
- Identificar os elementos necessários para o módulo.
- Carregar os arquivos CSS correspondentes.
- Importar o ponto de entrada JavaScript necessário.
- Disponibilizar elementos acessíveis para interação.

As páginas deverão evitar a concentração de estilos e scripts diretamente no HTML.

### 5.2. Arquivos CSS

Os arquivos CSS serão organizados de acordo com suas responsabilidades.

| Arquivo | Responsabilidade |
|---|---|
| `global.css` | Variáveis, tipografia, cores e estilos básicos |
| `layout.css` | Estrutura geral, navegação, cabeçalho e áreas principais |
| `components.css` | Botões, formulários, tabelas, modais e elementos reutilizáveis |
| `responsive.css` | Ajustes para diferentes tamanhos de tela |

Os estilos específicos de um módulo poderão ser organizados em arquivos adicionais quando necessário.

### 5.3. Arquivos JavaScript

Os arquivos JavaScript deverão utilizar módulos ES nativos, com importações e exportações explícitas.

Cada arquivo deverá possuir uma responsabilidade definida.

A lógica de apresentação de um módulo não deverá ser concentrada em `app.js`, que atuará como ponto de inicialização e organização dos recursos compartilhados.

## 6. Organização dos módulos funcionais

Cada módulo deverá possuir sua própria lógica de apresentação e comunicação com os serviços correspondentes.

| Código | Módulo | Arquivo principal |
|---|---|---|
| MOD-001 | Dashboard | `dashboard/dashboard.js` |
| MOD-002 | Alunos | `alunos/alunos.js` |
| MOD-003 | Funcionários | `funcionarios/funcionarios.js` |
| MOD-004 | Estrutura Escolar | `estrutura-escolar/estrutura-escolar.js` |
| MOD-005 | Histórico | `historico/historico.js` |
| MOD-006 | Arquivo | `arquivo/arquivo.js` |
| MOD-007 | Declarações | `declaracoes/declaracoes.js` |
| MOD-008 | Relatórios | `relatorios/relatorios.js` |
| MOD-009 | Administração | `configuracoes/configuracoes.js` |

Os módulos deverão manter suas funcionalidades isoladas sempre que possível.

Quando uma funcionalidade precisar de informações de outro módulo, deverá utilizar os serviços e endpoints disponibilizados pelo backend, evitando dependências diretas entre arquivos de apresentação.

### 6.1. Organização interna dos módulos

Quando um módulo apresentar maior complexidade, poderá possuir uma estrutura própria:

```text
alunos/
├── alunos.js
├── alunos.service.js
├── alunos.form.js
├── alunos.list.js
└── alunos.details.js
```

A divisão deverá ocorrer conforme a necessidade real, evitando criar arquivos desnecessários em módulos simples.

## 7. Componentes reutilizáveis

O frontend deverá possuir componentes compartilhados para elementos utilizados em diferentes páginas.

Exemplos:

- Cabeçalho.
- Menu lateral.
- Botões.
- Campos de formulário.
- Tabelas.
- Paginação.
- Modais.
- Notificações.
- Indicadores de carregamento.

Os componentes deverão ser implementados com HTML, CSS e JavaScript puro.

A reutilização deverá reduzir duplicação de código e manter uma experiência visual consistente.

### 7.1. Diretrizes para componentes

Cada componente deverá:

- Possuir uma responsabilidade específica.
- Evitar dependências desnecessárias de módulos funcionais.
- Permitir reutilização em diferentes páginas.
- Manter comportamento previsível.
- Considerar acessibilidade e navegação por teclado.
- Evitar manipulações globais desnecessárias do DOM.

## 8. Comunicação com a API REST

Toda comunicação com o backend deverá ser realizada por meio dos serviços JavaScript.

O frontend utilizará a Fetch API para enviar e receber informações.

O endereço-base da API deverá ser centralizado em arquivo de configuração, evitando sua repetição nos módulos.

### 8.1. Serviço de comunicação

O arquivo `api.service.js` deverá centralizar funcionalidades comuns de comunicação, como:

- Envio de requisições HTTP.
- Definição de cabeçalhos.
- Conversão de respostas JSON.
- Tratamento de erros.
- Tratamento de respostas sem conteúdo.
- Encaminhamento de informações de autenticação quando a estratégia estiver definida.

Os módulos não deverão implementar individualmente toda a lógica de comunicação HTTP.

### 8.2. Exemplo de organização

```javascript
// config/api.js

export const API_BASE_URL = "http://localhost:3000/api";
```

```javascript
// services/api.service.js

import { API_BASE_URL } from "../config/api.js";

export async function apiRequest(endpoint, options = {}) {
    const response = await fetch(`${API_BASE_URL}${endpoint}`, {
        ...options,
        headers: {
            "Content-Type": "application/json",
            ...options.headers
        }
    });

    if (!response.ok) {
        throw new Error(`Erro na requisição: ${response.status}`);
    }

    if (response.status === 204) {
        return null;
    }

    return response.json();
}
```

O exemplo demonstra a centralização das requisições. O serviço definitivo deverá evoluir para tratar os diferentes formatos de resposta, erros da API e mecanismos de autenticação.

### 8.3. Serviços específicos

Quando necessário, cada módulo poderá possuir serviços próprios para organizar suas operações.

Exemplo:

```text
modules/
└── alunos/
    ├── alunos.js
    └── alunos.service.js
```

O serviço específico de alunos utilizará o serviço geral de comunicação para consultar, cadastrar e atualizar informações.

Essa separação evita que os componentes de interface precisem conhecer diretamente os detalhes das requisições HTTP.

## 9. Inicialização e navegação

O arquivo `app.js` será responsável pela inicialização dos recursos comuns da aplicação.

Suas responsabilidades incluirão:

- Inicialização dos componentes compartilhados.
- Preparação da navegação.
- Verificação inicial das condições de acesso.
- Carregamento dos recursos necessários à página.
- Inicialização do módulo correspondente.

A navegação será realizada entre páginas HTML independentes.

Não será implementado um roteador SPA nesta etapa.

A identificação da página atual deverá permitir carregar somente os recursos necessários àquela funcionalidade.

## 10. Gerenciamento de estado no frontend

O frontend deverá manter apenas os dados necessários para a apresentação e interação com a interface.

As informações persistentes e oficiais permanecerão no backend e no PostgreSQL.

O gerenciamento de estado poderá utilizar:

- Variáveis e objetos JavaScript.
- Estruturas de dados em memória.
- Dados recebidos da API.
- Estado temporário dos formulários.
- Parâmetros de navegação, quando necessário.

O uso de armazenamento persistente no navegador deverá ser avaliado conforme a finalidade e os requisitos de segurança.

Nenhuma informação armazenada no navegador deverá ser considerada fonte oficial dos dados escolares.

## 11. Autenticação e autorização no frontend

O frontend deverá estar preparado para integrar-se ao mecanismo de autenticação definido no backend.

Entretanto, a escolha da estratégia definitiva de autenticação permanece pendente e será tratada no DOC-007.

Independentemente da estratégia adotada, o frontend deverá:

- Identificar situações em que o acesso não está autorizado.
- Encaminhar o usuário para a interface de autenticação quando necessário.
- Exibir informações compatíveis com as permissões disponíveis.
- Tratar respostas de acesso negado.
- Evitar apresentar funcionalidades indisponíveis ao perfil do usuário.

A ocultação de elementos na interface terá finalidade de apresentação e organização. A autorização efetiva deverá ser obrigatoriamente verificada pelo backend.

## 12. Validação de formulários

Os formulários deverão realizar validações iniciais antes do envio das informações à API.

Exemplos:

- Campos obrigatórios.
- Formatos de datas.
- Formatos de documentos.
- Campos numéricos.
- Seleções obrigatórias.
- Limites de caracteres.
- Consistência básica dos dados informados.

O JavaScript poderá complementar os recursos de validação nativos do HTML5.

Entretanto, todas as validações importantes deverão ser repetidas no backend, que será responsável por aceitar ou rejeitar os dados.

## 13. Tratamento de erros e feedback

O frontend deverá fornecer informações claras sobre o resultado das operações.

As situações deverão ser diferenciadas:

| Situação | Comportamento esperado |
|---|---|
| Operação concluída | Apresentar confirmação |
| Dados inválidos | Identificar os campos que precisam de correção |
| Registro não encontrado | Informar a ausência do resultado |
| Acesso negado | Informar que a operação não está autorizada |
| Falha de conexão | Informar que não foi possível comunicar com o servidor |
| Erro inesperado | Apresentar mensagem genérica e permitir nova tentativa quando apropriado |

Mensagens técnicas internas não deverão ser apresentadas diretamente aos usuários.

## 14. Responsividade

A interface deverá ser desenvolvida considerando diferentes tamanhos de tela.

O sistema deverá priorizar uma experiência adequada em computadores, mas também deverá permitir utilização em tablets e dispositivos móveis.

Diretrizes:

- Utilizar layouts flexíveis.
- Evitar larguras fixas desnecessárias.
- Adaptar tabelas e formulários a telas menores.
- Permitir navegação adequada em dispositivos móveis.
- Manter botões e campos acessíveis.
- Evitar rolagem horizontal desnecessária.
- Garantir legibilidade das informações.

A implementação deverá utilizar recursos nativos do CSS3, como Flexbox, Grid e Media Queries.

## 15. Acessibilidade

O frontend deverá seguir boas práticas de acessibilidade, considerando diferentes necessidades de utilização.

Diretrizes:

- Utilizar elementos HTML semânticos.
- Associar rótulos aos campos dos formulários.
- Garantir navegação por teclado.
- Utilizar contraste adequado entre texto e fundo.
- Identificar visualmente estados de foco.
- Fornecer textos alternativos para imagens relevantes.
- Utilizar mensagens de validação compreensíveis.
- Não depender exclusivamente de cores para comunicar informações.

A acessibilidade deverá ser considerada durante a construção dos componentes e das páginas.

## 16. Segurança no frontend

O frontend deverá adotar medidas para reduzir riscos relacionados à manipulação e apresentação de dados.

Diretrizes:

- Não armazenar senhas ou credenciais em arquivos JavaScript.
- Não disponibilizar chaves privadas ou segredos no código entregue ao navegador.
- Evitar inserir dados recebidos da API utilizando mecanismos inseguros de interpretação de HTML.
- Utilizar HTTPS no ambiente de produção.
- Não confiar em validações realizadas exclusivamente no navegador.
- Evitar exposição desnecessária de informações pessoais.
- Respeitar as respostas de autenticação e autorização do backend.

A proteção contra acessos indevidos e a aplicação das regras de negócio serão responsabilidades do backend.

## 17. Padrões de desenvolvimento

O código frontend deverá seguir padrões que favoreçam legibilidade, consistência e manutenção.

### 17.1. JavaScript

- Utilizar `const` por padrão e `let` quando houver necessidade de reatribuição.
- Evitar o uso desnecessário de variáveis globais.
- Utilizar funções com responsabilidades específicas.
- Adotar nomes descritivos para variáveis e funções.
- Utilizar módulos ES.
- Preferir funções assíncronas com `async/await` para operações assíncronas.
- Tratar erros de operações que envolvam a API.
- Evitar duplicação de código.

### 17.2. CSS

- Centralizar cores, espaçamentos e demais valores compartilhados em variáveis CSS.
- Organizar estilos por responsabilidade.
- Evitar excesso de seletores específicos.
- Evitar estilos inline.
- Reutilizar classes para componentes comuns.
- Manter padrões consistentes de nomenclatura.

### 17.3. HTML

- Utilizar HTML semântico.
- Manter a estrutura organizada e indentada.
- Evitar estilos e scripts inline.
- Associar corretamente os arquivos CSS e JavaScript.
- Garantir identificação adequada dos campos e elementos interativos.

## 18. Testes do frontend

O desenvolvimento deverá prever testes para verificar o comportamento das interfaces e sua integração com o backend.

Os testes deverão contemplar:

- Carregamento das páginas.
- Funcionamento dos componentes.
- Validação dos formulários.
- Navegação entre módulos.
- Comunicação com a API.
- Tratamento de erros.
- Apresentação em diferentes tamanhos de tela.
- Navegação por teclado.
- Controle visual de funcionalidades conforme permissões.

Os testes automatizados poderão ser incorporados gradualmente, conforme a evolução do projeto.

## 19. Decisões arquiteturais consolidadas

| Código | Decisão | Definição |
|---|---|---|
| FRT-001 | Tecnologia estrutural | HTML5 |
| FRT-002 | Tecnologia visual | CSS3 |
| FRT-003 | Linguagem de programação | JavaScript puro |
| FRT-004 | Framework frontend | Não adotado |
| FRT-005 | Organização | Modular |
| FRT-006 | Comunicação | Fetch API |
| FRT-007 | Integração | API REST |
| FRT-008 | Organização das páginas | Páginas HTML independentes |
| FRT-009 | Componentes | JavaScript, HTML e CSS reutilizáveis |
| FRT-010 | Responsividade | CSS Flexbox, Grid e Media Queries |
| FRT-011 | Persistência oficial | Backend e PostgreSQL |
| FRT-012 | Autenticação | A definir no DOC-007 |

## 20. Decisões técnicas pendentes

| Assunto | Situação | Etapa |
|---|---|---|
| Biblioteca de ícones | A definir | Implementação visual |
| Biblioteca de gráficos | A avaliar conforme necessidade | Implementação do dashboard |
| Estratégia definitiva de autenticação | Pendente | DOC-007 |
| Estratégia de armazenamento de informações de autenticação no navegador | Pendente | DOC-007 |
| Padrão definitivo de respostas da API | A detalhar | DOC-007 |
| Ferramentas de testes automatizados | A definir | Implementação |
| Estratégia de carregamento dos componentes compartilhados | A detalhar na implementação | Desenvolvimento frontend |

As decisões pendentes não alteram as tecnologias e os princípios arquiteturais já aprovados.

## 21. Documentos relacionados

| Código | Documento | Relação |
|---|---|---|
| DOC-001 | Modelagem Conceitual | Define os conceitos do domínio |
| DOC-002 | Modelo Entidade-Relacionamento | Define os relacionamentos entre entidades |
| DOC-003 | Diagrama UML | Representa a estrutura do sistema |
| DOC-004 | Dicionário de Dados | Define os atributos e características dos dados |
| DOC-005 | Arquitetura Geral | Estabelece a arquitetura geral da aplicação |
| DOC-007 | Arquitetura Backend | Detalha a camada de aplicação |
| DOC-008 | Arquitetura do Banco de Dados | Detalha a camada de persistência |

---

**Fim do DOC-006 — Arquitetura Frontend**

**Responsável:** [AUT-001](../AUTHORS.md)

**Status:** Aprovado