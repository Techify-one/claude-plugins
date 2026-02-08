# Techify Claude Plugins

Marketplace de plugins para Claude Code mantido pela Techify.

## Plugins Disponiveis

| Plugin | Descricao | Versao |
|--------|-----------|--------|
| [coolify-deploy](plugins/coolify-deploy/) | Deploy de servicos no Coolify via API | 1.0.0 |

## Como Usar

### Adicionar o marketplace

```bash
/plugin marketplace add Techify-one/claude-plugins
```

### Instalar um plugin

```bash
/plugin install coolify-deploy@techify-claude-plugins
```

### Usar a skill

Apos instalar, invoque com:

```
/coolify-deploy
```

Ou com argumentos:

```
/coolify-deploy "Deploy n8n com dominio customizado"
```

## Estrutura do Repositorio

```
claude-plugins/
├── marketplace.json              # Catalogo de plugins
├── README.md
└── plugins/
    └── coolify-deploy/           # Plugin: Coolify Deploy
        ├── plugin.json           # Metadados
        └── skills/
            └── coolify-deploy/
                └── SKILL.md      # Instrucoes da skill
```

## Contribuindo

Para adicionar um novo plugin:

1. Crie uma pasta em `plugins/nome-do-plugin/`
2. Adicione `plugin.json` com os metadados
3. Crie `skills/nome-da-skill/SKILL.md` com as instrucoes
4. Atualize `marketplace.json` com a entrada do novo plugin
5. Abra um Pull Request

## Licenca

MIT
