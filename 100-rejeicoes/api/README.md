# API — 100 Rejeições

API Node.js/Express para o painel 100 Rejeições, com PostgreSQL no Neon e implantação serverless na Vercel.

## Deploy na Vercel

1. Importe `https://github.com/leorbr27/Portfolio` em https://vercel.com/new e configure `100-rejeicoes` como Root Directory.
2. O arquivo `vercel.json` e a pasta `api` estão dentro de `100-rejeicoes`.
3. Em Project Settings → Environment Variables, crie `DATABASE_URL` com a connection string pooled do Neon. Marque Production (e Preview se necessário). Não coloque a URL no GitHub nem no HTML.
4. Faça o deploy. A API ficará em `https://SEU-PROJETO.vercel.app`.

## Configuração do projeto Vercel

- Repositório conectado: `leorbr27/Portfolio`.
- Root Directory: `100-rejeicoes`.
- O front-end público fica em `https://leorbr27.github.io/Portfolio/100-rejeicoes/`.

## Variáveis de ambiente
- `DATABASE_URL`: string de conexão pooled do Neon, configurada como variável de ambiente secreta na Vercel.
- `FRONTEND_ORIGIN`: origem do front-end (padrão `https://leorbr27.github.io`).
- `PORT`: usada somente em execução local.

Não comite `.env` nem compartilhe a senha do banco. Use `.env.example` apenas como modelo.

## Rotas
- `GET /health`
- `GET /prospects`
- `POST /prospects` e `PUT /prospects/:id`
- `PATCH /prospects/:id/status`
- `DELETE /prospects/:id`
- `GET /conversations?prospectId=...` ou todas as conversas
- `POST /conversations`, `PUT /conversations/:id`, `DELETE /conversations/:id`

## Segurança
CORS limita origens de navegador, mas não autentica clientes. Antes de usar dados reais publicamente, adicione autenticação/controle de acesso. Nunca coloque a senha do Neon no front-end.
