---
name: veiculo_historico-mcp
description: Skill da REST API do Histórico Veicular Nacional na MCP.AI: 1 endpoint em /api/veiculo_historico. Histórico dos veículos vinculados a um CPF ou CNPJ em âmbito nacional. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Histórico Veicular Nacional — REST API skill

Você tem acesso à **Histórico Veicular Nacional** REST API na MCP.AI.

> Histórico dos veículos vinculados a um CPF ou CNPJ em âmbito nacional. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/veiculo_historico
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/veiculo_historico/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"Cpf":"...","Cnpj":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/veiculo_historico/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `veiculo_historico_consultar`

Histórico dos veículos vinculados a um CPF ou CNPJ em âmbito nacional. _(POST /api/veiculo_historico/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `Cpf` | string | Sim | Parâmetro de consulta "Cpf". |
| `Cnpj` | string | Sim | Parâmetro de consulta "Cnpj". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_veiculo_historico` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
