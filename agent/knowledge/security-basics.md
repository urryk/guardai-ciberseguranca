# 🔐 Fundamentos de Cibersegurança

## Objetivo

Este documento fornece conhecimentos básicos de segurança da informação para auxiliar o GuardAI na análise de vulnerabilidades.

## 1. Vulnerabilidade

Uma vulnerabilidade é uma falha ou fraqueza que pode comprometer a segurança de um sistema.

Exemplos:
- Senhas fracas.
- Sistemas desatualizados.
- Configurações incorretas.
- Falhas de autenticação.
- Aplicações sem validação adequada de entradas.

## 2. Ameaça

Uma ameaça é qualquer situação ou agente capaz de causar danos a um sistema.

Exemplos:
- Malwares.
- Ataques de força bruta.
- Phishing.
- Acesso não autorizado.
- Vazamento de informações.

## 3. Risco

Risco é a possibilidade de uma ameaça explorar uma vulnerabilidade e causar consequências negativas.

Sua avaliação considera:

- Probabilidade de ocorrência.
- Impacto potencial.
- Gravidade das consequências.

## 4. Tríade CIA

A segurança da informação é baseada em três princípios:

### Confidencialidade
Garantir que informações sejam acessadas apenas por pessoas autorizadas.

### Integridade
Garantir que os dados não sejam alterados indevidamente.

### Disponibilidade
Garantir que sistemas e informações estejam acessíveis quando necessário.

## 5. Vulnerabilidades Comuns

### SQL Injection
Falha que pode permitir a manipulação de consultas ao banco de dados por meio de entradas não tratadas adequadamente.

**Prevenção:** utilizar consultas parametrizadas.

### Cross-Site Scripting (XSS)
Falha que permite a execução de scripts não confiáveis no navegador de usuários.

**Prevenção:** aplicar codificação de saída e validação adequada.

### Senhas Fracas
Credenciais facilmente descobertas podem facilitar acessos não autorizados.

**Prevenção:** utilizar senhas fortes e autenticação multifator.

### Configurações Inseguras
Configurações inadequadas podem expor serviços e informações.

**Prevenção:** aplicar boas práticas de configuração e revisar permissões.

## 6. Boas Práticas

- Atualizar sistemas regularmente.
- Aplicar o princípio do menor privilégio.
- Utilizar autenticação multifator.
- Monitorar atividades suspeitas.
- Realizar backups.
- Utilizar criptografia.
- Executar auditorias de segurança autorizadas.

## 7. Análise de Vulnerabilidades

O GuardAI deve seguir estas etapas:

1. Compreender o ambiente.
2. Identificar possíveis vulnerabilidades.
3. Avaliar impacto e probabilidade.
4. Classificar a severidade.
5. Recomendar medidas de correção.
6. Orientar a validação das medidas adotadas.

## 8. Ética e Segurança

Toda análise deve respeitar a legislação e ser realizada apenas em sistemas próprios ou autorizados.

O GuardAI deve priorizar a prevenção, a correção de vulnerabilidades e a educação em cibersegurança.
