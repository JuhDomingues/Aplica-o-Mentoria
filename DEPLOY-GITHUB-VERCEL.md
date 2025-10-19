# 🚀 Guia de Deploy - GitHub e Vercel

Este guia explica como fazer o deploy do formulário de aplicação no GitHub e na Vercel.

---

## 📋 Pré-requisitos

- ✅ Conta no [GitHub](https://github.com)
- ✅ Conta na [Vercel](https://vercel.com) (pode usar login do GitHub)
- ✅ Git instalado localmente

---

## 🔷 PARTE 1: Subir para o GitHub

### Passo 1: Criar Repositório no GitHub

1. Acesse [github.com/new](https://github.com/new)
2. Preencha os campos:
   - **Repository name**: `aplicacao-mentoria-next-level` (ou nome de sua preferência)
   - **Description**: `Formulário de aplicação para Mentoria Executiva Next Level`
   - **Visibilidade**: Escolha **Private** ou **Public**
   - ⚠️ **NÃO marque** "Initialize with README" (já temos um README)
3. Clique em **Create repository**

### Passo 2: Conectar seu repositório local ao GitHub

Após criar o repositório, o GitHub mostrará instruções. Execute estes comandos no terminal:

```bash
# Navegue até a pasta do projeto
cd "/Users/admin/Desktop/Aplicação-mentoria"

# Adicione o remote do GitHub (substitua SEU-USUARIO pelo seu username)
git remote add origin https://github.com/SEU-USUARIO/aplicacao-mentoria-next-level.git

# Renomeie a branch para main (opcional, mas recomendado)
git branch -M main

# Faça push para o GitHub
git push -u origin main
```

### Passo 3: Verificar

Acesse seu repositório no GitHub e confirme que todos os arquivos estão lá:
- ✅ aplicacao-mentoria-next-level.html
- ✅ INSTRUCOES-N8N-KOMMO.md
- ✅ README.md
- ✅ .gitignore

---

## 🟢 PARTE 2: Deploy na Vercel

### Método 1: Importar do GitHub (Recomendado)

1. **Acesse a Vercel**
   - Vá para [vercel.com](https://vercel.com)
   - Faça login (recomendo usar "Continue with GitHub")

2. **Importar Projeto**
   - Clique em **"Add New..."** → **"Project"**
   - Você verá seus repositórios do GitHub
   - Encontre `aplicacao-mentoria-next-level`
   - Clique em **"Import"**

3. **Configurar Deploy**
   - **Framework Preset**: Selecione "Other" (é HTML puro)
   - **Root Directory**: Deixe `./` (raiz do projeto)
   - **Build Command**: Deixe vazio
   - **Output Directory**: Deixe vazio
   - Clique em **"Deploy"**

4. **Aguarde o Deploy**
   - A Vercel fará o build e deploy automaticamente
   - Em 30-60 segundos estará pronto! 🎉

5. **Acessar seu Site**
   - A Vercel gerará uma URL como: `https://aplicacao-mentoria-next-level.vercel.app`
   - Você pode clicar em **"Visit"** para ver o site no ar

### Método 2: Deploy via CLI (Alternativo)

Se preferir usar o terminal:

```bash
# Instalar Vercel CLI
npm i -g vercel

# Fazer login
vercel login

# Deploy
cd "/Users/admin/Desktop/Aplicação-mentoria"
vercel

# Seguir as instruções interativas
```

---

## ⚙️ Configurações Importantes na Vercel

### Renomear arquivo para index.html

Para que a Vercel sirva automaticamente o formulário na raiz do domínio, você tem duas opções:

**Opção A: Renomear o arquivo (Mais simples)**

```bash
cd "/Users/admin/Desktop/Aplicação-mentoria"
git mv aplicacao-mentoria-next-level.html index.html
git commit -m "Renomear para index.html para deploy na Vercel"
git push
```

A Vercel detectará a mudança e fará redeploy automaticamente.

**Opção B: Criar arquivo vercel.json (Manter nome atual)**

Crie um arquivo `vercel.json` na raiz do projeto:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/aplicacao-mentoria-next-level.html"
    }
  ]
}
```

Depois faça commit e push:

```bash
git add vercel.json
git commit -m "Adicionar configuração Vercel"
git push
```

### Configurar Domínio Personalizado (Opcional)

1. Na Vercel, acesse seu projeto
2. Vá em **Settings** → **Domains**
3. Clique em **Add**
4. Digite seu domínio (ex: `aplicacao.seusite.com.br`)
5. Siga as instruções para configurar DNS

---

## 🔄 Atualizações Futuras

Sempre que você fizer mudanças no código:

```bash
# Navegue até a pasta
cd "/Users/admin/Desktop/Aplicação-mentoria"

# Veja o que mudou
git status

# Adicione as mudanças
git add .

# Faça commit
git commit -m "Descrição da mudança"

# Envie para o GitHub
git push

# A Vercel fará deploy automaticamente! 🚀
```

---

## 🧪 Testar Antes de Publicar

Sempre teste o formulário após o deploy:

1. ✅ Abra a URL da Vercel
2. ✅ Preencha o formulário com dados de teste
3. ✅ Verifique se os dados chegam no N8N
4. ✅ Confirme que o lead foi criado no Kommo
5. ✅ Teste em mobile (responsividade)

---

## 🔒 Segurança e Boas Práticas

### Proteger Webhook

Se quiser proteger o webhook contra uso não autorizado:

1. **No N8N**: Adicione autenticação ao webhook (Header Auth)
2. **No HTML**: Adicione o header de autenticação no fetch:

```javascript
fetch(webhookURL, {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer SEU-TOKEN-SECRETO'
    },
    body: JSON.stringify(data)
})
```

### Monitorar Uso

Na Vercel, você pode:
- Ver quantas visitas o formulário recebe
- Monitorar performance
- Ver logs de erros

Acesse: **Projeto** → **Analytics**

---

## 🆘 Solução de Problemas

### "404 - Page Not Found" na Vercel

**Solução**: Renomeie o arquivo para `index.html` ou configure `vercel.json`

### Formulário não envia dados

**Verificar**:
1. Console do navegador (F12) → Aba "Console"
2. Verificar se a URL do webhook está correta
3. Testar o webhook diretamente (Postman/Insomnia)
4. Verificar se o workflow do N8N está ativo

### Deploy não atualiza

**Solução**:
1. Verifique se fez commit: `git status`
2. Verifique se fez push: `git push`
3. Na Vercel, vá em **Deployments** e veja o status

---

## 📊 Resumo dos Comandos

```bash
# Setup inicial (já feito)
cd "/Users/admin/Desktop/Aplicação-mentoria"
git init
git add .
git commit -m "Initial commit"

# Conectar ao GitHub
git remote add origin https://github.com/SEU-USUARIO/seu-repo.git
git branch -M main
git push -u origin main

# Atualizações futuras
git add .
git commit -m "Sua mensagem"
git push
```

---

## ✅ Checklist Final

Antes de divulgar o formulário:

- [ ] Repositório criado no GitHub
- [ ] Código enviado para o GitHub
- [ ] Projeto importado na Vercel
- [ ] Deploy concluído com sucesso
- [ ] Formulário acessível pela URL da Vercel
- [ ] Teste de envio realizado
- [ ] Dados chegando no N8N
- [ ] Lead sendo criado no Kommo
- [ ] Layout responsivo funcionando
- [ ] Domínio personalizado configurado (se aplicável)

---

**Parabéns! Seu formulário está no ar! 🎉**

Se precisar de ajuda, verifique a documentação:
- [Vercel Docs](https://vercel.com/docs)
- [GitHub Docs](https://docs.github.com)
