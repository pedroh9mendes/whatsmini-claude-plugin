# Whatsmini — Plugin Claude Code

Conecta o Claude Code ao servidor MCP do Whatsmini (WhatsApp, Instagram, LinkedIn e CRM Niveo/GoHighLevel).

## Instalação local (teste)

```
claude --plugin-dir ./claude-plugin
```

## Autenticação

```
claude mcp login whatsmini
```

Abre o navegador para login com e-mail e senha de uma conta Whatsmini ativa (OAuth 2.0 + PKCE).

## Distribuição

Para instalar por nome via marketplace, adicione o repositório como marketplace:

```
claude plugin marketplace add <owner>/<repo>
claude plugin install whatsmini@<marketplace>
```
