# DOC-003 — Diagrama UML

**Identificação:** DOC-003  
**Documento:** Diagrama UML  
**Versão:** 1.0  
**Status:** Em elaboração  
**Dependências:** DOC-001 — Modelagem Conceitual; DOC-002 — Modelo Entidade-Relacionamento  
**Local:** `docs/modelagem/diagrama-uml.md`

---

## 1. Objetivo

Este documento apresenta os diagramas UML do Sistema de Gestão Escolar, representando as principais classes do domínio, seus atributos, relacionamentos, multiplicidades e responsabilidades.

A modelagem utiliza como referência os documentos DOC-001 e DOC-002, respeitando as entidades e regras de negócio anteriormente aprovadas.

O objetivo é oferecer uma representação visual da estrutura do sistema que auxilie nas futuras etapas de arquitetura, implementação e manutenção.

## 2. Escopo

Os diagramas contemplam:

- Cadastro de pessoas, alunos, responsáveis e funcionários;
- Estrutura escolar;
- Matrículas e histórico escolar;
- Frequência diária;
- Disciplinas, avaliações e notas;
- Movimentações escolares;
- Arquivo físico e digital;
- Emissão de declarações;
- Usuários, perfis e permissões;
- Auditoria.

## 3. Convenções UML

| Elemento | Significado |
|---|---|
| Classe | Representa uma entidade ou conceito do domínio |
| Atributo | Informação armazenada pela classe |
| Associação | Relacionamento entre classes |
| Generalização | Relação de especialização entre classes |
| 1 | Exatamente um |
| 0..1 | Zero ou um |
| 1..* | Um ou vários |
| 0..* | Zero ou vários |

As classes representam os conceitos do domínio. Sua implementação poderá ser distribuída entre entidades de banco de dados, modelos, serviços e outras estruturas de software.

---

# 4. Diagrama 01 — Cadastro e estrutura escolar

Este diagrama representa os cadastros fundamentais e a organização acadêmica da instituição.

## 4.1. Classes envolvidas

- Pessoa;
- Aluno;
- Responsável;
- Funcionário;
- AlunoResponsavel;
- VinculoFuncional;
- AnoLetivo;
- EtapaEnsino;
- SerieAno;
- Turma.

## 4.2. Diagrama de classes

```mermaid
classDiagram
direction TB

class Pessoa {
  +UUID id_pessoa
  +String nome_completo
  +String nome_pai
  +String nome_mae
  +Date data_nascimento
  +String naturalidade
  +String uf_nascimento
  +String cpf
  +String rg
  +String telefone
  +String email
  +String endereco
  +Boolean ativo
}

class Aluno {
  +UUID id_aluno
  +String matricula
  +Date data_ingresso
  +Date data_desligamento
  +String situacao
}

class Responsavel {
  +UUID id_responsavel
  +String observacao
}

class Funcionario {
  +UUID id_funcionario
  +String matricula_funcional
  +Date data_cadastro
  +String situacao
}

class AlunoResponsavel {
  +UUID id_aluno_responsavel
  +String parentesco
  +Boolean responsavel_principal
  +Boolean autorizado
}

class VinculoFuncional {
  +UUID id_vinculo
  +String cargo
  +String funcao
  +Date data_inicio
  +Date data_fim
  +String tipo_vinculo
  +String situacao
}

class AnoLetivo {
  +UUID id_ano_letivo
  +Integer ano
  +Date data_inicio
  +Date data_fim
  +String situacao
}

class EtapaEnsino {
  +UUID id_etapa
  +String nome
  +String descricao
  +Boolean ativo
}

class SerieAno {
  +UUID id_serie
  +String nome
  +Integer ordem
  +Boolean ativo
}

class Turma {
  +UUID id_turma
  +String nome
  +String turno
  +String modalidade
  +Integer capacidade
  +String situacao
}

Pessoa "1" -- "0..1" Aluno : cadastro
Pessoa "1" -- "0..1" Responsavel : cadastro
Pessoa "1" -- "0..1" Funcionario : cadastro

Aluno "1" -- "0..*" AlunoResponsavel
Responsavel "1" -- "0..*" AlunoResponsavel

Funcionario "1" -- "0..*" VinculoFuncional

EtapaEnsino "1" -- "0..*" SerieAno
SerieAno "1" -- "0..*" Turma
AnoLetivo "1" -- "0..*" Turma
```

## 4.3. Responsabilidades

