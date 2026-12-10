---
description: Primeiros passos no Aledro CRM — visão geral das ferramentas disponíveis (WhatsApp, Instagram, LinkedIn, CRM, fluxos, agenda e relatórios) e como autenticar o servidor MCP.
---

# Começando com o Aledro CRM

O Aledro CRM conecta WhatsApp, Instagram, LinkedIn e o CRM Niveo (GoHighLevel) em uma única plataforma de atendimento com automação por IA.

## Autenticação

Este plugin expõe o servidor MCP `aledro-crm`, que usa OAuth 2.0 (PKCE + Dynamic Client Registration). Depois de instalar o plugin, autentique com:

```
claude mcp login aledro-crm
```

Isso abre o navegador para login com e-mail e senha de uma conta Aledro CRM ativa. Depois de autenticado, as ferramentas resolvem automaticamente a empresa (tenant) vinculada à conta usada no login — não é necessário informar nenhum identificador manualmente.

## O que você pode fazer

- Enviar e ler mensagens de WhatsApp, Instagram e LinkedIn.
- Consultar e gerenciar contatos, oportunidades e pipelines no CRM.
- Consultar e editar fluxos de automação, regras e personas de atendimento.
- Consultar agenda, relatórios de uso e histórico de conversas.
