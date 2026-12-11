# Form NPS — Esquina

Formulário NPS estático (0–10 + comentário, token na URL), servido no Coolify.

## Arquitetura

```
Respondente ──token──▶ Form (Coolify, este repo)
        ──POST──▶ n8n (receiver) ──▶ Twenty (Person/Company)
```

- O form **nunca** chama o Twenty direto. Ele só chama os endpoints n8n
  abaixo; o n8n usa a chave do Twenty e o Gemini onde precisa.
- **Adaptação por tenant:** o form resolve o token em
  `GET /webhook/nps-resolve?t=<token>`, que devolve `{companyName,
  personFirstName, contexto, branding}` a partir da Company (campo
  `npsContexto` no Twenty: `clinica` | `academia`, fallback `clinica`).
  O form aplica cores e textos do branding via variáveis CSS — nada de
  identidade fixa no HTML. Novo tenant = novo valor de `npsContexto` +
  entrada no mapa de temas do workflow Resolver.

## Endpoints n8n

Base: `https://n8n.esquinaco.com.br/webhook`

| Método | Endpoint | Uso |
|---|---|---|
| GET | `/nps-resolve?t=<token>` | Valida o token; retorna `{ok, companyName, personFirstName, contexto, branding}`. Nunca devolve IDs. |
| POST | `/nps-responder` `{token, nota 0–10, comentario?}` | Valida o token single-use; sem token válido → erro, nada gravado. |

## Deploy (Coolify, VPS n8n-vps)

App Docker no Coolify (projeto `automacoes`, servidor `localhost`):

- Build: `Dockerfile` simples (nginx serve o `index.html`).
- Domínio: `https://pesquisas.esquinaco.com.br` (proxy Traefik do Coolify,
  DNS CNAME para o túnel Cloudflare, como `painel-nps`).
- Deploy via API do Coolify (token em `~/.coolify-muse-token` na VPS).

## Desenvolvimento

Editar `index.html` e commitar — o Coolify faz deploy do `main`.