**Pessoa:** centralizar as informações pessoais.

**Aluno:** representar o vínculo escolar do indivíduo.

**Responsável:** representar a pessoa responsável pelo aluno.

**Funcionário:** representar o vínculo funcional com a instituição.

**AlunoResponsavel:** manter o relacionamento entre alunos e responsáveis.

**VinculoFuncional:** preservar os períodos de atuação dos funcionários.

**AnoLetivo:** controlar os períodos letivos da instituição.

**EtapaEnsino e SerieAno:** organizar as etapas e séries oferecidas.

**Turma:** representar as turmas criadas em cada ano letivo.

---

# 5. Diagrama 02 — Vida acadêmica

Este diagrama representa a trajetória escolar dos alunos, incluindo matrículas, frequência, avaliações, notas e movimentações.

## 5.1. Classes envolvidas

- MatriculaEscolar;
- HistoricoEscolar;
- RegistroFrequencia;
- Disciplina;
- TurmaDisciplina;
- PeriodoLetivo;
- Avaliacao;
- Nota;
- MovimentacaoEscolar.

## 5.2. Diagrama de classes

```mermaid
classDiagram
direction TB

class Aluno {
  +UUID id_aluno
  +String matricula
  +String situacao
}

class MatriculaEscolar {
  +UUID id_matricula
  +Date data_matricula
  +String numero_matricula_ano
  +String situacao
}

class HistoricoEscolar {
  +UUID id_historico
  +String resultado_final
  +Date data_encerramento
  +String observacao
}

class RegistroFrequencia {
  +UUID id_frequencia
  +Date data_referencia
  +Integer quantidade_aulas
  +Integer presencas
  +Integer faltas
  +Integer faltas_justificadas
  +String observacao
}

class Disciplina {
  +UUID id_disciplina
  +String nome
  +String descricao
  +Decimal carga_horaria
  +Boolean ativo
}

class TurmaDisciplina {
  +UUID id_turma_disciplina
  +Decimal carga_horaria
  +Boolean ativo
}

class PeriodoLetivo {
  +UUID id_periodo
  +Integer numero_bimestre
  +Date data_inicio
  +Date data_fim
  +String situacao
}

class Avaliacao {
  +UUID id_avaliacao
  +String descricao
  +String tipo
  +Date data_avaliacao
  +Decimal valor_maximo
  +Decimal peso
}

class Nota {
  +UUID id_nota
  +Decimal valor
  +String observacao
}

class MovimentacaoEscolar {
  +UUID id_movimentacao
  +String tipo_movimentacao
  +Date data_movimentacao
  +String descricao
  +String observacao
}

class Turma {
  +UUID id_turma
  +String nome
  +String turno
  +String modalidade
}

class AnoLetivo {
  +UUID id_ano_letivo
  +Integer ano
}

Aluno "1" -- "0..*" MatriculaEscolar
Turma "1" -- "0..*" MatriculaEscolar

MatriculaEscolar "1" -- "0..1" HistoricoEscolar
MatriculaEscolar "1" -- "0..*" RegistroFrequencia
MatriculaEscolar "1" -- "0..*" Nota
MatriculaEscolar "1" -- "0..*" MovimentacaoEscolar

Turma "1" -- "0..*" TurmaDisciplina
Disciplina "1" -- "0..*" TurmaDisciplina

AnoLetivo "1" -- "4" PeriodoLetivo

TurmaDisciplina "1" -- "0..*" Avaliacao
PeriodoLetivo "1" -- "0..*" Avaliacao

Avaliacao "1" -- "0..*" Nota
```

## 5.3. Responsabilidades

**MatriculaEscolar:** registrar a participação do aluno em determinada turma e ano letivo.

**HistoricoEscolar:** preservar o resultado consolidado da matrícula.

**RegistroFrequencia:** armazenar os lançamentos diários de frequência.

**Disciplina:** representar os componentes curriculares.

**TurmaDisciplina:** associar disciplinas às turmas.

**PeriodoLetivo:** representar os quatro bimestres do ano letivo.

**Avaliacao:** identificar as avaliações realizadas em cada disciplina e bimestre.

**Nota:** armazenar o resultado individual do aluno em cada avaliação.

**MovimentacaoEscolar:** registrar acontecimentos relacionados à matrícula.

## 5.4. Regras específicas

