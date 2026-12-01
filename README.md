# Biblioteca — Sistema de Gerenciamento de Biblioteca

[![Java CI](https://github.com/Lennox-code-cell/biblioteca/actions/workflows/java-ci.yml/badge.svg)](https://github.com/Lennox-code-cell/biblioteca/actions/workflows/java-ci.yml)
![Java 25](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![MySQL](https://img.shields.io/badge/MySQL-8-blue?logo=mysql&logoColor=white)
[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

[English version](README.en.md)

Aplicação desktop em **Java + Swing + MySQL** para controlar o acervo, os leitores e os empréstimos de uma biblioteca: cadastro de livros e exemplares, registro de empréstimos e devoluções, identificação automática de atrasos e relatórios por período.

![Tela de empréstimos](docs/screenshots/emprestimos.png)

## O que este projeto demonstra

- **Arquitetura em camadas** (View → Controller → DAO → banco), inspirada em MVC e no padrão DAO, com responsabilidades bem separadas.
- **JDBC puro** com `PreparedStatement` e **transações** (`commit`/`rollback`) nas operações que alteram mais de uma tabela, como empréstimo e devolução.
- **Modelagem relacional** com chaves estrangeiras, restrições `UNIQUE` e `CHECK` e índices para as consultas de relatório.
- **Interface responsiva**: as consultas ao banco rodam fora da thread de eventos do Swing, então a tela não trava.
- **Validações de domínio**, como CPF e ISBN, cobertas por testes unitários.
- **Testes automatizados** com JUnit 5 e **integração contínua** com GitHub Actions a cada push e pull request.
- **Configuração segura**: as credenciais vêm de variáveis de ambiente e nunca ficam no código.

## Funcionalidades

| Módulo | O que faz |
|---|---|
| Autores e categorias | Cadastro, edição e exclusão |
| Livros | Cadastro com ISBN validado, autor, categoria, editora e ano |
| Exemplares | Controle de cada cópia física e da sua situação (disponível, emprestado) |
| Leitores | Cadastro com CPF validado e situação ativa/inativa |
| Empréstimos | Empréstimo, devolução e destaque visual de atrasos |
| Relatórios | Filtro por período e situação, com total de registros |

Nas telas abaixo, o banco foi preenchido com cerca de mil autores e 10 mil exemplares importados do catálogo aberto [Open Library](https://openlibrary.org), para testar o sistema com volume real de dados.

## Telas

| Relatórios por período | Acervo de livros |
|---|---|
| ![Relatórios](docs/screenshots/relatorios.png) | ![Livros](docs/screenshots/livros.png) |

| Exemplares e situação |
|---|
| ![Exemplares](docs/screenshots/exemplares.png) |

## Tecnologias

| Tecnologia | Uso |
|---|---|
| Java 25 | Linguagem e plataforma |
| Swing + FlatLaf | Interface desktop |
| JDBC | Acesso ao banco |
| MySQL 8.0.16+ | Banco de dados |
| Maven | Dependências e build |
| JUnit 5 | Testes automatizados |
| GitHub Actions | Integração contínua |

## Estrutura do código

```text
src/main/java/br/com/biblioteca/
├── model/        entidades do domínio (Livro, Exemplar, Emprestimo...)
├── view/         telas e componentes Swing
├── controller/   validações e casos de uso
├── dao/          persistência e consultas JDBC
├── connection/   configuração da conexão
└── util/         validações auxiliares (CPF, ISBN)
```

Mais detalhes em [docs/architecture.md](docs/architecture.md) e [docs/database.md](docs/database.md).

## Como executar

**Requisitos:** JDK 25+, Maven 3.9+ e MySQL 8.0.16+.

1. **Clone o projeto**

   ```bash
   git clone https://github.com/Lennox-code-cell/biblioteca.git
   cd biblioteca
   ```

2. **Crie o banco.** O script cria o banco `biblioteca` e suas tabelas (sem dados de exemplo). Se o banco já existir com dados, faça backup antes e veja [docs/database.md](docs/database.md).

   ```bash
   mysql -u SEU_USUARIO -p < sql/biblioteca.sql
   ```

3. **Configure as credenciais** por variáveis de ambiente:

   | Variável | Obrigatória | Descrição |
   |---|:---:|---|
   | `DB_USER` | Sim | Usuário do MySQL |
   | `DB_PASSWORD` | Sim | Senha do usuário |
   | `DB_URL` | Não | Padrão: `jdbc:mysql://127.0.0.1:3306/biblioteca` |

   Exemplo no PowerShell (a senha é pedida sem aparecer no comando):

   ```powershell
   $env:DB_USER = "biblioteca_app"
   $secure = Read-Host "Senha do MySQL" -AsSecureString
   $env:DB_PASSWORD = [System.Net.NetworkCredential]::new("", $secure).Password
   ```

4. **Rode os testes e a aplicação**

   ```bash
   mvn clean test
   mvn exec:java -Dexec.mainClass=br.com.biblioteca.Main
   ```

   No Windows, também é possível usar `build.cmd` e `run.bat`.

## Próximos passos

- Ambiente com Docker Compose (MySQL + dados de demonstração) para rodar com um único comando.
- Mais testes de integração na camada DAO.
- Exportação de relatórios para PDF/CSV.

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
