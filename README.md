# Aledro CRM — Plugin Claude Code

Conecta o Claude Code ao servidor MCP do Aledro CRM (atendimento multicanal via mensageria instantânea, Instagram, LinkedIn e CRM Niveo/GoHighLevel).

## Instalação local (teste)

```
claude --plugin-dir ./claude-plugin
```

## Autenticação

```
claude mcp login aledro-crm
```

Abre o navegador para login com e-mail e senha de uma conta Aledro CRM ativa (OAuth 2.0 + PKCE).

## Distribuição

Para instalar por nome via marketplace, adicione o repositório como marketplace:

```
claude plugin marketplace add <owner>/<repo>
claude plugin install aledro-crm@<marketplace>
```