1. A frequência será registrada diariamente.
2. O sistema deverá consolidar os dados de frequência mensalmente.
3. A consolidação não substituirá os lançamentos diários.
4. As avaliações poderão ser regulares, de intensificação ou de recuperação paralela.
5. Cada avaliação deverá estar associada a uma disciplina, turma e bimestre.
6. As notas deverão pertencer a alunos matriculados na turma correspondente à avaliação.
7. As regras de cálculo das médias e resultados serão definidas posteriormente, conforme a rotina da instituição.

---

# 6. Diagrama 03 — Arquivo físico, digital e declarações

Este diagrama representa o controle dos arquivos, caixas, pastas, documentos e declarações emitidas.

## 6.1. Classes envolvidas

- ArquivoFisico;
- CategoriaCaixa;
- CaixaArquivo;
- PastaArquivo;
- Documento;
- ModeloDeclaracao;
- DeclaracaoEmitida.

## 6.2. Diagrama de classes

```mermaid
classDiagram
direction TB

class ArquivoFisico {
  +UUID id_arquivo
  +String identificacao
  +String descricao
  +String localizacao
  +String situacao
}

class CategoriaCaixa {
  +UUID id_categoria_caixa
  +String nome
  +String descricao
  +Boolean ativo
}

class CaixaArquivo {
  +UUID id_caixa
  +String numero_caixa
  +String etiqueta
  +String letra_inicial
  +String sexo
  +Date data_abertura
  +String situacao
  +String observacao
}

class PastaArquivo {
  +UUID id_pasta
  +String tipo_pasta
  +String identificacao_pasta
  +Date data_arquivamento
  +String observacao
}

class Documento {
  +UUID id_documento
  +String nome_arquivo
  +String tipo_documento
  +String caminho_armazenamento
  +Date data_documento
  +DateTime data_upload
  +String observacao
}

class ModeloDeclaracao {
  +UUID id_modelo
  +String nome
  +String finalidade
  +String tipo_destinatario
  +String conteudo_modelo
  +String versao
  +Boolean ativo
}

class DeclaracaoEmitida {
  +UUID id_declaracao
  +String numero_documento
  +DateTime data_emissao
  +String conteudo_snapshot
  +String caminho_arquivo
}

class Aluno {
  +UUID id_aluno
  +String matricula
}

class Funcionario {
  +UUID id_funcionario
  +String matricula_funcional
}

class Usuario {
  +UUID id_usuario
  +String nome
  +String email
}

ArquivoFisico "1" -- "0..*" CaixaArquivo
CategoriaCaixa "1" -- "0..*" CaixaArquivo

CaixaArquivo "1" -- "0..*" PastaArquivo
Aluno "1" -- "0..*" PastaArquivo
Funcionario "1" -- "0..*" PastaArquivo

CaixaArquivo "1" -- "0..*" Documento
PastaArquivo "0..1" -- "0..*" Documento
Aluno "0..1" -- "0..*" Documento
Funcionario "0..1" -- "0..*" Documento

ModeloDeclaracao "1" -- "0..*" DeclaracaoEmitida
Aluno "0..1" -- "0..*" DeclaracaoEmitida
Funcionario "0..1" -- "0..*" DeclaracaoEmitida
Usuario "1" -- "0..*" DeclaracaoEmitida
```

## 6.3. Responsabilidades

**ArquivoFisico:** representar o conjunto ou setor de armazenamento físico.

**CategoriaCaixa:** classificar as caixas de acordo com sua finalidade.

**CaixaArquivo:** identificar e controlar as caixas físicas.

**PastaArquivo:** representar as pastas individuais de alunos ou funcionários.

**Documento:** armazenar os dados de identificação e localização dos documentos digitais.

**ModeloDeclaracao:** manter os modelos disponíveis para emissão.

**DeclaracaoEmitida:** preservar o registro e o conteúdo da declaração emitida.

## 6.4. Regras de organização do arquivo

O arquivo morto deverá manter a organização física definida para alunos e funcionários.

Exemplo:

```text
ARQUIVO MORTO
│
├── ALUNOS
│   ├── A - MASCULINO
│   │   ├── CAIXA 01
│   │   └── CAIXA 02
│   │
│   └── A - FEMININO
│       ├── CAIXA 01
│       └── CAIXA 02
│
└── FUNCIONÁRIOS
    ├── A - MASCULINO
    │   ├── CAIXA 01
    │   └── CAIXA 02
    │
    └── A - FEMININO
        ├── CAIXA 01
        └── CAIXA 02
```

