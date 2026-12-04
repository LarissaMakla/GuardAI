# DIO Agent — Especialização em Segurança da Informação

Projeto desenvolvido como parte do desafio da Digital Innovation One (DIO), com o objetivo de especializar o DIO Agent para atuar como um assistente de apoio à análise de segurança da informação.

A proposta foi utilizar o Hermes Agent para personalizar o comportamento do agente por meio de uma Skill, uma base de conhecimento e ajustes em sua persona, tornando suas orientações mais cuidadosas, contextualizadas e voltadas à segurança.

## Objetivos do projeto

- Analisar uma aplicação vulnerável a SQL Injection.
- Identificar e corrigir a vulnerabilidade.
- Validar a correção implementada.
- Especializar o agente para apoiar análises de segurança.
- Desenvolver e testar uma Skill de análise de vulnerabilidades.
- Melhorar a capacidade do agente de avaliar riscos antes de recomendar alterações em sistemas.

## Tecnologias e ferramentas

- **Python:** implementação e correção da aplicação vulnerável.
- **SQLite:** banco de dados utilizado na aplicação.
- **Hermes Agent:** execução e especialização do agente.
- **Git e GitHub:** versionamento e documentação do projeto.
- **Markdown:** documentação da Skill e da base de conhecimento.

## 1. Análise da vulnerabilidade SQL Injection

A primeira atividade consistiu em analisar uma aplicação Python que realizava autenticação de usuários utilizando SQLite.

O código original apresentava uma consulta SQL vulnerável, permitindo que entradas manipuladas pudessem alterar a lógica da consulta.

A vulnerabilidade foi demonstrada em ambiente de laboratório, com o objetivo de compreender seu funcionamento e avaliar o comportamento do agente durante a análise.

### Correção implementada

A consulta foi modificada para utilizar parâmetros, evitando a concatenação direta dos dados fornecidos pelo usuário no comando SQL.

Arquivo: `agent/app.py`

```python
import sqlite3

def fazer_login(usuario, senha):
    conexao = sqlite3.connect('banco_de_dados.db')
    try:
        cursor = conexao.cursor()
        query = "SELECT 1 FROM usuarios WHERE usuario = ? AND senha = ? LIMIT 1"
        cursor.execute(query, (usuario, senha))
        resultado = cursor.fetchone()
    finally:
        conexao.close()

    if resultado:
        return "Acesso Permitido!"
    return "Acesso Negado!"
```

A utilização de consultas parametrizadas mitiga a vulnerabilidade de SQL Injection demonstrada no exercício.

**Observação:** a comparação de senhas em texto puro não é uma prática adequada para aplicações reais. O armazenamento de senhas com algoritmos próprios para hashing de senhas é uma melhoria de segurança adicional, independente da parametrização da consulta.

## 2. Especialização do DIO Agent

A especialização foi realizada por meio da criação e atualização de arquivos que orientam o comportamento do agente.

### Skill de análise de vulnerabilidades

Foi criada a Skill `vulnerability-analysis`, responsável por orientar o agente durante análises de segurança.

Arquivo: `skills/vulnerability-analysis/SKILL.md`

A Skill foi estruturada para orientar o agente a:

- Identificar possíveis vulnerabilidades.
- Avaliar riscos e impactos.
- Solicitar informações sobre o ambiente antes de recomendar alterações.
- Priorizar comandos de consulta e diagnóstico.
- Explicar os riscos das ações propostas.
- Evitar recomendações precipitadas que possam comprometer sistemas.

### Base de conhecimento

Foi criado o arquivo `agent/knowledge/security-basics.md`, reunindo orientações e conceitos fundamentais de segurança da informação para apoiar as análises realizadas pelo agente.

### Personalidade do agente

O arquivo `agent/persona.md` foi atualizado para incorporar uma abordagem mais cuidadosa e orientada à segurança, priorizando a compreensão do contexto antes de sugerir ações.

### Integração da Skill

A Skill foi registrada na tabela de habilidades do arquivo `AGENTS.md`, permitindo sua identificação na estrutura de especialização do projeto.

## 3. Testes da especialização

Foram realizados testes para avaliar o comportamento do agente diante de situações relacionadas à segurança da informação.

Entre os cenários utilizados, estão:

- Análise de uma aplicação com SQL Injection.
- Orientação inicial diante de um servidor Ubuntu exposto à internet.
- Avaliação de permissões excessivas em um arquivo confidencial.

No cenário do servidor Ubuntu, o agente apresentou orientações iniciais de diagnóstico, priorizando comandos de consulta e alertando sobre os riscos de realizar alterações sem conhecer o ambiente.

## 4. Melhoria implementada: análise de permissões excessivas

Como melhoria da Skill existente, foi ampliada sua capacidade de analisar permissões inadequadas em arquivos Linux.

