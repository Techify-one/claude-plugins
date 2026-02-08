---
name: coolify-deploy
description: Deploy de servicos no Coolify via API. Use quando precisar criar, gerenciar ou fazer troubleshooting de servicos e aplicacoes no Coolify.
allowed-tools: Bash(curl *), Bash(jq *), Bash(sleep *), Bash(source *), Read
---

# Coolify API - Guia para Deploy de Servicos

## Regras Obrigatorias Antes de Entregar

1. **SEMPRE testar a URL com curl antes de entregar** - Nao entregue uma URL sem confirmar que esta funcionando:
   ```bash
   curl -s -o /dev/null -w "%{http_code}" --max-time 15 "https://app.dominio.com"
   # Deve retornar 200
   ```

2. **Usar dominio amigavel e SEM porta** - Nunca entregue URLs com porta (ex: `:5678`). Use subdominios limpos como `https://n8n.dominio.com`.

3. **Se houver problemas, verificar os logs** - Use o endpoint de deployments para diagnosticar:
   ```bash
   curl -s "$COOLIFY_URL/api/v1/deployments/{deployment_uuid}" \
     -H "Authorization: Bearer $COOLIFY_API_KEY"
   ```

---

## Configuracao

As credenciais estao no arquivo `.env`:
- `COOLIFY_URL` - URL base do Coolify
- `COOLIFY_API_KEY` - Token de autenticacao da API

## Autenticacao

Todas as requisicoes devem incluir os headers:
```bash
-H "Authorization: Bearer $COOLIFY_API_KEY"
-H "Accept: application/json"
-H "Content-Type: application/json"
```

---

## Passo a Passo para Subir um Novo Servico

### 1. Verificar Conexao com a API

**Endpoint:** `GET /api/v1/version`

```bash
curl -s -X GET "$COOLIFY_URL/api/v1/version" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json"
```

**Resposta esperada:** Versao do Coolify (ex: `4.0.0-beta.462`)

---

### 2. Listar Servidores Disponiveis

**Endpoint:** `GET /api/v1/servers`

```bash
curl -s -X GET "$COOLIFY_URL/api/v1/servers" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json"
```

**Objetivo:** Obter o `uuid` do servidor onde o servico sera deployado.

**Campos importantes na resposta:**
- `uuid` - UUID do servidor (necessario para criar servicos)
- `name` - Nome do servidor
- `is_reachable` - Se o servidor esta acessivel
- `is_usable` - Se o servidor esta utilizavel

---

### 3. Criar um Novo Projeto (Opcional)

**Endpoint:** `POST /api/v1/projects`

```bash
curl -s -X POST "$COOLIFY_URL/api/v1/projects" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Nome do Projeto",
    "description": "Descricao do projeto"
  }'
```

**Resposta:**
```json
{
  "uuid": "pow88kw0gk80ooko8skgg0os"
}
```

**Guardar:** O `uuid` retornado sera usado para criar servicos.

---

### 4. Verificar Environment do Projeto

**Endpoint:** `GET /api/v1/projects/{project_uuid}`

```bash
curl -s -X GET "$COOLIFY_URL/api/v1/projects/{project_uuid}" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json"
```

**Objetivo:** Confirmar o nome do environment (geralmente `production`).

---

### 5. Criar o Servico (One-Click)

**Endpoint:** `POST /api/v1/services`

```bash
curl -s -X POST "$COOLIFY_URL/api/v1/services" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "uptime-kuma",
    "name": "Nome do Servico",
    "description": "Descricao do servico",
    "project_uuid": "UUID_DO_PROJETO",
    "server_uuid": "UUID_DO_SERVIDOR",
    "environment_name": "production",
    "urls": [{"name": "uptime-kuma", "url": "https://uptime.seu-dominio.com"}],
    "force_domain_override": true,
    "instant_deploy": true
  }'
```

**Parametros:**
| Parametro | Obrigatorio | Descricao |
|-----------|-------------|-----------|
| `type` | Sim | Tipo do servico (ex: `uptime-kuma`, `postgres`, `redis`) |
| `name` | Sim | Nome do servico |
| `description` | Nao | Descricao do servico |
| `project_uuid` | Sim | UUID do projeto |
| `server_uuid` | Sim | UUID do servidor |
| `environment_name` | Sim | Nome do environment (`production`) |
| `urls` | Nao | Array de `{name, url}` para dominios customizados |
| `force_domain_override` | Nao | `true` para forcar o dominio customizado |
| `instant_deploy` | Nao | `true` para iniciar automaticamente |