O arquivo de alunos ativos deverá permitir a organização por turma. Os detalhes dessa classificação serão definidos posteriormente, após a realização das matrículas.

As caixas de documentos administrativos e diários de classe poderão possuir categorias próprias.

## 6.5. Regras específicas das declarações

1. Cada declaração deverá utilizar um modelo cadastrado.
2. O destinatário deverá ser um aluno ou funcionário.
3. A pessoa deverá estar cadastrada antes da emissão.
4. O conteúdo emitido deverá ser preservado.
5. O sistema deverá identificar o usuário responsável pela emissão.
6. O modelo deverá ser compatível com o tipo de destinatário.

---

# 7. Diagrama 04 — Administração e segurança

Este diagrama representa os usuários, perfis, permissões e registros de auditoria.

## 7.1. Classes envolvidas

- Usuario;
- Perfil;
- Permissao;
- PerfilPermissao;
- RegistroAuditoria.

## 7.2. Diagrama de classes

```mermaid
classDiagram
direction TB

class Usuario {
  +UUID id_usuario
  +String nome
  +String email
  +String senha_hash
  +Boolean ativo
  +DateTime data_criacao
}

class Perfil {
  +UUID id_perfil
  +String nome
  +String descricao
  +Boolean ativo
}

class Permissao {
  +UUID id_permissao
  +String nome
  +String descricao
  +String modulo
}

class PerfilPermissao {
  +UUID id_perfil_permissao
}

class RegistroAuditoria {
  +UUID id_auditoria
  +String acao
  +String modulo
  +String entidade
  +String id_registro_afetado
  +DateTime data_hora
  +String detalhes
}

Perfil "1" -- "0..*" Usuario
Perfil "1" -- "0..*" PerfilPermissao
Permissao "1" -- "0..*" PerfilPermissao
Usuario "1" -- "0..*" RegistroAuditoria
```

## 7.3. Responsabilidades

**Usuario:** controlar a identificação e o acesso dos usuários ao sistema.

**Perfil:** agrupar permissões e definir o nível de acesso.

**Permissao:** representar as funcionalidades autorizadas.

**PerfilPermissao:** relacionar perfis e permissões.

**RegistroAuditoria:** preservar informações sobre operações relevantes.

## 7.4. Regras específicas

- Cada usuário deverá possuir exatamente um perfil.
- Um perfil poderá estar associado a vários usuários.
- Um perfil poderá possuir várias permissões.
- Uma permissão poderá estar associada a vários perfis.
- Usuários inativos não poderão acessar o sistema.
- Operações relevantes deverão ser registradas para auditoria.

---

# 8. Regras gerais de relacionamento

Os diagramas deverão respeitar as seguintes regras:

1. Uma pessoa poderá estar cadastrada como aluno, responsável ou funcionário.
2. Uma pessoa não deverá possuir dois cadastros do mesmo papel.
3. Os dados pessoais deverão ser centralizados na classe Pessoa.
4. O histórico escolar deverá preservar os registros de cada matrícula.
5. A frequência deverá ser registrada diariamente.
6. As avaliações deverão estar relacionadas às disciplinas e aos bimestres.
7. A organização do arquivo deverá respeitar as categorias estabelecidas.
8. Uma pasta física deverá pertencer a um aluno ou funcionário.
9. Uma declaração emitida deverá possuir somente um destinatário.
10. O usuário deverá possuir exatamente um perfil.

As restrições que dependem de mais de uma associação deverão ser verificadas também na implementação da aplicação e do banco de dados.

---

# 9. Observações sobre a implementação

Os diagramas apresentados representam o domínio do sistema e não determinam obrigatoriamente a organização dos arquivos de código.

Durante a implementação:

- As classes poderão ser representadas por modelos ou estruturas equivalentes.
- As regras de negócio deverão ser concentradas nos serviços responsáveis.
- Os relacionamentos deverão respeitar as chaves estrangeiras definidas no DOC-002.
- As validações deverão ocorrer na aplicação e, quando apropriado, no banco de dados.
- A separação em módulos deverá respeitar a arquitetura que será detalhada nos documentos posteriores.

---

# 10. Considerações finais

O DOC-003 apresenta a estrutura UML do Sistema de Gestão Escolar, organizando visualmente as classes e seus relacionamentos em quatro áreas principais.

Os diagramas deverão servir como referência para as próximas etapas de documentação e implementação.

**Responsável:** AUT-001

**Status:** Aprovado.