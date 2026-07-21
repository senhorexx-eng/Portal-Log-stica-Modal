# Guia de Deploy — Portal Logística
### Caminho mais rápido: só GitHub (você já tem) + Railway (grátis, login com GitHub)

Depois de publicado, qualquer pessoa com o link consegue fazer agendamentos, e o
painel do gestor atualiza sozinho a cada 5 segundos — não precisa configurar nada
para "sincronizar": todo mundo acessa o mesmo servidor e o mesmo banco.

---

## Passo 1 — Subir o código para o GitHub

Se você já usa Git no computador:
```bash
cd portal-logistica
git init
git add .
git commit -m "Portal Logística - versão standalone"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/portal-logistica.git
git push -u origin main
```
(Crie o repositório vazio antes em https://github.com/new — não marque "Add README")

Se preferir sem usar terminal: crie o repositório em https://github.com/new,
depois clique em **"uploading an existing file"** e arraste a pasta inteira do
projeto (o navegador aceita arrastar a pasta toda).

## Passo 2 — Criar o site na Railway

1. Acesse https://railway.app → **Login with GitHub** (não precisa cartão para começar)
2. **New Project** → **Deploy from GitHub repo** → escolha o repositório que você acabou de subir
3. A Railway detecta que é um projeto Node e já roda `npm install`, `npm run build` e `npm start` sozinha.

## Passo 3 — Adicionar o banco de dados

1. Ainda dentro do projeto na Railway, clique em **+ New** → **Database** → **Add MySQL**
2. Clique no serviço do **site** (não no banco) → aba **Variables** → **+ New Variable** →
   escolha "Add a Reference" e selecione `MySQL` → `DATABASE_URL`. Isso conecta o site ao banco automaticamente.

## Passo 4 — Guardar as fotos com segurança (Volume)

1. No serviço do **site** → aba **Settings** → seção **Volumes** → **+ New Volume**
2. Mount path: `/data/uploads`

Isso garante que as fotos não se percam quando o site reiniciar ou for atualizado.

## Passo 5 — Configurar as variáveis restantes

No serviço do site → aba **Variables**, adicione:

| Variável | Valor |
|---|---|
| `JWT_SECRET` | uma string aleatória longa — gere em https://randomkeygen.com (use a "CodeIgniter Encryption Keys") |
| `NODE_ENV` | `production` |
| `STORAGE_DIR` | `/data/uploads` |

(`DATABASE_URL` já foi conectado no Passo 3)

## Passo 6 — Criar as tabelas do banco

No serviço do site, procure a opção de terminal na Railway (ícone `>_`), ou
instale a Railway CLI no seu computador (https://docs.railway.com/guides/cli) e rode:
```bash
railway run npm run db:push
```
Isso cria as tabelas `users`, `agendamentos` e `fotos_agendamento`.

## Passo 7 — Gerar o link público

Aba **Settings** → **Networking** → **Generate Domain**. Pronto — esse é o link que
você manda para as transportadoras e para o gestor.

## Passo 8 — Testar

- Login como transportadora e como gestor (credenciais fixas — veja `server/routers.ts`, função `portal.login`)
- Criar um agendamento
- Abrir o link do motorista em outro celular/navegador e ver o agendamento aparecer
- Mudar o status no painel do gestor e confirmar que a outra tela atualiza sozinha em até 5s

---

### Se crescer muito (fotos em grande volume)
O projeto já suporta trocar o armazenamento de disco para S3/Cloudflare R2 sem
mudar código — é só preencher as variáveis `S3_*` comentadas no `.env.example`
que ele passa a usar automaticamente.

### Domínio próprio
Settings → Networking → aponte um CNAME do seu domínio para o domínio gerado pela Railway.