**IMPORTANTE:** O `name` dentro de `urls` deve corresponder ao nome da aplicacao no servico (ex: `uptime-kuma`, `n8n`). A `url` deve ser completa com `https://` e SEM porta.

---

### 6. Verificar Status do Servico

**Endpoint:** `GET /api/v1/services/{service_uuid}`

```bash
curl -s -X GET "$COOLIFY_URL/api/v1/services/{service_uuid}" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json"
```

**Status possiveis:**
- `starting:unhealthy` - Iniciando (aguarde)
- `running:healthy` - Rodando e saudavel
- `exited` - Parado
- `running:unhealthy` - Rodando mas com problemas

---

### 7. Iniciar/Parar/Reiniciar Servico

**Iniciar:** `POST /api/v1/services/{service_uuid}/start`
**Parar:** `POST /api/v1/services/{service_uuid}/stop`
**Reiniciar:** `POST /api/v1/services/{service_uuid}/restart`

```bash
curl -s -X POST "$COOLIFY_URL/api/v1/services/{service_uuid}/start" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json"
```

---

## Endpoints de Consulta Uteis

| Endpoint | Metodo | Descricao |
|----------|--------|-----------|
| `/api/v1/version` | GET | Versao do Coolify |
| `/api/v1/teams` | GET | Listar times |
| `/api/v1/servers` | GET | Listar servidores |
| `/api/v1/projects` | GET | Listar projetos |
| `/api/v1/services` | GET | Listar todos os servicos |
| `/api/v1/applications` | GET | Listar aplicacoes |
| `/api/v1/applications/{uuid}` | GET | Detalhes da aplicacao |
| `/api/v1/applications/{uuid}/logs` | GET | Logs da aplicacao (se running) |
| `/api/v1/applications/dockerimage` | POST | Criar aplicacao Docker com dominio customizado |
| `/api/v1/databases` | GET | Listar databases |
| `/api/v1/projects/{uuid}` | GET | Detalhes do projeto |
| `/api/v1/services/{uuid}` | GET | Detalhes do servico |
| `/api/v1/services/{uuid}/envs` | GET | Variaveis de ambiente do servico |
| `/api/v1/deployments/{uuid}` | GET | Logs e status do deployment |

---

## Dicas e Boas Praticas

### O que fazer

1. **Sempre verificar a conexao primeiro** - Use `/api/v1/version` para garantir que a API esta acessivel.
2. **Obter UUIDs antes de criar servicos** - Liste servidores e projetos para obter os UUIDs necessarios.
3. **Usar aplicacao dockerimage para dominio customizado** - Servicos one-click nao permitem alterar dominio.
4. **Aguardar o servico inicializar** - O status passa por `starting:unhealthy` antes de `running:healthy`. Aguarde 30-60 segundos.
5. **Verificar o environment** - Novos projetos criam automaticamente um environment `production`.
6. **Guardar os UUIDs retornados** - Serao necessarios para operacoes futuras.
7. **SEMPRE testar a URL com curl antes de entregar** - Confirme HTTP 200.
8. **Verificar logs se houver problemas** - Use `/api/v1/deployments/{uuid}` para diagnostico.

### O que NAO fazer

1. **NAO entregar URL sem testar com curl** - Sempre confirme HTTP 200 antes de entregar ao usuario.
2. **NAO entregar URLs com porta** - Use aplicacao dockerimage para ter dominios limpos como `https://app.dominio.com`.
3. **NAO esquecer `urls` e `force_domain_override`** - Use esses parametros na criacao do servico para dominio customizado.
4. **NAO tentar buscar `destination_uuid`** - O endpoint `/api/v1/destinations` nao existe. O Coolify resolve automaticamente.
5. **NAO usar endpoints inexistentes** - Alguns endpoints da documentacao podem nao estar disponiveis. Teste antes.
6. **NAO assumir que o servico esta pronto imediatamente** - Sempre verifique o status apos criar.
7. **NAO esquecer o header `Content-Type: application/json`** - Requisicoes POST/PUT precisam desse header.
8. **NAO criar projetos desnecessarios** - Verifique se ja existe um projeto adequado antes de criar um novo.
9. **NAO ignorar status `exited`** - Se um servico aparecer como `exited` apos criacao, use o endpoint `/start` para inicia-lo.

