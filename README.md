# Clínica Pet Vida

Aplicação web em **Java com Spring Boot** para uma clínica veterinária. Ela guarda **tutores** e **animais** em um banco de dados **H2** em memória, acessado com **Spring JDBC (`JdbcTemplate`)**, e mostra as informações em páginas feitas com **Thymeleaf**.

O projeto segue a organização em camadas: **controladores** recebem as requisições, **repositórios** executam o SQL e **templates** mostram o resultado.

**Autora:** Iara Dias
**Curso:** Tecnologia em Sistemas para Internet — IFTM, Campus Uberlândia Centro

> **Dados personalizados:** o projeto usa o número de matrícula **NN = 16**. Por isso as rotas terminam em `_16`, o animal cadastrado tem ID **116** (100 + NN) e se chama `Pet_16`.

---

## Tecnologias

| Item | Uso |
|---|---|
| Java 21 | Linguagem |
| Spring Boot 4.1.1 | Base da aplicação |
| Spring Web MVC | Controladores e rotas |
| Spring JDBC (`JdbcTemplate`) | Acesso ao banco com SQL |
| Thymeleaf | Páginas HTML dinâmicas |
| H2 Database + H2 Console | Banco em memória e tela de consulta |
| Maven (wrapper) | Gerenciamento e execução do projeto |

## Funcionalidades

| Rota | O que mostra |
|---|---|
| `/ficha_16` | Ficha do animal: nome, espécie, idade, nome e telefone do tutor |
| `/tutor_16` | Ficha do tutor: nome, telefone e quantidade de animais |
| `/resumo_16` | Resumo da clínica: total de animais, média de idade, animal mais velho e data e hora |
| `/consulta` | Consulta simples do animal de ID 116 (nome e espécie) |
| `/h2-console` | Console do banco H2 |

Todas as rotas usam **GET**, pois só exibem dados. A aplicação ainda não tem cadastro de novos animais pela web.

## Banco de dados

Criado pelo arquivo `src/main/resources/schema.sql` quando a aplicação inicia:

```sql
CREATE TABLE tutor (
    id_tutor INT PRIMARY KEY,
    nome VARCHAR(45),
    telefone VARCHAR(45)
);

CREATE TABLE animal (
    id_animal INT PRIMARY KEY,
    nome VARCHAR(45),
    especie VARCHAR(45),
    idade INT,
    tutor_id_tutor INT,
    FOREIGN KEY (tutor_id_tutor) REFERENCES tutor(id_tutor)
);
```

Relacionamento: **um tutor pode ter vários animais** (1:N).

### Dados de exemplo

A classe `PetvidaApplication` implementa `CommandLineRunner` e, ao iniciar, insere:

| Tutor | Animais |
|---|---|
| Marina Alves | Rex (cão, 5 anos) e Mimi (gato, 3 anos) |
| Carlos Prado | Thor (cão, 1 ano) e Lila (gato, 11 anos) |
| Iara (ID 116) | Pet_16 (cão, 16 anos, ID 116) |

Com esses dados, o resumo mostra **5 animais**, **média de idade 7,20** e o animal mais velho `Pet_16`.

> O banco é **em memória**: os dados são criados de novo a cada início e somem quando a aplicação é encerrada.

## Como executar

**Pré-requisito:** Java 21 instalado.

```bash
# Linux ou macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

Também é possível abrir a pasta no **IntelliJ**, **VS Code** ou **Eclipse** e executar a classe `PetvidaApplication`.

Depois acesse:
- http://localhost:8080/ficha_16
- http://localhost:8080/tutor_16
- http://localhost:8080/resumo_16
- http://localhost:8080/consulta

### Console do H2

Acesse http://localhost:8080/h2-console e use:
- **JDBC URL:** `jdbc:h2:mem:petvidadb`
- **User Name:** `sa`
- **Password:** deixe em branco

## Estrutura do projeto

```text
ClinicaPetVida/
├── pom.xml
├── mvnw / mvnw.cmd
├── RESPOSTAS.md/RESPOSTAS.MD      # relatório com as respostas da atividade
├── evidencias/                    # capturas de tela
└── src/
    ├── main/
    │   ├── java/br/edu/iftm/petvida/
    │   │   ├── PetvidaApplication.java
    │   │   ├── controller/
    │   │   │   ├── ClinicaController.java
    │   │   │   └── ConsultaController.java
    │   │   ├── model/
    │   │   │   ├── Animal.java
    │   │   │   └── Tutor.java
    │   │   └── repository/
    │   │       ├── AnimalRepository.java
    │   │       └── TutorRepository.java
    │   └── resources/
    │       ├── application.properties
    │       ├── schema.sql
    │       └── templates/
    │           ├── ficha.html
    │           ├── tutor.html
    │           ├── resumo.html
    │           └── consulta.html
    └── test/java/br/edu/iftm/petvida/
        └── PetvidaApplicationTests.java
```

| Camada | Classes | Função |
|---|---|---|
| Modelo | `Animal`, `Tutor` | Representam os dados |
| Repositório | `AnimalRepository`, `TutorRepository` | Executam o SQL com `JdbcTemplate` (inserir, buscar por ID, contar, calcular média e achar o mais velho) |
| Controlador | `ClinicaController`, `ConsultaController` | Recebem as requisições, buscam os dados e escolhem o template |
| Visão | Templates Thymeleaf | Mostram os dados com `th:text` |

## Relatório e evidências

As respostas da atividade estão em [`RESPOSTAS.md/RESPOSTAS.MD`](./RESPOSTAS.md/RESPOSTAS.MD). Ele traz o planejamento da camada de controle (rotas, tipo de requisição e templates), o histórico do Git da etapa de depuração e a análise do método de busca por ID.

As capturas de tela da execução ficam na pasta [`evidencias/`](./evidencias).

### Etapa de depuração

Duas capturas mostram erros que foram encontrados e corrigidos no `ConsultaController` e no template `consulta.html`:

- `defeito_404.png`: página não encontrada, por problema no mapeamento da rota
- `defeito_template.png`: erro no template

As correções foram: anotar a classe com `@Controller`, usar a barra no `@GetMapping("/consulta")`, buscar o ID certo (116), retornar o nome do template sem `.html` e ajustar o `th:text` com a variável `bicho`.

## Conceitos aplicados

- Padrão **MVC** e arquitetura em camadas
- `@Controller`, `@GetMapping`, `@Repository` e injeção de dependência
- **Spring JDBC** com `JdbcTemplate` e `RowMapper` (consultas com `JOIN`, `COUNT`, `AVG` e `ORDER BY ... LIMIT`)
- Chaves primária e estrangeira no `schema.sql`
- Envio de dados do controlador para a página com `Model`
- Thymeleaf com `th:text`
- Depuração de erros de rota e de template
