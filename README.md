# Protótipo de Compilador — Estudo Guiado (Sebesta)

Este repositório documenta um **roteiro de estudo prático** baseado no livro  
**Conceitos de Linguagens de Programação — Robert W. Sebesta**, com foco em **adquirir as capacidades necessárias para implementar um protótipo de compilador**.

> ⚠️ Este projeto **não começa com código**.  
> Ele começa com **projeto de linguagem**, exatamente como um compilador real.

---

## 🎯 Objetivo

- Compreender os **fundamentos de linguagens de programação**
- Projetar uma **mini-linguagem**
- Implementar um **protótipo funcional** contendo:
  - Analisador léxico
  - Analisador sintático
  - AST
  - Análise semântica básica
  - Execução interpretada

---

## 📚 Base Teórica

Livro principal:

- **Conceitos de Linguagens de Programação**
- Autor: Robert W. Sebesta
- Edição: 9ª

Este livro fornece a **base conceitual**, não um tutorial de implementação.

---

## 🧭 Roteiro de Estudo por Capítulo

---

### 📘 Capítulo 1 — Introdução

**Objetivo:**  
Compreender o panorama completo de linguagens e sistemas de tradução antes de escrever qualquer código.

#### Exercícios práticos
- Desenhar o fluxo de um compilador:
  
  Código Fonte → Lexer → Parser → AST → Execução

- Responder por escrito:
- Qual a diferença entre compilador e interpretador?
- Onde ocorrem:
  - erros léxicos
  - erros sintáticos
  - erros semânticos

❌ **Não codar ainda**

---

### 📘 Capítulo 3 — Descrição de Sintaxe e Semântica

**Objetivo:**  
Aprender a **definir uma linguagem**, não a implementá-la.

#### Exercícios práticos
- Criar uma **mini-linguagem** com:
- variáveis
- números inteiros
- operadores `+ - * /`
- atribuição
- Escrever:
- gramática em **EBNF**
- regras de precedência
- Identificar:
- ambiguidades
- associatividade

Exemplo mental:
```text
x = 2 + 3 * 4
```
❌ Ainda não codar
👉 Aqui você projeta, não implementa.


### 📘 Capítulo 4 — Análise Léxica e Sintática

**Objetivo:**
Conectar gramática → código.

#### Exercícios práticos

- Listar todos os tokens da linguagem:

- IDENTIFIER

- NUMBER

- PLUS, MINUS, STAR, SLASH

- ASSIGN

- Simular manualmente:

- tokenização de uma linha

- construção da árvore sintática

- Decidir:

- tipo de parser (ex: recursivo descendente)

✅ AQUI COMEÇA O CÓDIGO

- Implementar:

- Lexer

- Parser

- AST (estrutura de dados)

👉 Este é o marco zero da implementação.

### 📘 Capítulo 5 — Nomes, Escopos e Vinculação

**Objetivo:**
Preparar a base da análise semântica.

#### Exercícios práticos

- Desenhar uma tabela de símbolos

- Simular:

- dois blocos com variáveis de mesmo nome

- Definir:

- escopo léxico

✅ Codar:

- tabela de símbolos

- resolução de variáveis

### 📘 Capítulo 6 — Tipos de Dados

**Objetivo:**
Impedir código semanticamente inválido.

#### Exercícios práticos

- Definir:

- tipos permitidos

- regras de coerção

- Criar exemplos:

- válidos

- inválidos (erro de tipo)

✅ Codar:

- verificação de tipos

- erros semânticos simples


### 📘 Capítulo 7 — Expressões e Atribuições

**Objetivo:**
Fazer o programa funcionar de fato.

#### Exercícios práticos

- Montar ASTs completos

- Avaliar expressões passo a passo

- Simular execução manualmente

✅ Codar:

- avaliação da AST

- execução interpretada
