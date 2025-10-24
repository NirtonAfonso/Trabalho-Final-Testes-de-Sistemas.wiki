# 📚 BiblioTech - Documentação de Modelagem do Sistema

## Sistema de Gerenciamento de Biblioteca

**Versão:** 1.0.0  
**Data:** Outubro 2025  
**Desenvolvido por:** BiblioTech Team  
**Propósito:** Trabalho Final - Testes de Sistemas

---

## 📋 Sumário

1. [Descrição do Projeto](#1-descrição-do-projeto)
2. [Objetivos](#2-objetivos)
3. [Escopo](#3-escopo)
4. [Tecnologias Utilizadas](#4-tecnologias-utilizadas)
5. [Arquitetura do Sistema](#5-arquitetura-do-sistema)
6. [Modelo de Dados](#6-modelo-de-dados)
7. [Regras de Negócio](#7-regras-de-negócio)
8. [Requisitos Funcionais](#8-requisitos-funcionais)
9. [Requisitos Não-Funcionais](#9-requisitos-não-funcionais)
10. [Casos de Uso](#10-casos-de-uso)
11. [Fluxos do Sistema](#11-fluxos-do-sistema)
12. [Matriz de Rastreabilidade](#12-matriz-de-rastreabilidade)
13. [Configuração e Execução](#13-configuração-e-execução)
14. [Glossário](#14-glossário)
15. [Referências](#15-referências)

---

## 1. Descrição do Projeto

### 1.1 Visão Geral

O **BiblioTech** é um sistema web de gerenciamento de bibliotecas desenvolvido para facilitar o controle de acervo, cadastro de usuários e gestão de empréstimos de livros. O sistema foi projetado para ser simples, intuitivo e eficiente, atendendo às necessidades de bibliotecas de pequeno e médio porte em instituições de ensino.

### 1.2 Contexto

O sistema foi desenvolvido como base para trabalho acadêmico na disciplina de Testes de Sistemas, com o objetivo de proporcionar uma aplicação real onde os alunos possam aplicar técnicas de teste de software, incluindo testes unitários com JUnit 5 e testes de interface com Selenium.

### 1.3 Público-Alvo

- **Bibliotecários/Funcionários:** Gerenciam o sistema, cadastram livros, usuários e controlam empréstimos
- **Alunos:** Podem ter livros emprestados
- **Professores:** Podem ter livros emprestados com prazos diferenciados
- **Administradores:** Têm acesso total ao sistema

### 1.4 Problema que Resolve

- Automatização do controle de empréstimos
- Rastreamento de disponibilidade de livros em tempo real
- Cálculo automático de multas por atraso
- Histórico completo de empréstimos por usuário
- Validação de regras de negócio (prazos, disponibilidade, etc.)

---

## 2. Objetivos

### 2.1 Objetivo Geral

Desenvolver um sistema web completo e funcional para gerenciamento de bibliotecas que sirva como base para práticas de teste de software.

### 2.2 Objetivos Específicos

1. Implementar CRUD completo para livros, usuários e empréstimos
2. Automatizar o cálculo de prazos e multas
3. Fornecer dashboard com estatísticas gerais
4. Garantir validação de dados e regras de negócio
5. Disponibilizar interface web responsiva e intuitiva
6. Servir como plataforma de aprendizado para testes automatizados

---

## 3. Escopo

### 3.1 Dentro do Escopo

- ✅ Cadastro, edição e exclusão de livros
- ✅ Cadastro, edição e exclusão de usuários
- ✅ Realização e controle de empréstimos
- ✅ Registro de devoluções
- ✅ Cálculo automático de multas por atraso
- ✅ Busca de livros por título, autor ou ISBN
- ✅ Dashboard com estatísticas
- ✅ Autenticação de usuários
- ✅ Validação de CPF e ISBN
- ✅ Controle de disponibilidade de exemplares

### 3.2 Fora do Escopo

- ❌ Integração com sistemas externos
- ❌ Pagamento online de multas
- ❌ Notificações por email ou SMS
- ❌ Reserva de livros
- ❌ Renovação de empréstimos
- ❌ Relatórios em PDF
- ❌ Sistema de recomendação de livros
- ❌ Controle de acesso baseado em roles (RBAC)

---

## 4. Tecnologias Utilizadas

### 4.1 Backend

| Tecnologia | Versão | Descrição |
|------------|--------|-----------|
| Java | 17+ | Linguagem de programação principal |
| Spring Boot | 3.2.0 | Framework para desenvolvimento web |
| Spring Data JPA | 3.2.0 | Abstração para acesso a dados |
| Spring MVC | 3.2.0 | Framework MVC para web |
| Maven | 3.6+ | Gerenciador de dependências |

### 4.2 Frontend

| Tecnologia | Versão | Descrição |
|------------|--------|-----------|
| Thymeleaf | 3.1.2 | Template engine para Java |
| Bootstrap | 5.3.0 | Framework CSS para interface responsiva |
| Bootstrap Icons | 1.11.0 | Biblioteca de ícones |
| HTML5 | - | Marcação de páginas |
| CSS3 | - | Estilização |
| JavaScript | ES6+ | Interatividade do lado do cliente |

### 4.3 Banco de Dados

| Tecnologia | Versão | Descrição |
|------------|--------|-----------|
| H2 Database | 2.2.224 | Banco de dados em memória |
| Hibernate | 6.3.1 | ORM (Object-Relational Mapping) |

### 4.4 Testes

| Tecnologia | Versão | Descrição |
|------------|--------|-----------|
| JUnit 5 | 5.10.0 | Framework para testes unitários |
| Selenium | 4.15.0 | Framework para testes de interface |
| WebDriverManager | 5.6.2 | Gerenciador de drivers do Selenium |

### 4.5 Ferramentas de Desenvolvimento

- **Eclipse IDE:** Ambiente de desenvolvimento
- **Git:** Controle de versão
- **Maven:** Build e gerenciamento de dependências

---

## 5. Arquitetura do Sistema

### 5.1 Padrão Arquitetural

O sistema utiliza a arquitetura **MVC (Model-View-Controller)** combinada com **camadas** (Layered Architecture):

```mermaid
graph TB
    subgraph "APRESENTAÇÃO"
        V1[Templates Thymeleaf]
        V2[HTML/CSS/JavaScript]
    end
    
    subgraph "CONTROLE"
        C1[HomeController]
        C2[DashboardController]
        C3[LivroController]
        C4[UsuarioController]
        C5[EmprestimoController]
    end
    
    subgraph "LÓGICA DE NEGÓCIO"
        S1[LivroService]
        S2[UsuarioService]
        S3[EmprestimoService]
        S4[DashboardService]
    end
    
    subgraph "ACESSO A DADOS"
        R1[LivroRepository]
        R2[UsuarioRepository]
        R3[EmprestimoRepository]
    end
    
    subgraph "PERSISTÊNCIA"
        DB[(H2 Database)]
        M1[Livro]
        M2[Usuario]
        M3[Emprestimo]
    end
    
    V1 --> C1
    V1 --> C2
    V1 --> C3
    V1 --> C4
    V1 --> C5
    
    C1 --> S2
    C2 --> S4
    C3 --> S1
    C4 --> S2
    C5 --> S3
    
    S1 --> R1
    S2 --> R2
    S3 --> R3
    S3 --> S1
    
    R1 --> M1
    R2 --> M2
    R3 --> M3
    
    M1 --> DB
    M2 --> DB
    M3 --> DB
    
    style V1 fill:#E8F4F8
    style C1 fill:#FFF4E8
    style S1 fill:#FFE8E8
    style R1 fill:#E8E8FF
    style DB fill:#E8FFE8

```

### 5.2 Estrutura de Pacotes

```mermaid
graph TB
    subgraph "com.bibliotech"
        MAIN[BiblioTechApplication.java]
        
        subgraph "controller"
            C1[HomeController]
            C2[DashboardController]
            C3[LivroController]
            C4[UsuarioController]
            C5[EmprestimoController]
        end
        
        subgraph "service"
            S1[LivroService]
            S2[UsuarioService]
            S3[EmprestimoService]
            S4[DashboardService]
        end
        
        subgraph "repository"
            R1[LivroRepository]
            R2[UsuarioRepository]
            R3[EmprestimoRepository]
        end
        
        subgraph "model"
            M1[Livro]
            M2[Usuario]
            M3[Emprestimo]
            M4[TipoUsuario enum]
        end
        
        subgraph "config"
            CF1[DataInitializer]
        end
    end
    
    C1 --> S2
    C2 --> S4
    C3 --> S1
    C4 --> S2
    C5 --> S3
    
    S1 --> R1
    S2 --> R2
    S3 --> R3
    S4 --> R1
    S4 --> R2
    S4 --> R3
    
    R1 --> M1
    R2 --> M2
    R3 --> M3
    R3 --> M1
    R3 --> M2
    
    CF1 --> R1
    CF1 --> R2
    CF1 --> R3
    
    style C1 fill:#FFF4E8
    style S1 fill:#FFE8E8
    style R1 fill:#E8E8FF
    style M1 fill:#E8FFE8
    style CF1 fill:#FFE4E1

```

### 5.3 Fluxo de Dados

1. **Usuário** interage com a **View** (página HTML)
2. **View** envia requisição HTTP para o **Controller**
3. **Controller** chama o **Service** apropriado
4. **Service** aplica regras de negócio e chama o **Repository**
5. **Repository** acessa o banco de dados através do **Model**
6. Resposta retorna pelo caminho inverso até a **View**

---

## 6. Modelo de Dados

### 6.1 Diagrama Entidade-Relacionamento (DER)

```mermaid
erDiagram
    USUARIO ||--o{ EMPRESTIMO : possui
    LIVRO ||--o{ EMPRESTIMO : "refere-se a"
    
    USUARIO {
        bigint id PK
        varchar nome "NOT NULL"
        varchar email "UNIQUE NOT NULL"
        varchar cpf "UNIQUE NOT NULL"
        varchar senha "NOT NULL"
        enum tipo "NOT NULL"
        boolean ativo "NOT NULL DEFAULT true"
    }
    
    LIVRO {
        bigint id PK
        varchar titulo "NOT NULL"
        varchar autor "NOT NULL"
        varchar isbn "UNIQUE NOT NULL"
        varchar editora
        integer ano "NOT NULL"
        integer quantidadeExemplares "NOT NULL"
        integer quantidadeDisponivel "NOT NULL"
    }
    
    EMPRESTIMO {
        bigint id PK
        bigint usuario_id FK "NOT NULL"
        bigint livro_id FK "NOT NULL"
        date dataEmprestimo "NOT NULL"
        date dataDevolucaoPrevista "NOT NULL"
        date dataDevolucaoReal
        decimal multa "DEFAULT 0.0"
        boolean ativo "NOT NULL DEFAULT true"
    }

```

### 6.2 Descrição das Entidades

#### 6.2.1 Livro

Representa os livros disponíveis no acervo da biblioteca.

| Campo | Tipo | Restrições | Descrição |
|-------|------|------------|-----------|
| id | Long | PK, Auto-increment | Identificador único |
| titulo | String | NOT NULL | Título do livro |
| autor | String | NOT NULL | Nome do autor |
| isbn | String | NOT NULL, UNIQUE | Código ISBN único |
| editora | String | NULLABLE | Nome da editora |
| ano | Integer | NOT NULL, 1000-2100 | Ano de publicação |
| quantidadeExemplares | Integer | NOT NULL, MIN 1 | Total de exemplares |
| quantidadeDisponivel | Integer | NOT NULL | Exemplares disponíveis |

**Relacionamentos:**
- Um livro pode ter vários empréstimos (1:N)

#### 6.2.2 Usuario

Representa os usuários que podem fazer empréstimos.

| Campo | Tipo | Restrições | Descrição |
|-------|------|------------|-----------|
| id | Long | PK, Auto-increment | Identificador único |
| nome | String | NOT NULL | Nome completo |
| email | String | NOT NULL, UNIQUE, EMAIL | Endereço de email |
| cpf | String | NOT NULL, UNIQUE | CPF no formato ###.###.###-## |
| senha | String | NOT NULL | Senha de acesso |
| tipo | Enum | NOT NULL | ALUNO, PROFESSOR ou FUNCIONARIO |
| ativo | Boolean | NOT NULL, DEFAULT true | Status do usuário |

**Relacionamentos:**
- Um usuário pode ter vários empréstimos (1:N)

#### 6.2.3 Emprestimo

Representa uma transação de empréstimo de livro.

| Campo | Tipo | Restrições | Descrição |
|-------|------|------------|-----------|
| id | Long | PK, Auto-increment | Identificador único |
| usuario_id | Long | FK, NOT NULL | Referência ao usuário |
| livro_id | Long | FK, NOT NULL | Referência ao livro |
| dataEmprestimo | LocalDate | NOT NULL | Data do empréstimo |
| dataDevolucaoPrevista | LocalDate | NOT NULL | Data prevista de devolução |
| dataDevolucaoReal | LocalDate | NULLABLE | Data real da devolução |
| multa | Double | DEFAULT 0.0 | Valor da multa em reais |
| ativo | Boolean | NOT NULL, DEFAULT true | Empréstimo ativo ou encerrado |

**Relacionamentos:**
- Pertence a um usuário (N:1)
- Refere-se a um livro (N:1)

---

## 7. Regras de Negócio

### RN-01: Prazo de Empréstimo
- **Descrição:** O prazo padrão de devolução é de 14 dias corridos a partir da data do empréstimo.
- **Impacto:** Afeta o cálculo da data de devolução prevista
- **Implementação:** EmprestimoService.calcularDataDevolucao()

### RN-02: ISBN Único
- **Descrição:** Não deve ser possível cadastrar dois livros com o mesmo ISBN.
- **Impacto:** Garantia de integridade do acervo
- **Implementação:** LivroService.salvar()
- **Mensagem de erro:** "ISBN já cadastrado!"

### RN-03: Multa por Atraso
- **Descrição:** A multa por atraso é de R$ 2,00 (dois reais) por dia de atraso.
- **Cálculo:** Multa = (Data Real - Data Prevista) × R$ 2,00
- **Implementação:** EmprestimoService.calcularMulta()

### RN-04: Disponibilidade para Empréstimo
- **Descrição:** Só é possível emprestar um livro se houver exemplares disponíveis (quantidade disponível > 0).
- **Impacto:** Evita empréstimos de livros indisponíveis
- **Implementação:** EmprestimoService.realizarEmprestimo()

### RN-05: Exclusão de Livro
- **Descrição:** Livros com empréstimos ativos não podem ser excluídos do sistema.
- **Justificativa:** Manter integridade referencial e histórico
- **Implementação:** LivroService.excluir()
- **Mensagem de erro:** "Não é possível excluir livro com empréstimos ativos"

### RN-06: Exclusão de Usuário
- **Descrição:** Usuários com empréstimos ativos não podem ser excluídos do sistema.
- **Justificativa:** Manter integridade referencial e rastreabilidade
- **Implementação:** UsuarioService.excluir()
- **Mensagem de erro:** "Não é possível excluir usuário com empréstimos ativos"

### RN-07: Validação de CPF
- **Descrição:** O CPF deve seguir o formato: ###.###.###-##
- **Exemplos válidos:** 123.456.789-00, 987.654.321-99
- **Implementação:** UsuarioService.validarCPF()

### RN-08: Autenticação
- **Descrição:** Apenas usuários ativos (status = true) podem fazer login no sistema.
- **Justificativa:** Controle de acesso
- **Implementação:** UsuarioService.autenticar()

### RN-09: Tipos de Usuário
- **Descrição:** O sistema suporta três tipos de usuários: ALUNO, PROFESSOR, FUNCIONARIO
- **Diferenças:** 
  - ALUNO: Usuário padrão
  - PROFESSOR: Pode ter benefícios futuros
  - FUNCIONARIO: Gerencia o sistema

### RN-10: Email Único
- **Descrição:** Não deve ser possível cadastrar dois usuários com o mesmo email.
- **Implementação:** UsuarioService.salvar()
- **Mensagem de erro:** "Email já cadastrado"

### RN-11: CPF Único
- **Descrição:** Não deve ser possível cadastrar dois usuários com o mesmo CPF.
- **Implementação:** UsuarioService.salvar()
- **Mensagem de erro:** "CPF já cadastrado"

### RN-12: Devolução Única
- **Descrição:** Um empréstimo não pode ser devolvido mais de uma vez.
- **Validação:** Sistema verifica se dataDevolucaoReal já está preenchida
- **Implementação:** EmprestimoService.registrarDevolucao()
- **Mensagem de erro:** "Empréstimo já foi devolvido"

---

## 8. Requisitos Funcionais

### RF-01: Cadastro de Livros
**Prioridade:** Alta  
**Descrição:** O sistema deve permitir o cadastro de livros contendo título, autor, ISBN, editora, ano de publicação e quantidade de exemplares.

**Critérios de Aceitação:**
- Todos os campos obrigatórios devem ser preenchidos
- ISBN deve ser único no sistema
- Ano deve estar entre 1000 e 2100
- Quantidade de exemplares deve ser maior que zero
- Sistema deve exibir mensagem de sucesso após cadastro

### RF-02: Cadastro de Usuários
**Prioridade:** Alta  
**Descrição:** O sistema deve permitir o cadastro de usuários contendo nome, email, CPF, senha e tipo de usuário.

**Critérios de Aceitação:**
- Todos os campos obrigatórios devem ser preenchidos
- Email deve ser válido e único
- CPF deve seguir o formato ###.###.###-## e ser único
- Tipo deve ser: ALUNO, PROFESSOR ou FUNCIONARIO
- Usuário inicia como ativo por padrão

### RF-03: Validação de ISBN
**Prioridade:** Média  
**Descrição:** O sistema deve validar o formato do ISBN antes de salvar um livro.

**Critérios de Aceitação:**
- ISBN deve seguir padrão internacional
- Sistema deve rejeitar ISBNs duplicados
- Mensagem clara de erro deve ser exibida

### RF-04: Validação de CPF
**Prioridade:** Média  
**Descrição:** O sistema deve validar o formato do CPF (###.###.###-##) antes de salvar um usuário.

**Critérios de Aceitação:**
- CPF deve ter exatamente 11 dígitos numéricos
- Formato deve ser ###.###.###-##
- Sistema deve rejeitar CPFs duplicados

### RF-05: Busca de Livros
**Prioridade:** Alta  
**Descrição:** O sistema deve permitir buscar livros por título, autor ou ISBN.

**Critérios de Aceitação:**
- Busca por título deve ser case-insensitive
- Busca por autor deve ser case-insensitive
- Busca por ISBN deve ser exata
- Resultados devem ser exibidos em lista

### RF-06: Listagem de Livros
**Prioridade:** Alta  
**Descrição:** O sistema deve listar todos os livros com suas quantidades disponíveis.

**Critérios de Aceitação:**
- Lista deve mostrar quantidade total de exemplares
- Lista deve mostrar quantidade disponível
- Livros sem exemplares disponíveis devem ser destacados

### RF-07: Edição de Dados
**Prioridade:** Média  
**Descrição:** O sistema deve permitir editar informações de livros e usuários cadastrados.

**Critérios de Aceitação:**
- Todas as validações devem ser aplicadas na edição
- Quantidade disponível de livros não pode ser editada diretamente
- Sistema deve manter histórico de alterações

### RF-08: Exclusão de Livros
**Prioridade:** Média  
**Descrição:** O sistema deve permitir excluir livros desde que não possuam empréstimos ativos.

**Critérios de Aceitação:**
- Sistema deve validar empréstimos ativos antes de excluir
- Mensagem clara deve ser exibida em caso de impedimento
- Confirmação deve ser solicitada antes da exclusão

### RF-09: Exclusão de Usuários
**Prioridade:** Média  
**Descrição:** O sistema deve permitir excluir usuários desde que não possuam empréstimos ativos.

**Critérios de Aceitação:**
- Sistema deve validar empréstimos ativos antes de excluir
- Histórico de empréstimos anteriores deve ser mantido
- Confirmação deve ser solicitada antes da exclusão

### RF-10: Realizar Empréstimo
**Prioridade:** Alta  
**Descrição:** O sistema deve permitir realizar empréstimos associando um usuário ativo a um livro disponível.

**Critérios de Aceitação:**
- Usuário deve estar ativo
- Livro deve ter exemplares disponíveis
- Data de devolução prevista deve ser calculada automaticamente (14 dias)
- Quantidade disponível do livro deve ser decrementada

### RF-11: Cálculo de Data de Devolução
**Prioridade:** Alta  
**Descrição:** O sistema deve calcular automaticamente a data de devolução prevista como sendo 14 dias corridos após a data do empréstimo.

**Critérios de Aceitação:**
- Cálculo deve considerar dias corridos, não úteis
- Data deve ser armazenada junto com o empréstimo

### RF-12: Registrar Devolução
**Prioridade:** Alta  
**Descrição:** O sistema deve permitir registrar a devolução de um empréstimo.

**Critérios de Aceitação:**
- Data de devolução real deve ser a data atual
- Multa deve ser calculada automaticamente se houver atraso
- Empréstimo deve ser marcado como inativo
- Quantidade disponível do livro deve ser incrementada
- Sistema deve impedir devolução duplicada

### RF-13: Cálculo de Multa
**Prioridade:** Alta  
**Descrição:** O sistema deve calcular automaticamente a multa por atraso à taxa de R$ 2,00 por dia.

**Critérios de Aceitação:**
- Multa = (Data Real - Data Prevista) × R$ 2,00
- Apenas dias de atraso devem ser considerados
- Multa deve ser R$ 0,00 se devolução for no prazo

### RF-14: Dashboard
**Prioridade:** Média  
**Descrição:** O sistema deve exibir dashboard com estatísticas gerais.

**Critérios de Aceitação:**
- Total de livros cadastrados
- Total de usuários ativos
- Quantidade de empréstimos ativos
- Quantidade de livros disponíveis
- Quantidade de empréstimos atrasados
- Estatísticas devem ser atualizadas em tempo real

### RF-15: Autenticação
**Prioridade:** Alta  
**Descrição:** O sistema deve autenticar usuários através de email e senha.

**Critérios de Aceitação:**
- Apenas usuários ativos podem fazer login
- Senha deve ser validada
- Sessão deve ser criada após login bem-sucedido
- Mensagem de erro clara deve ser exibida para falhas

---

## 9. Requisitos Não-Funcionais

### RNF-01: Tecnologia Backend
**Categoria:** Tecnológico  
**Descrição:** O sistema deve ser desenvolvido em Java 17+ utilizando Spring Boot 3.2.

**Justificativa:** Tecnologia robusta, amplamente utilizada e com grande comunidade.

### RNF-02: Banco de Dados
**Categoria:** Tecnológico  
**Descrição:** O sistema deve utilizar banco de dados H2 em memória para desenvolvimento e testes.

**Justificativa:** Facilita testes e desenvolvimento sem necessidade de configuração externa.

### RNF-03: Interface
**Categoria:** Usabilidade  
**Descrição:** O sistema deve utilizar Thymeleaf para renderização de páginas HTML.

**Justificativa:** Integração nativa com Spring Boot e facilidade de uso.

### RNF-04: Responsividade
**Categoria:** Usabilidade  
**Descrição:** O sistema deve ser responsivo e funcionar corretamente nos principais navegadores.

**Métricas:**
- Deve funcionar em Chrome 90+
- Deve funcionar em Firefox 88+
- Deve funcionar em Edge 90+
- Deve funcionar em Safari 14+
- Layout deve se adaptar a telas de 320px a 1920px

### RNF-05: Performance
**Categoria:** Desempenho  
**Descrição:** O sistema deve iniciar em menos de 10 segundos.

**Métricas:**
- Tempo de inicialização < 10 segundos
- Tempo de resposta de páginas < 2 segundos
- Suporte a pelo menos 50 usuários simultâneos

### RNF-06: Segurança
**Categoria:** Segurança  
**Descrição:** O sistema deve implementar autenticação básica de usuários.

**Medidas:**
- Senhas devem ser armazenadas (em texto plano para fins didáticos)
- Validação de sessão em todas as páginas protegidas
- Logout deve invalidar sessão

### RNF-07: Manutenibilidade
**Categoria:** Manutenção  
**Descrição:** O código deve seguir boas práticas e padrões de projeto.

**Práticas:**
- Arquitetura em camadas (MVC)
- Separação de responsabilidades
- Código documentado (JavaDoc)
- Nomenclatura clara e consistente

### RNF-08: Testabilidade
**Categoria:** Qualidade  
**Descrição:** O sistema deve ser facilmente testável com JUnit 5 e Selenium.

**Requisitos:**
- Dependências injetáveis
- Métodos públicos testáveis
- IDs e classes CSS para elementos Selenium
- Mensagens de erro consistentes

### RNF-09: Disponibilidade
**Categoria:** Confiabilidade  
**Descrição:** O sistema deve estar disponível 99% do tempo em ambiente de desenvolvimento.

### RNF-10: Compatibilidade
**Categoria:** Portabilidade  
**Descrição:** O sistema deve ser executável em qualquer sistema operacional com Java 17+.

**Sistemas suportados:**
- Windows 10+
- macOS 10.15+
- Linux (Ubuntu 20.04+, Fedora 35+, etc.)

---

## 10. Casos de Uso

### UC-01: Fazer Login no Sistema

**Ator Principal:** Usuário (Aluno, Professor ou Funcionário)  
**Pré-condições:** Usuário deve estar cadastrado e ativo no sistema  
**Pós-condições:** Usuário autenticado e redirecionado ao dashboard

**Fluxo Principal:**
1. Usuário acessa a URL do sistema (http://localhost:8080)
2. Sistema exibe tela de login
3. Usuário informa email e senha
4. Sistema valida as credenciais
5. Sistema cria sessão para o usuário
6. Sistema redireciona usuário para o dashboard

**Fluxos Alternativos:**

**3a. Email não cadastrado:**
1. Sistema exibe mensagem "Email ou senha inválidos"
2. Retorna ao passo 2

**3b. Senha incorreta:**
1. Sistema exibe mensagem "Email ou senha inválidos"
2. Retorna ao passo 2

**3c. Usuário inativo:**
1. Sistema exibe mensagem "Usuário inativo"
2. Retorna ao passo 2

---

### UC-02: Cadastrar Livro

**Ator Principal:** Funcionário  
**Pré-condições:** Funcionário autenticado no sistema  
**Pós-condições:** Novo livro cadastrado no acervo

**Fluxo Principal:**
1. Funcionário acessa menu "Livros"
2. Funcionário clica em "Novo Livro"
3. Sistema exibe formulário de cadastro
4. Funcionário preenche:
   - Título
   - Autor
   - ISBN
   - Editora (opcional)
   - Ano de publicação
   - Quantidade de exemplares
5. Funcionário clica em "Salvar"
6. Sistema valida os dados
7. Sistema salva o livro
8. Sistema define quantidade disponível = quantidade de exemplares
9. Sistema exibe mensagem de sucesso
10. Sistema redireciona para lista de livros

**Fluxos Alternativos:**

**6a. Campos obrigatórios não preenchidos:**
1. Sistema exibe mensagem de erro para cada campo
2. Retorna ao passo 4

**6b. ISBN já cadastrado:**
1. Sistema exibe mensagem "ISBN já cadastrado!"
2. Retorna ao passo 4

**6c. Ano fora do intervalo válido:**
1. Sistema exibe mensagem "Ano deve estar entre 1000 e 2100"
2. Retorna ao passo 4

**6d. Quantidade inválida:**
1. Sistema exibe mensagem "Quantidade deve ser maior que 0"
2. Retorna ao passo 4

---

### UC-03: Buscar Livro

**Ator Principal:** Funcionário  
**Pré-condições:** Funcionário autenticado no sistema  
**Pós-condições:** Livros correspondentes à busca são exibidos

**Fluxo Principal:**
1. Funcionário acessa menu "Livros"
2. Sistema exibe lista de livros e campo de busca
3. Funcionário seleciona tipo de busca (Título ou Autor)
4. Funcionário digita termo de busca
5. Funcionário clica em "Buscar"
6. Sistema realiza busca no banco de dados
7. Sistema exibe resultados da busca

**Fluxos Alternativos:**

**7a. Nenhum livro encontrado:**
1. Sistema exibe mensagem "Nenhum livro encontrado"
2. Retorna ao passo 2

---

### UC-04: Editar Livro

**Ator Principal:** Funcionário  
**Pré-condições:** Funcionário autenticado, livro deve existir  
**Pós-condições:** Informações do livro atualizadas

**Fluxo Principal:**
1. Funcionário acessa lista de livros
2. Funcionário clica no ícone de edição do livro desejado
3. Sistema carrega dados do livro no formulário
4. Funcionário altera as informações desejadas
5. Funcionário clica em "Salvar"
6. Sistema valida os dados
7. Sistema atualiza o livro
8. Sistema exibe mensagem de sucesso
9. Sistema redireciona para lista de livros

**Fluxos Alternativos:**

**6a. Dados inválidos:**
1. Sistema exibe mensagens de erro
2. Retorna ao passo 4

---

### UC-05: Excluir Livro

**Ator Principal:** Funcionário  
**Pré-condições:** Funcionário autenticado, livro deve existir  
**Pós-condições:** Livro removido do sistema

**Fluxo Principal:**
1. Funcionário acessa lista de livros
2. Funcionário clica no ícone de exclusão do livro desejado
3. Sistema exibe confirmação "Tem certeza que deseja excluir este livro?"
4. Funcionário confirma a exclusão
5. Sistema verifica se há empréstimos ativos
6. Sistema exclui o livro
7. Sistema exibe mensagem de sucesso
8. Sistema atualiza a lista de livros

**Fluxos Alternativos:**

**4a. Funcionário cancela:**
1. Sistema retorna à lista de livros

**5a. Livro possui empréstimos ativos:**
1. Sistema exibe mensagem "Não é possível excluir livro com empréstimos ativos"
2. Retorna ao passo 1

---

### UC-06: Cadastrar Usuário

**Ator Principal:** Funcionário  
**Pré-condições:** Funcionário autenticado no sistema  
**Pós-condições:** Novo usuário cadastrado

**Fluxo Principal:**
1. Funcionário acessa menu "Usuários"
2. Funcionário clica em "Novo Usuário"
3. Sistema exibe formulário de cadastro
4. Funcionário preenche:
   - Nome completo
   - Email
   - CPF
   - Senha
   - Tipo de usuário (Aluno/Professor/Funcionário)
5. Funcionário clica em "Salvar"
6. Sistema valida os dados
7. Sistema valida formato do CPF
8. Sistema verifica unicidade de email e CPF
9. Sistema salva o usuário com status ativo
10. Sistema exibe mensagem de sucesso
11. Sistema redireciona para lista de usuários

**Fluxos Alternativos:**

**6a. Campos obrigatórios não preenchidos:**
1. Sistema exibe mensagens de erro
2. Retorna ao passo 4

**7a. CPF em formato inválido:**
1. Sistema exibe mensagem "CPF inválido"
2. Retorna ao passo 4

**8a. Email já cadastrado:**
1. Sistema exibe mensagem "Email já cadastrado"
2. Retorna ao passo 4

**8b. CPF já cadastrado:**
1. Sistema exibe mensagem "CPF já cadastrado"
2. Retorna ao passo 4

---

### UC-07: Realizar Empréstimo

**Ator Principal:** Funcionário  
**Pré-condições:** Funcionário autenticado, existem usuários ativos e livros disponíveis  
**Pós-condições:** Empréstimo registrado, disponibilidade do livro decrementada

**Fluxo Principal:**
1. Funcionário acessa menu "Empréstimos"
2. Funcionário clica em "Novo Empréstimo"
3. Sistema exibe formulário com lista de usuários ativos e livros disponíveis
4. Funcionário seleciona o usuário
5. Funcionário seleciona o livro
6. Sistema exibe informações sobre prazo (14 dias) e multa (R$ 2,00/dia)
7. Funcionário clica em "Realizar Empréstimo"
8. Sistema valida disponibilidade do livro
9. Sistema cria empréstimo com:
   - Data de empréstimo = data atual
   - Data de devolução prevista = data atual + 14 dias
   - Status = ativo
10. Sistema decrementa quantidade disponível do livro
11. Sistema exibe mensagem de sucesso
12. Sistema redireciona para lista de empréstimos

**Fluxos Alternativos:**

**8a. Livro indisponível:**
1. Sistema exibe mensagem "Livro indisponível para empréstimo"
2. Retorna ao passo 3

**4a. Nenhum usuário ativo:**
1. Sistema exibe mensagem "Não há usuários ativos"
2. Desabilita botão de salvar

**5a. Nenhum livro disponível:**
1. Sistema exibe mensagem "Não há livros disponíveis"
2. Desabilita botão de salvar

---

### UC-08: Registrar Devolução

**Ator Principal:** Funcionário  
**Pré-condições:** Funcionário autenticado, empréstimo deve estar ativo  
**Pós-condições:** Devolução registrada, multa calculada, disponibilidade incrementada

**Fluxo Principal:**
1. Funcionário acessa lista de empréstimos ativos
2. Funcionário localiza o empréstimo a ser devolvido
3. Funcionário clica em "Devolver"
4. Sistema define data de devolução real = data atual
5. Sistema calcula dias de atraso (se houver)
6. Sistema calcula multa: dias de atraso × R$ 2,00
7. Sistema marca empréstimo como inativo
8. Sistema incrementa quantidade disponível do livro
9. Sistema salva as alterações
10. Sistema exibe mensagem com valor da multa (se houver)
11. Sistema atualiza lista de empréstimos

**Fluxos Alternativos:**

**5a. Devolução no prazo:**
1. Sistema define multa = R$ 0,00
2. Continua no passo 7

**5b. Devolução com atraso:**
1. Sistema calcula dias de atraso
2. Sistema calcula multa
3. Continua no passo 7

---

### UC-09: Visualizar Dashboard

**Ator Principal:** Funcionário  
**Pré-condições:** Funcionário autenticado  
**Pós-condições:** Estatísticas exibidas

**Fluxo Principal:**
1. Funcionário faz login no sistema
2. Sistema redireciona para dashboard automaticamente
3. Sistema calcula estatísticas:
   - Total de livros cadastrados
   - Total de usuários ativos
   - Quantidade de empréstimos ativos
   - Quantidade de livros disponíveis
   - Quantidade de empréstimos atrasados
4. Sistema exibe estatísticas em cards coloridos
5. Sistema exibe botões de acesso rápido:
   - Novo Empréstimo
   - Cadastrar Livro
   - Cadastrar Usuário

**Fluxos Alternativos:**

**3a. Sistema sem dados:**
1. Sistema exibe todos os contadores como zero
2. Continua no passo 4

---

### UC-10: Consultar Histórico de Empréstimos

**Ator Principal:** Funcionário  
**Pré-condições:** Funcionário autenticado  
**Pós-condições:** Histórico exibido

**Fluxo Principal:**
1. Funcionário acessa lista de usuários
2. Funcionário clica no ícone de histórico do usuário desejado
3. Sistema busca todos os empréstimos do usuário
4. Sistema exibe lista com:
   - Livro emprestado
   - Data do empréstimo
   - Data de devolução prevista
   - Data de devolução real
   - Valor da multa
   - Status (Ativo/Devolvido/Atrasado)
5. Funcionário visualiza o histórico

**Fluxos Alternativos:**

**3a. Usuário sem empréstimos:**
1. Sistema exibe mensagem "Usuário não possui empréstimos"

---

## 11. Fluxos do Sistema

### 11.1 Fluxo de Autenticação

```mermaid
sequenceDiagram
    actor Usuario
    participant Browser
    participant HomeController
    participant UsuarioService
    participant UsuarioRepository
    participant Database
    
    Usuario->>Browser: Acessa sistema
    Browser->>HomeController: GET /
    HomeController->>Browser: Redirect /login
    Browser->>HomeController: GET /login
    HomeController->>Browser: Retorna login.html
    Browser->>Usuario: Exibe formulário
    
    Usuario->>Browser: Preenche credenciais e clica Entrar
    Browser->>HomeController: POST /login (email, senha)
    HomeController->>UsuarioService: autenticar(email, senha)
    UsuarioService->>UsuarioRepository: findByEmail(email)
    UsuarioRepository->>Database: SELECT * FROM usuarios
    Database-->>UsuarioRepository: Usuario (se existir)
    UsuarioRepository-->>UsuarioService: Optional<Usuario>
    
    alt Credenciais válidas e usuário ativo
        UsuarioService-->>HomeController: Usuario autenticado
        HomeController->>HomeController: Cria sessão HTTP
        HomeController->>Browser: Redirect /dashboard
        Browser->>Usuario: Exibe Dashboard
    else Credenciais inválidas
        UsuarioService-->>HomeController: Optional.empty()
        HomeController->>Browser: Redirect /login com erro
        Browser->>Usuario: Exibe "Email ou senha inválidos"
    end

```

### 11.2 Fluxo de Empréstimo

```mermaid
sequenceDiagram
    actor Funcionario
    participant Browser
    participant EmprestimoController
    participant EmprestimoService
    participant LivroService
    participant Repository
    participant Database
    
    Funcionario->>Browser: Acessa Novo Empréstimo
    Browser->>EmprestimoController: GET /emprestimos/novo
    EmprestimoController->>EmprestimoController: Busca usuários e livros
    EmprestimoController->>Browser: Retorna formulário
    Browser->>Funcionario: Exibe opções
    
    Funcionario->>Browser: Seleciona usuário e livro
    Browser->>EmprestimoController: POST /emprestimos/realizar
    EmprestimoController->>EmprestimoService: realizarEmprestimo(usuario, livro)
    
    alt Livro disponível
        EmprestimoService->>EmprestimoService: Calcula data devolução (7 dias)
        Note over EmprestimoService: Bug: usa 7 dias em vez de 14
        EmprestimoService->>Repository: save(emprestimo)
        Repository->>Database: INSERT INTO emprestimos
        Database-->>Repository: OK
        Repository-->>EmprestimoService: Emprestimo salvo
        
        EmprestimoService->>LivroService: decrementarDisponibilidade(livro)
        LivroService->>Repository: save(livro)
        Repository->>Database: UPDATE livros
        Database-->>Repository: OK
        Repository-->>LivroService: OK
        LivroService-->>EmprestimoService: OK
        
        EmprestimoService-->>EmprestimoController: Sucesso
        EmprestimoController->>Browser: Redirect com sucesso
        Browser->>Funcionario: Exibe "Empréstimo realizado!"
        
    else Livro indisponível
        EmprestimoService-->>EmprestimoController: Erro
        EmprestimoController->>Browser: Redirect com erro
        Browser->>Funcionario: Exibe "Livro indisponível"
    end
```

### 11.3 Fluxo de Devolução

```mermaid
sequenceDiagram
    actor Funcionario
    participant Browser
    participant EmprestimoController
    participant EmprestimoService
    participant LivroService
    participant Repository
    participant Database
    
    Funcionario->>Browser: Acessa empréstimos ativos
    Browser->>EmprestimoController: GET /emprestimos?filtro=ativos
    EmprestimoController->>Browser: Lista de empréstimos
    Browser->>Funcionario: Exibe lista
    
    Funcionario->>Browser: Clica "Devolver"
    Browser->>EmprestimoController: GET /emprestimos/devolver/{id}
    EmprestimoController->>EmprestimoService: registrarDevolucao(id)
    
    EmprestimoService->>Repository: findById(id)
    Repository->>Database: SELECT emprestimo
    Database-->>Repository: Emprestimo
    Repository-->>EmprestimoService: Emprestimo
    
    alt Não devolvido ainda
        EmprestimoService->>EmprestimoService: Define dataDevolucaoReal = hoje
        EmprestimoService->>EmprestimoService: Calcula dias de atraso
        
        alt Com atraso
            EmprestimoService->>EmprestimoService: multa = diasAtraso × 3.0
            Note over EmprestimoService: Bug: R$ 3,00 em vez de R$ 2,00
        else Sem atraso
            EmprestimoService->>EmprestimoService: multa = 0.0
        end
        
        EmprestimoService->>EmprestimoService: ativo = false
        EmprestimoService->>Repository: save(emprestimo)
        Repository->>Database: UPDATE emprestimo
        Database-->>Repository: OK
        
        EmprestimoService->>LivroService: incrementarDisponibilidade()
        LivroService->>Repository: save(livro)
        Repository->>Database: UPDATE livro
        Database-->>Repository: OK
        LivroService-->>EmprestimoService: OK
        
        EmprestimoService-->>EmprestimoController: Emprestimo devolvido
        EmprestimoController->>Browser: Redirect com mensagem
        
        alt Multa > 0
            Browser->>Funcionario: "Devolução registrada! Multa: R$ X,XX"
        else Sem multa
            Browser->>Funcionario: "Devolução registrada! Sem multa"
        end
        
    else Já devolvido
        EmprestimoService-->>EmprestimoController: Erro
        EmprestimoController->>Browser: Redirect com erro
        Browser->>Funcionario: "Empréstimo já foi devolvido"
    end
```

---

## 12. Matriz de Rastreabilidade

### 12.1 Requisitos Funcionais × Casos de Uso

| RF | Caso de Uso | Prioridade |
|----|-------------|------------|
| RF-01 | UC-02 (Cadastrar Livro) | Alta |
| RF-02 | UC-06 (Cadastrar Usuário) | Alta |
| RF-03 | UC-02 (Cadastrar Livro) | Média |
| RF-04 | UC-06 (Cadastrar Usuário) | Média |
| RF-05 | UC-03 (Buscar Livro) | Alta |
| RF-06 | UC-02, UC-03, UC-04 | Alta |
| RF-07 | UC-04 (Editar Livro) | Média |
| RF-08 | UC-05 (Excluir Livro) | Média |
| RF-09 | UC-06 (Excluir Usuário) | Média |
| RF-10 | UC-07 (Realizar Empréstimo) | Alta |
| RF-11 | UC-07 (Realizar Empréstimo) | Alta |
| RF-12 | UC-08 (Registrar Devolução) | Alta |
| RF-13 | UC-08 (Registrar Devolução) | Alta |
| RF-14 | UC-09 (Visualizar Dashboard) | Média |
| RF-15 | UC-01 (Fazer Login) | Alta |

### 12.2 Regras de Negócio × Requisitos

| RN | Requisitos Relacionados | Impacto |
|----|------------------------|---------|
| RN-01 | RF-10, RF-11 | Alto |
| RN-02 | RF-01, RF-03 | Alto |
| RN-03 | RF-12, RF-13 | Alto |
| RN-04 | RF-10 | Alto |
| RN-05 | RF-08 | Médio |
| RN-06 | RF-09 | Médio |
| RN-07 | RF-02, RF-04 | Médio |
| RN-08 | RF-15 | Alto |
| RN-09 | RF-02 | Baixo |
| RN-10 | RF-02 | Alto |
| RN-11 | RF-02 | Alto |
| RN-12 | RF-12 | Médio |

---

## 13. Configuração e Execução

### 13.1 Pré-requisitos

```
- Java JDK 17 ou superior
- Eclipse IDE (ou IntelliJ IDEA)
- Maven 3.6+
- Git (opcional)
- Navegador web moderno (Chrome, Firefox, Edge, Safari)
```

### 13.2 Instalação

**Passo 1: Clonar ou Baixar o Projeto**
```bash
# Opção 1: Clonar do repositório
git clone https://github.com/seu-usuario/bibliotech.git
cd bibliotech

# Opção 2: Extrair arquivo ZIP
unzip bibliotech.zip
cd bibliotech
```

**Passo 2: Importar no Eclipse**
```
1. Abrir Eclipse
2. File → Import → Maven → Existing Maven Projects
3. Selecionar a pasta do projeto
4. Aguardar download das dependências
```

**Passo 3: Compilar o Projeto**
```bash
mvn clean install
```

**Passo 4: Executar a Aplicação**
```
1. Localizar BiblioTechApplication.java
2. Botão direito → Run As → Java Application
3. Aguardar mensagem: "BiblioTech iniciado com sucesso!"
```

**Passo 5: Acessar o Sistema**
```
URL: http://localhost:8080
Login: admin@bibliotech.com
Senha: admin123
```

### 13.3 Configurações

**application.properties:**
```properties
# Servidor
server.port=8080

# Banco de Dados H2
spring.datasource.url=jdbc:h2:mem:bibliotech
spring.datasource.username=sa
spring.datasource.password=

# Console H2 (para debug)
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

# Thymeleaf
spring.thymeleaf.cache=false
```

### 13.4 Dados de Teste

**Usuários Pré-cadastrados:**

| Nome | Email | Senha | Tipo |
|------|-------|-------|------|
| Administrador | admin@bibliotech.com | admin123 | FUNCIONARIO |
| João Silva | joao@email.com | senha123 | ALUNO |
| Maria Santos | maria@email.com | senha123 | ALUNO |
| Prof. Carlos | carlos@email.com | senha123 | PROFESSOR |

**Livros Pré-cadastrados:**
- Clean Code (Robert C. Martin) - 3 exemplares
- Design Patterns (Gang of Four) - 2 exemplares
- Refactoring (Martin Fowler) - 4 exemplares
- Test Driven Development (Kent Beck) - 2 exemplares
- The Pragmatic Programmer (Hunt & Thomas) - 3 exemplares

---

## 14. Glossário

**Acervo:** Conjunto de todos os livros cadastrados no sistema.

**Ativo:** Status que indica se um usuário ou empréstimo está vigente.

**CPF:** Cadastro de Pessoa Física, documento de identificação brasileiro.

**CRUD:** Create, Read, Update, Delete - operações básicas de banco de dados.

**Dashboard:** Painel de controle que exibe estatísticas e informações gerais.

**Disponibilidade:** Quantidade de exemplares de um livro que estão disponíveis para empréstimo.

**Empréstimo:** Transação que registra a saída de um livro da biblioteca.

**Empréstimo Ativo:** Empréstimo que ainda não foi devolvido.

**Empréstimo Atrasado:** Empréstimo cuja data de devolução prevista já passou.

**Exemplar:** Cópia física de um livro.

**ISBN:** International Standard Book Number, código único de identificação de livros.

**JavaDoc:** Sistema de documentação de código Java.

**JPA:** Java Persistence API, especificação para persistência de dados.

**Maven:** Ferramenta de automação de build e gerenciamento de dependências.

**Multa:** Valor financeiro cobrado por atraso na devolução.

**ORM:** Object-Relational Mapping, técnica de mapeamento objeto-relacional.

**Repository:** Camada de acesso a dados no padrão Repository Pattern.

**Service:** Camada que contém a lógica de negócio da aplicação.

**Spring Boot:** Framework Java para desenvolvimento de aplicações.

**Thymeleaf:** Template engine para Java.

**Usuario Ativo:** Usuário que pode fazer login e ter empréstimos.

---

## 15. Referências

### Documentação Técnica
- [Spring Boot Reference](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Thymeleaf Documentation](https://www.thymeleaf.org/documentation.html)
- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [Selenium Documentation](https://www.selenium.dev/documentation/)

### Padrões e Boas Práticas
- [Clean Code (Robert C. Martin)](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
- [Design Patterns (Gang of Four)](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612)

---

**Documento gerado em:** Outubro 2025  
**Versão:** 1.0  
**Status:** ✅ Completo  
**Última atualização:** 24/10/2025