---

## Dominio Customizado em Servicos One-Click

**E possivel definir dominio customizado na criacao** usando os parametros `urls` e `force_domain_override`:

```bash
curl -s -X POST "$COOLIFY_URL/api/v1/services" \
  -d '{
    "type": "uptime-kuma",
    "urls": [{"name": "uptime-kuma", "url": "https://uptime.seu-dominio.com"}],
    "force_domain_override": true,
    ...
  }'
```

**Observacoes:**
- O `name` em `urls` deve corresponder ao nome da aplicacao no servico (ex: `uptime-kuma`, `n8n`)
- A `url` deve ser completa com `https://` e SEM porta
- **Nao e possivel alterar o FQDN via API apos a criacao** - apenas na criacao

**Alternativa:** Se precisar de mais controle, use **aplicacao Docker Image**.

### Criar Aplicacao com Dominio Customizado

**Endpoint:** `POST /api/v1/applications/dockerimage`

```bash
curl -s -X POST "$COOLIFY_URL/api/v1/applications/dockerimage" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "project_uuid": "UUID_DO_PROJETO",
    "server_uuid": "UUID_DO_SERVIDOR",
    "environment_name": "production",
    "docker_registry_image_name": "n8nio/n8n",
    "docker_registry_image_tag": "latest",
    "name": "n8n",
    "description": "n8n workflow automation",
    "domains": "https://n8n.seu-dominio.com",
    "ports_exposes": "5678",
    "instant_deploy": false
  }'
```

**Parametros importantes:**
| Parametro | Descricao |
|-----------|-----------|
| `docker_registry_image_name` | Imagem Docker (ex: `n8nio/n8n`, `postgres`) |
| `docker_registry_image_tag` | Tag da imagem (ex: `latest`, `2.6.3`) |
| `domains` | URL completa com https e SEM porta |
| `ports_exposes` | Porta interna do container |

**Apos criar, iniciar o deploy:**
```bash
curl -s -X POST "$COOLIFY_URL/api/v1/applications/{app_uuid}/start" \
  -H "Authorization: Bearer $COOLIFY_API_KEY"
```

---

## Tipos de Servicos Disponiveis (One-Click)

Alguns tipos comuns:
- `uptime-kuma` - Monitoramento de uptime
- `postgres` - PostgreSQL
- `mysql` - MySQL
- `redis` - Redis
- `mongodb` - MongoDB
- `minio` - MinIO (S3 compatible)
- `n8n` - Automacao
- `gitea` - Git server
- `ghost` - Blog
- `wordpress` - WordPress

Para lista completa, consulte a documentacao do Coolify.

---

## Troubleshooting

| Problema | Solucao |
|----------|---------|
| `401 Unauthorized` | Verificar se o token esta correto |
| `404 Not found` | Endpoint nao existe ou UUID invalido |
| Servico nao inicia | Usar endpoint `/start` manualmente |
| Status `unhealthy` persistente | Verificar logs no painel do Coolify |
| `destination_uuid` requerido | Ignorar - nao e necessario na pratica |
| URL com porta nao funciona | Criar como aplicacao dockerimage com dominio sem porta |
| Status `exited:unhealthy` | Verificar logs do deployment e usar `/restart` |
| Status `running:unknown` | Aguardar healthcheck completar (normal) |
| Precisa alterar dominio de servico | Deletar e recriar como aplicacao dockerimage |
| `Application is not running` ao buscar logs | Container parou - verificar deployment logs |

### Verificar Logs de Problemas

```bash
# 1. Obter UUID do deployment da resposta do /start ou /restart
# 2. Consultar logs do deployment
curl -s "$COOLIFY_URL/api/v1/deployments/{deployment_uuid}" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json"
```

---

## Referencias

- [Documentacao Oficial da API](https://coolify.io/docs/api-reference/api/)
- [Autorizacao](https://coolify.io/docs/api-reference/authorization)
