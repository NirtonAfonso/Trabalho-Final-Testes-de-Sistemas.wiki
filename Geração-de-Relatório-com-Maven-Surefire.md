# 📊 Tutorial: Gerando Relatórios de Testes com Maven Surefire Report Plugin

## 📋 Sumário

1. [Introdução](#introdução)
2. [Pré-requisitos](#pré-requisitos)
3. [Configuração do pom.xml](#configuração-do-pomxml)
4. [Como Executar os Testes e Gerar o Relatório no Eclipse](#como-executar-os-testes-e-gerar-o-relatório-no-eclipse)
5. [Como Interpretar o Relatório Gerado](#como-interpretar-o-relatório-gerado)
6. [Trabalhando com Bugs Propositais](#trabalhando-com-bugs-propositais)
7. [Perguntas Frequentes (FAQ)](#perguntas-frequentes-faq)

---

## Introdução

Este tutorial ensina como **gerar relatórios HTML automatizados** dos seus testes JUnit 5 usando o **Maven Surefire Report Plugin** diretamente no Eclipse, sem necessidade de usar o terminal/console.

### O que você vai aprender:

✅ Configurar o Maven para gerar relatórios HTML  
✅ Executar testes e gerar relatórios pela IDE Eclipse  
✅ Interpretar os resultados do relatório  
✅ Trabalhar com bugs propositais no código (como no trabalho BiblioTech)  

---

## Pré-requisitos

Antes de começar, certifique-se de ter:

- ✅ **Eclipse IDE** instalado (versão 2020 ou superior)
- ✅ **Java 17** ou superior configurado
- ✅ **Projeto Maven** configurado (com `pom.xml`)
- ✅ **Testes JUnit 5** implementados em `src/test/java`

---

## Configuração do pom.xml

### Passo 1: Abrir o arquivo pom.xml

No Eclipse, navegue até a raiz do projeto e abra o arquivo `pom.xml`.

### Passo 2: Adicionar o Plugin Surefire

Localize a seção `<build>` e adicione o **maven-surefire-plugin** dentro de `<plugins>`:

```xml
<build>
    <plugins>
        <!-- Plugin para executar os testes -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>3.2.5</version>
        </plugin>
    </plugins>
</build>
```

### Passo 3: Adicionar o Plugin de Relatório

Agora adicione a seção `<reporting>` **fora** da seção `<build>` (no mesmo nível):

```xml
<reporting>
    <plugins>
        <!-- Plugin para gerar relatórios HTML -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-report-plugin</artifactId>
            <version>3.2.5</version>
        </plugin>
    </plugins>
</reporting>
```

### Passo 4: Salvar o arquivo

Pressione `Ctrl + S` para salvar o arquivo `pom.xml`.

> ⚠️ **Atenção:** O projeto já está com o arquivo `pom.xml` atualizado, com isso só precisam baixar ele ou copiar seu conteúdo e salvar no seu proejeto 

---

## Como Executar os Testes e Gerar o Relatório no Eclipse

### Passo 1: Localizar o arquivo pom.xml

No **Project Explorer** do Eclipse, localize o arquivo `pom.xml` na raiz do seu projeto.

### Passo 2: Abrir o menu Run As

Clique com o **botão direito** no arquivo `pom.xml` e selecione:

```
Run As → Maven build...
```

> ⚠️ **Atenção:** Escolha `Maven build...` (com os três pontinhos), **não** `Maven build` (sem os pontinhos).

### Passo 3: Configurar os Goals

Uma janela chamada **Edit Configuration** será aberta. No campo **Goals**, digite:

```
clean test site
```

**Explicação dos comandos:**

| Comando | O que faz |
|---------|-----------|
| `clean` | Limpa a pasta `target/` removendo builds anteriores |
| `test` | Executa todos os testes JUnit |
| `site` | Gera o site com relatórios HTML |

### Passo 4: Executar

Clique no botão **Run**.

### Passo 5: Aguardar a Execução

O Eclipse mostrará o progresso no console. Aguarde até ver a mensagem:

```
[INFO] BUILD SUCCESS
[INFO] Total time: X.XXX s
```

Ou, se houver bugs propositais (esperado):

```
[INFO] BUILD FAILURE
[INFO] There are test failures.
```

**✅ Isso é NORMAL!** O relatório será gerado mesmo com falhas nos testes, mas a página html será gerada com o próximo passo.

### Passo 6: Gerar Relatório de Testes Já Executados

Se você já executou os testes anteriormente e só quer gerar o relatório HTML:

1. Clique com botão direito no `pom.xml`
2. Selecione `Run As → Maven build...`
3. Goals: `surefire-report:report`
4. Clique em **Run**

O relatório será gerado em `target/reports/surefire.html` usando os resultados anteriores.

### Passo 7: Localizar o Relatório Gerado

No **Project Explorer**, navegue até:

```
seu-projeto/
└── target/
    └── reports/
        └── surefire.html  ← CLIQUE AQUI COM DUPLO CLIQUE
```

---

## Como Interpretar o Relatório Gerado

### Estrutura do Relatório HTML

Quando você abrir o arquivo `surefire.html` no navegador, verá uma página com as seguintes seções:

---

### 1️⃣ Resumo Geral (Summary)

No topo da página, você verá um quadro resumo:

```
Tests    Errors    Failures    Skipped    Success Rate    Time
26       0         1           0          96.15%          0.532s
```

**Interpretação:**

| Campo | O que significa |
|-------|----------------|
| **Tests** | Total de testes executados (ex: 26) |
| **Errors** | Testes que deram erro técnico (exceções não tratadas) |
| **Failures** | Testes que falharam (assertions não passaram) ✅ **BUGS!** |
| **Skipped** | Testes ignorados (marcados com `@Disabled`) |
| **Success Rate** | Taxa de aprovação (ex: 96.15% = 25 de 26 passaram) |
| **Time** | Tempo total de execução |

**Exemplo de Interpretação:**

- **26 Tests:** Foram executados 26 testes no total
- **0 Errors:** Nenhum erro técnico (bom sinal)
- **1 Failures:** 1 teste falhou (encontrou 1 bug!)
- **96.15% Success Rate:** 25 testes passaram, 1 falhou

---

### 2️⃣ Detalhes por Pacote (Package List)

Logo abaixo, você verá uma tabela agrupando os testes por pacote:

```
Package                             Tests    Errors    Failures    Skipped    Success Rate    Time
br.com.senai.biblioteca.model       10       0         0           0          100%            0.244s
br.com.senai.biblioteca.service     16       0         1           0          93.75%          0.153s
```

**Interpretação:**

- O pacote `model` teve **100% de aprovação** (10/10 testes passaram)
- O pacote `service` teve **93.75%** (15/16 passaram, 1 falhou) ← **BUG aqui!**

Isso ajuda a identificar **em qual módulo está o problema**.

---

### 3️⃣ Detalhes por Classe de Teste (Test Cases)

Descendo a página, você verá uma lista de todas as classes de teste:

```
br.com.senai.biblioteca.model.LivroTest
    Tests: 10    Errors: 0    Failures: 0    Skipped: 0    Success Rate: 100%    Time: 0.244s

br.com.senai.biblioteca.service.MultaCalculatorTest
    Tests: 16    Errors: 0    Failures: 1    Skipped: 0    Success Rate: 93.75%    Time: 0.153s
```

**Interpretação:**

- `LivroTest`: Todos os 10 testes passaram ✅
- `MultaCalculatorTest`: 15 passaram, 1 falhou ❌ ← **Investigar!**

---

### 4️⃣ Detalhes dos Testes que Falharam (Failure Details)

Esta é a **seção mais importante** para encontrar bugs! Clique no nome da classe que falhou:

```
br.com.senai.biblioteca.service.MultaCalculatorTest.Deveidentificarcorretamentesemultaealta[4]

Test: Deveidentificarcorretamentesemultaealta(int, boolean)[4]
Time Elapsed: 0.029 sec

Error Message:
org.opentest4j.AssertionFailedError: Para multa de R$ 20,00, espera  ser alta
==> expected: <true> but was: <false>

Stack Trace:
at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
at br.com.senai.biblioteca.service.MultaCalculatorTest.Deveidentificarcorretamentesemultaealta(MultaCalculatorTest.java:66)
```

**Como Interpretar Esta Seção:**

1. **Nome do Teste:** `Deveidentificarcorretamentesemultaealta[4]`
   - O `[4]` indica que é o 4º parâmetro do teste parametrizado

2. **Tempo Decorrido:** `0.029 sec`
   - O teste executou rapidamente

3. **Mensagem de Erro:**
   ```
   Para multa de R$ 20,00, espera  ser alta
   ==> expected: <true> but was: <false>
   ```
   
   **Tradução:** 
   - O teste esperava que `isMultaAlta(20)` retornasse `true`
   - Mas o método retornou `false`
   - **CONCLUSÃO:** Há um bug no método `isMultaAlta()`!

4. **Stack Trace:**
   ```
   at MultaCalculatorTest.java:66
   ```
   - O erro aconteceu na **linha 66** do arquivo de teste
   - Você pode ir até essa linha para ver qual assertion falhou

---

### 5️⃣ Lista Completa de Testes (All Tests)

No final do relatório, há uma tabela com **todos os testes executados**:

```
Class                                                           Test                                           Time (s)    Result
br.com.senai.biblioteca.model.LivroTest$TesteIgualdade         deveSerIgualQuandoISBNIgual                   0.001       ✓ Success
br.com.senai.biblioteca.model.LivroTest$TesteIgualdade         deveSerDiferenteQuandoISBNDiferente           0.000       ✓ Success
br.com.senai.biblioteca.service.MultaCalculatorTest            Deveidentificarcorretamentesemultaealta[1]    0.002       ✓ Success
br.com.senai.biblioteca.service.MultaCalculatorTest            Deveidentificarcorretamentesemultaealta[4]    0.029       ✗ Failure
```

**Interpretação:**

- ✓ **Success:** Teste passou
- ✗ **Failure:** Teste falhou (bug encontrado!)

---

## Trabalhando com Bugs Propositais

### Por que o Build Falha Mesmo com Relatório Gerado?

No trabalho BiblioTech, o código contém **bugs propositais**. Quando você executar `clean test site`, verá:

```
[ERROR] Tests run: 26, Failures: 1, Errors: 0, Skipped: 0

[INFO] BUILD FAILURE
```

**⚠️ Isso é ESPERADO!** O Maven considera qualquer falha de teste como um "build failure".

---

## Perguntas Frequentes (FAQ)

### 1. O relatório não foi gerado. O que fazer?

**Verifique:**
- ✅ A pasta `target/reports/` existe?
- ✅ Você executou `site` no comando? (não apenas `test`)
- ✅ O console mostra `[INFO] Generating "Surefire Report" report`?

**Solução:**
Execute novamente com: `clean test site`

---

### 2. O console mostra "BUILD FAILURE". É normal?

**Sim!** Se o código tem bugs propositais (como no trabalho BiblioTech), o Maven vai falhar na fase de teste. Mas os relatórios não são gerados.

**Confirme se:**
```
target/surefire-reports/TEST-*.xml  ← Arquivos XML foram criados?
```

Se sim, execute: `surefire-report:report` para gerar o HTML.

---

### 3. Como sei se um teste falhou por bug ou por erro no meu teste?

**Teste Falhou (Bug no código):**
```
AssertionFailedError: expected: <true> but was: <false>
```
→ O código não se comporta como esperado

**Teste com Erro (Problema técnico):**
```
NullPointerException
IllegalFormatConversionException
```
→ Erro de programação (variável nula, tipo errado, etc.)

---

### 4. Posso gerar o relatório sem executar os testes novamente?

**Sim!** Se você já executou os testes, basta rodar:

```
Goals: surefire-report:report
```

Isso gera o HTML a partir dos XMLs existentes em `target/surefire-reports/`.

---

### 5. O relatório está em inglês. Como mudar para português?

O Maven Surefire Report Plugin gera relatórios em inglês por padrão. Para traduzir, você precisaria criar um template customizado, o que é complexo.

**Alternativa:** Interprete o relatório em inglês (este tutorial te ensina) e escreva sua análise em português no relatório final do trabalho.

---

### 6. Onde ficam os arquivos intermediários?

```
target/
├── surefire-reports/          ← Arquivos XML e TXT
│   ├── TEST-*.xml            ← Resultados em XML
│   └── *.txt                 ← Saída do console de cada teste
└── reports/
    └── surefire.html  ← Relatório HTML final
```