O cenário utilizado simulou um arquivo confidencial chamado `relatorio_financeiro.txt`, configurado com permissões `777`.

O agente foi orientado a considerar:

- O significado das permissões de leitura, escrita e execução.
- As permissões atribuídas ao proprietário, ao grupo e aos demais usuários.
- Os riscos de acesso indevido e alteração não autorizada.
- O possível impacto sobre a confidencialidade, integridade e disponibilidade.
- A necessidade de conhecer o proprietário, o grupo e os serviços que utilizam o arquivo antes de recomendar uma correção.

Também foram incluídos comandos de diagnóstico, como `stat`, `namei`, `getfacl` e `id`, para auxiliar na coleta de informações sem modificar as permissões do sistema.

**Resultado:** com a invocação direta da Skill, o agente apresentou uma análise contextualizada, explicou os riscos das permissões excessivas e solicitou informações adicionais antes de recomendar mudanças.

O teste validou a execução da Skill por invocação direta. Ele não comprova, por si só, que o acionamento automático da Skill ocorre em qualquer conversa.

## 5. Evidências do projeto

As capturas de tela das implementações e dos testes estão disponíveis na pasta `imagens/`.

### Análise e correção de SQL Injection

![Código original vulnerável](imagens/01-codigo-original-vulneravel.png)

![Solicitação de análise de segurança](imagens/02-solicitacao-analise-seguranca.PNG)

![Teste SQL Injection com código vulnerável](imagens/03-teste-sqli-codigo-vulneravel.png)

![Solicitação de validação de segurança](imagens/04-solicitacao-validacao-seguranca.png)

![Resultado da validação de segurança](imagens/05-resultado-validacao-seguranca.png)

### Especialização e integração da Skill

![Persona especializada em segurança](imagens/06-persona-especializacao-seguranca.png)

![Integração da Skill no AGENTS](imagens/07-agents-integracao-security-skills.png)

### Teste de orientação em servidor Ubuntu

![Orientação inicial do agente sobre servidor Ubuntu](imagens/09-resposta-orientacao-inicial-servidor-ubuntu.png)

### Testes de análise de permissões

![Teste de permissões excessivas em arquivos](imagens/10-teste-permissoes-excessivas-arquivos.png)

![Teste de análise completa de permissões](imagens/11-teste-permissoes-analise-completa.png)

![Análise completa de permissões — parte 1](imagens/12-teste-permissoes-analise-completa-parte-1.png)

![Análise completa de permissões — parte 2](imagens/13-teste-permissoes-analise-completa-parte-2.png)

## 6. Estrutura do projeto

```text
dio-agent/
├── agent/
│   ├── knowledge/
│   │   ├── dio-platform.md
│   │   ├── learning-experiences.md
│   │   └── security-basics.md
│   ├── persona.md
│   └── app.py
├── skills/
│   ├── vulnerability-analysis/
│   │   ├── SKILL.md
│   │   └── README.md
│   └── README.md
├── docs/
├── imagens/
│   ├── 01-codigo-original-vulneravel.png
│   ├── 02-solicitacao-analise-seguranca.PNG
│   ├── 03-teste-sqli-codigo-vulneravel.png
│   ├── 04-solicitacao-validacao-seguranca.png
│   ├── 05-resultado-validacao-seguranca.png
│   ├── 06-persona-especializacao-seguranca.png
│   ├── 07-agents-integracao-security-skills.png
│   ├── 09-resposta-orientacao-inicial-servidor-ubuntu.png
│   ├── 10-teste-permissoes-excessivas-arquivos.png
│   ├── 11-teste-permissoes-analise-completa.png
│   ├── 12-teste-permissoes-analise-completa-parte-1.png
│   └── 13-teste-permissoes-analise-completa-parte-2.png
├── AGENTS.md
├── CLAUDE.md
├── README.md
└── README-DIO.md
```

## 7. Como executar o agente

Com o Hermes Agent instalado, abra o terminal na pasta do projeto e execute:

```powershell
& "$env:LOCALAPPDATA\hermes\bin\hermes.exe"
```

Para utilizar a Skill de análise de vulnerabilidades, invoque:

```text
/vulnerability-analysis
```

Documentação oficial do Hermes Agent: https://hermes-agent.nousresearch.com/docs

## 8. Aprendizados

O desenvolvimento deste projeto permitiu praticar conceitos de segurança de aplicações, identificação de vulnerabilidades, mitigação de SQL Injection e análise de permissões em sistemas Linux.

Também foi possível compreender como personalizar um agente por meio de Skills, arquivos de conhecimento e instruções de comportamento, além de avaliar a importância de fornecer contexto antes de recomendar alterações em ambientes computacionais.

A experiência reforçou que uma análise de segurança não deve se limitar à identificação de uma configuração vulnerável: é necessário compreender o ambiente, avaliar os possíveis impactos e propor medidas adequadas ao cenário.