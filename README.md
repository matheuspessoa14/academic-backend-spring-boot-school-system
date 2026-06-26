# Sistema Escolar — Correção de Erros em Spring Boot

Projeto desenvolvido para a atividade avaliativa da disciplina de **Programação Web I**.

O objetivo da atividade foi identificar e corrigir erros intencionais presentes em uma API REST de sistema escolar, responsável pelo gerenciamento de alunos, professores e matrículas.

## Autor

**Matheus Pessoa Telles de Oliveira - 4 Período**

## Tecnologias utilizadas

* Java 17
* Spring Boot 4
* Spring Web MVC
* Spring Data JPA
* Hibernate
* Banco de dados H2
* Maven
* Lombok
* Postman

## Funcionalidades

A aplicação permite:

* cadastrar alunos;
* listar alunos;
* atualizar alunos;
* excluir alunos;
* cadastrar professores;
* listar professores;
* atualizar professores;
* excluir professores;
* cadastrar matrículas;
* listar matrículas;
* excluir matrículas;
* relacionar alunos e professores por meio de matrículas.

---

# Erros identificados e corrigidos

## Erro 1 — Falta de transação no cadastro de professor

**Arquivo:**

```text
src/main/java/com/github/app/controller/ProfessorController.java
```

**Problema:**

O método de cadastro de professor não possuía a anotação `@Transactional`.

**Código incorreto:**

```java
@PostMapping
public void cadastrar(@RequestBody DadosCadastroProfessor dados) {
    repository.save(new Professor(dados));
}
```

**Correção:**

```java
@PostMapping
@Transactional
public void cadastrar(@RequestBody DadosCadastroProfessor dados) {
    repository.save(new Professor(dados));
}
```

**Motivo:**

A anotação `@Transactional` garante que a operação de persistência seja executada dentro de uma transação.

---

## Erro 2 — Tabela incorreta na entidade Aluno

**Arquivo:**

```text
src/main/java/com/github/app/model/aluno/Aluno.java
```

**Problema:**

A entidade `Aluno` estava associada à tabela de professores.

**Código incorreto:**

```java
@Table(name = "professores")
```

**Correção:**

```java
@Table(name = "alunos")
```

**Motivo:**

Alunos e professores devem ser armazenados em tabelas diferentes. O erro poderia causar conflitos entre as duas entidades.

---

## Erro 3 — Tipo incorreto no AlunoRepository

**Arquivo:**

```text
src/main/java/com/github/app/model/aluno/AlunoRepository.java
```

**Problema:**

O repositório de alunos estava configurado para trabalhar com identificadores do tipo `String`.

**Código incorreto:**

```java
public interface AlunoRepository extends JpaRepository<Aluno, String> {
}
```

**Correção:**

```java
public interface AlunoRepository extends JpaRepository<Aluno, Integer> {
}
```

**Motivo:**

O atributo `id` da entidade `Aluno` é do tipo `Integer`. O tipo do identificador no repositório deve ser igual ao tipo definido na entidade.

---

## Erro 4 — Nome e e-mail invertidos na listagem de alunos

**Arquivo:**

```text
src/main/java/com/github/app/model/aluno/DadosListagemAluno.java
```

**Problema:**

Os valores de nome e e-mail estavam sendo enviados na ordem incorreta para o DTO.

**Código incorreto:**

```java
this(
    aluno.getId(),
    aluno.getEmail(),
    aluno.getNome(),
    aluno.getRa(),
    aluno.getCurso()
);
```

**Correção:**

```java
this(
    aluno.getId(),
    aluno.getNome(),
    aluno.getEmail(),
    aluno.getRa(),
    aluno.getCurso()
);
```

**Motivo:**

O endpoint retornava o e-mail no campo `nome` e o nome no campo `email`.

---

## Erro 5 — Método HTTP incorreto na atualização de aluno

**Arquivo:**

```text
src/main/java/com/github/app/controller/AlunoController.java
```

**Problema:**

O método de atualização utilizava `@PostMapping`, causando conflito com o método de cadastro.

**Código incorreto:**

```java
@PostMapping
@Transactional
public void atualizar(@RequestBody DadosAtualizacaoAluno dados) {
    var aluno = repository.getReferenceById(dados.id());
    aluno.atualizarInformacoes(dados);
}
```

**Correção:**

```java
@PutMapping
@Transactional
public void atualizar(@RequestBody DadosAtualizacaoAluno dados) {
    var aluno = repository.getReferenceById(dados.id());
    aluno.atualizarInformacoes(dados);
}
```

**Motivo:**

O cadastro utiliza `POST`, enquanto a atualização deve utilizar `PUT`.

---

## Erro 6 — Tipo incorreto no ID de exclusão de aluno

**Arquivo:**

```text
src/main/java/com/github/app/controller/AlunoController.java
```

**Problema:**

O parâmetro do método de exclusão estava definido como `String`.

**Código incorreto:**

```java
@DeleteMapping("/{id}")
@Transactional
public void excluir(@PathVariable String id) {
    repository.deleteById(id);
}
```

**Correção:**

```java
@DeleteMapping("/{id}")
@Transactional
public void excluir(@PathVariable Integer id) {
    repository.deleteById(id);
}
```

**Motivo:**

O repositório de alunos utiliza identificadores do tipo `Integer`.

---

## Erro 7 — Campo incorreto na atualização do professor

**Arquivo:**

```text
src/main/java/com/github/app/model/professor/Professor.java
```

**Problema:**

Ao atualizar o e-mail do professor, o valor era atribuído ao campo `nome`.

**Código incorreto:**

```java
if (dados.email() != null) {
    this.nome = dados.email();
}
```

