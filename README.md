# CatálogoX API

## Descrição

A CatálogoX API é uma aplicação REST desenvolvida em **Python**, utilizando **Flask** e **SQLite**, destinada ao gerenciamento de produtos.

Este projeto foi utilizado como estudo de caso na disciplina **Secure Programming and Coding** do curso de Defesa Cibernética do **Centro Universitário UniFECAF**, tendo como objetivo identificar vulnerabilidades de segurança, aplicar técnicas de programação segura e validar as correções por meio de análise estática utilizando a ferramenta **Bandit (SAST)**.

---

## Objetivos do Projeto

- Executar uma análise estática de segurança (SAST);
- Identificar vulnerabilidades presentes na aplicação;
- Corrigir as falhas encontradas utilizando boas práticas de Secure Programming;
- Validar as correções realizadas;
- Garantir que a aplicação permanecesse funcional após a remediação.

---

## Tecnologias Utilizadas

- Python 3.13
- Flask
- SQLite
- bcrypt
- Bandit (SAST)

---

## Estrutura do Projeto

```
.
├── app.py
├── catalogox.db
├── requirements.txt
└── README.md
```

---

## Como Executar

### 1. Clone o repositório

```bash
git clone <URL_DO_REPOSITORIO>
```

### 2. Acesse a pasta

```bash
cd UNIFECAF-Trabalho-catalogox-api-2026-main
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

### 4. Execute a aplicação

```bash
py app.py
```

A API será iniciada em:

```
http://127.0.0.1:5000
```

---

## Ferramenta de Análise de Segurança

Durante o desenvolvimento foi utilizada a ferramenta **Bandit**, responsável pela análise estática do código-fonte (SAST).

Comando utilizado:

```bash
py -m bandit -r .
```

---

## Vulnerabilidades Identificadas

A análise inicial identificou as seguintes vulnerabilidades:

- SQL Injection nas operações de INSERT, UPDATE e DELETE;
- Utilização do algoritmo criptográfico MD5 para autenticação;
- Execução da aplicação utilizando `debug=True`;
- Tratamento genérico de exceções durante a autenticação.

---

## Correções Implementadas

Foram aplicadas as seguintes melhorias de segurança:

- Substituição de consultas SQL construídas por concatenação por consultas parametrizadas;
- Substituição do algoritmo MD5 pelo bcrypt;
- Implementação da função `bcrypt.checkpw()` para validação segura de senhas;
- Desativação do modo de depuração (`debug=False`);
- Melhoria no tratamento de exceções durante o processo de autenticação.

---

## Resultado Final

Após todas as correções foi realizada uma nova análise utilizando a ferramenta Bandit.

Resultado obtido:

```
No issues identified.
```

A aplicação permaneceu totalmente funcional após a implementação das melhorias de segurança.

---

## Aprendizados

Este projeto permitiu aplicar, na prática, conceitos relacionados a:

- Secure Programming and Coding;
- Static Application Security Testing (SAST);
- OWASP Top 10;
- OWASP API Security Top 10;
- MITRE CWE;
- SQL Injection;
- Criptografia para armazenamento de senhas;
- Boas práticas de desenvolvimento seguro.

---

## Autor

**Robson Nunes da Silva**

Curso de Defesa Cibernética

Centro Universitário UniFECAF

Disciplina: **Secure Programming and Coding**

---

## Licença

Projeto desenvolvido exclusivamente para fins acadêmicos.