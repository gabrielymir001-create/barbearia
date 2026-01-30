# Deploy no Netlify - Mineiro Baber's

## Passo 1: Inicializar Git e Fazer Push para GitHub

O projeto já está configurado. Siga os passos:

```bash
# Inicializar repositório Git
git init

# Adicionar todos os arquivos
git add .

# Fazer o primeiro commit
git commit -m "Initial commit - Mineiro Baber's"

# Criar um repositório no GitHub (faça isso manualmente em github.com)
# Depois conecte e faça push:
git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
git branch -M main
git push -u origin main
```

## Passo 2: Deploy no Netlify

1. Acesse [netlify.com](https://netlify.com) e faça login
2. Clique em "Add new site" → "Import an existing project"
3. Escolha "GitHub" e autorize o acesso
4. Selecione o repositório que você criou
5. As configurações de build já estão no `netlify.toml`, mas confirme:
   - **Build command**: `npx vite build`
   - **Publish directory**: `dist`

## Passo 3: Configurar Variáveis de Ambiente

No painel do Netlify, vá em **Site settings** → **Environment variables** e adicione:

### Variáveis Obrigatórias:

```
VITE_SUPABASE_URL=https://ksxdnkigrqtdqbicifjl.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImtzeGRua2lncnF0ZHFiaWNpZmpsIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjU0MDI3MjAsImV4cCI6MjA4MDk3ODcyMH0.WJPcjJmL2_68yf671zp1ip2fYvVlhfocU0LvYT6azRM
```

### Variáveis Opcionais (para Stripe):

```
VITE_STRIPE_PUBLISHABLE_KEY=sb_publishable_IYsJMi6_kOGpdrb5iEPR2A_pyza6qU3
STRIPE_SECRET_KEY=sb_secret_NhULHNnqlicrXcF6bduzDw_vwrVYQsw
```

## Passo 4: Deploy

1. Clique em "Deploy site"
2. Aguarde o build completar (2-3 minutos)
3. Seu site estará disponível em: `https://seu-site.netlify.app`

## Passo 5: Configurar Domínio Customizado (Opcional)

1. Vá em **Domain settings**
2. Clique em "Add custom domain"
3. Siga as instruções para configurar seu domínio

## Atualizações Futuras

Sempre que você fizer alterações no código:

```bash
git add .
git commit -m "Descrição das alterações"
git push
```

O Netlify fará o deploy automaticamente!

## Troubleshooting

Se houver erros no deploy:
1. Verifique se todas as variáveis de ambiente estão corretas
2. Confirme que o build funciona localmente: `npm run build`
3. Verifique os logs de deploy no painel do Netlify