**Correção:**

```java
if (dados.email() != null) {
    this.email = dados.email();
}
```

**Motivo:**

O erro alterava o nome do professor e mantinha o e-mail antigo.

---

## Erro 8 — Problemas no controller de matrículas

**Arquivo:**

```text
src/main/java/com/github/app/controller/MatriculaController.java
```

### Conversão incorreta do ID do aluno

**Código incorreto:**

```java
Aluno aluno = alunoRepository.getReferenceById(
    dados.alunoId().toString()
);
```

**Correção:**

```java
Aluno aluno = alunoRepository.getReferenceById(
    dados.alunoId()
);
```

**Motivo:**

O `AlunoRepository` utiliza identificadores do tipo `Integer`, portanto o ID não deve ser convertido para `String`.

### Nome incorreto no PathVariable

**Código incorreto:**

```java
@DeleteMapping("/{id}")
@Transactional
public void excluir(@PathVariable Integer ids) {
    repository.deleteById(ids);
}
```

**Correção:**

```java
@DeleteMapping("/{id}")
@Transactional
public void excluir(@PathVariable Integer id) {
    repository.deleteById(id);
}
```

**Motivo:**

O nome do parâmetro deve corresponder ao valor informado na rota `{id}`.

---

# Como executar o projeto

## Pré-requisitos

É necessário ter instalado:

* Java 17 ou superior;
* Maven;
* Git.

Para verificar as versões:

```bash
java --version
```

```bash
mvn -version
```

## Clonar o projeto

```bash
git clone URL_DO_REPOSITORIO
```

Entre na pasta:

```bash
cd sistema_escolar_java
```

## Compilar e executar os testes

```bash
mvn clean test
```

O resultado esperado é:

```text
BUILD SUCCESS
```

## Executar a aplicação

```bash
mvn spring-boot:run
```

A aplicação ficará disponível em:

```text
http://localhost:8080
```

---

# Endpoints da API

## Alunos

### Cadastrar aluno

```http
POST /alunos
```

Exemplo:

```json
{
  "nome": "Matheus Pessoa",
  "email": "matheus@email.com",
  "telefone": "21999999999",
  "ra": "2026001",
  "curso": "ADS",
  "endereco": {
    "logradouro": "Rua das Flores",
    "numero": "100",
    "complemento": "Apto 201",
    "bairro": "Centro",
    "cidade": "Rio de Janeiro",
    "uf": "RJ",
    "cep": "20000-000"
  }
}
```

### Listar todos os alunos

```http
GET /alunos/todos
```

### Listar alunos usando DTO

```http
GET /alunos/listar
```

### Listar alunos com paginação

```http
GET /alunos?page=0&size=10
```

### Atualizar aluno

```http
PUT /alunos
```

Exemplo:

```json
{
  "id": 1,
  "nome": "Matheus Pessoa Telles",
  "telefone": "21888888888",
  "curso": "Análise e Desenvolvimento de Sistemas"
}
```

### Excluir aluno

```http
DELETE /alunos/1
```

---

## Professores

### Cadastrar professor

```http
POST /professores
```

Exemplo:

```json
{
  "nome": "William Firmino",
  "email": "william@email.com",
  "telefone": "21977777777",
  "registro": "PROF001",
  "disciplina": "MATEMATICA",
  "endereco": {
    "logradouro": "Rua Central",
    "numero": "200",
    "complemento": "Sala 10",
    "bairro": "Centro",
    "cidade": "Rio de Janeiro",
    "uf": "RJ",
    "cep": "20000-001"
  }
}
```

### Listar todos os professores

```http
GET /professores/todos
```

### Listar professores usando DTO

```http
GET /professores/listar
```

### Listar professores com paginação

```http
GET /professores?page=0&size=10
```

### Atualizar professor

```http
PUT /professores
```

Exemplo:

```json
{
  "id": 1,
  "email": "william.novo@email.com"
}
```

### Excluir professor

```http
DELETE /professores/1
```

---

## Matrículas

### Cadastrar matrícula

```http
POST /matriculas
```

Exemplo:

```json
{
  "alunoId": 1,
  "professorId": 1,
  "turno": "NOITE",
  "semestre": "2026.1",
  "observacao": "Matrícula de teste",
  "dataMatricula": "2026-06-26T13:30:00"
}
```

### Listar matrículas

```http
GET /matriculas
```

### Excluir matrícula

```http
DELETE /matriculas/1
```

---

# Valores aceitos

## Disciplinas

```text
MATEMATICA
PORTUGUES
HISTORIA
GEOGRAFIA
CIENCIAS
FISICA
QUIMICA
BIOLOGIA
EDUCACAO_FISICA
ARTES
INGLES
FILOSOFIA
SOCIOLOGIA
```

## Turnos

```text
MANHA
TARDE
NOITE
```

---

# Testes realizados

Os endpoints foram testados manualmente utilizando o Postman.

Foram validados:

* cadastro de aluno;
* listagem de aluno;
* atualização de aluno;
* exclusão de aluno;
* cadastro de professor;
* listagem de professor;
* atualização de professor;
* exclusão de professor;
* cadastro de matrícula;
* listagem de matrícula;
* exclusão de matrícula;
* relacionamento entre aluno e professor;
* atualização correta do e-mail do professor;
* retorno correto de nome e e-mail do aluno;
* funcionamento dos identificadores do tipo `Integer`.

O projeto também foi validado com:

```bash
mvn clean test
```

Resultado:

```text
BUILD SUCCESS
```

## Observação

O banco de dados utilizado é o H2 em memória. Portanto, os dados são apagados quando a aplicação é encerrada ou reiniciada.
