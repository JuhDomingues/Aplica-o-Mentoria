# Instruções: Conectar Formulário ao Kommo via N8N

## 📋 Passo a Passo

### 1️⃣ Configurar Webhook no N8N

1. Acesse sua conta N8N
2. Crie um novo workflow
3. Adicione o nó **Webhook** como trigger
4. Configure o webhook:
   - **HTTP Method**: POST
   - **Path**: `/aplicacao-mentoria` (ou o nome que preferir)
   - **Response Mode**: When Last Node Finishes
   - **Response Data**: All Entries
5. Copie a URL do webhook gerada (será algo como: `https://seu-n8n.com/webhook/aplicacao-mentoria`)

### 2️⃣ Atualizar URL no Formulário HTML

1. Abra o arquivo `aplicacao-mentoria-next-level.html`
2. Procure pela linha **912** onde está:
   ```javascript
   const webhookURL = 'SUA_URL_WEBHOOK_N8N_AQUI';
   ```
3. Substitua por sua URL do N8N:
   ```javascript
   const webhookURL = 'https://seu-n8n.com/webhook/aplicacao-mentoria';
   ```

### 3️⃣ Configurar Conexão com Kommo no N8N

1. No seu workflow N8N, adicione o nó **Kommo**
2. Configure as credenciais do Kommo:
   - Clique em "Create New Credentials"
   - Preencha:
     - **Subdomain**: seu-subdominio (da URL `seu-subdominio.kommo.com`)
     - **Client ID**: obtido no painel do Kommo
     - **Client Secret**: obtido no painel do Kommo
     - **Redirect URI**: fornecida pelo N8N
3. Autentique a conexão

### 4️⃣ Mapear Campos no N8N

Configure o nó Kommo para criar um lead com os seguintes campos:

#### Campos Básicos do Lead:
```
Nome: {{ $json.nome }}
Email: {{ $json.email }}
Telefone: {{ $json.whatsapp }}
```

#### Campos Customizados (criar no Kommo se necessário):

**📊 Perfil Profissional:**
- `cidade`: {{ $json.cidade }}
- `posicao_atual`: {{ $json.posicao_atual }}
- `tempo_posicao`: {{ $json.tempo_posicao }}
- `salario_atual`: {{ $json.salario_atual }}
- `area`: {{ $json.area }}

**🎯 Objetivos:**
- `cargo_desejado`: {{ $json.cargo_desejado }}
- `salario_ideal`: {{ $json.salario_ideal }}
- `porque_cargo`: {{ $json.porque_cargo }}
- `impacto_promocao`: {{ $json.impacto_promocao }}

**🚧 Bloqueios:**
- `maior_frustracao`: {{ $json.maior_frustracao }}
- `situacoes`: {{ $json.situacoes }} (array)
- `principal_bloqueio`: {{ $json.principal_bloqueio }}
- `conversa_gestor`: {{ $json.conversa_gestor }}

**💡 Mindset:**
- `zona_conforto`: {{ $json.zona_conforto }}
- `prazo_interno`: {{ $json.prazo_interno }}
- `comprometimento`: {{ $json.comprometimento }}

**💰 Investimento:**
- `investimento_anterior`: {{ $json.investimento_anterior }}
- `investimento_justo`: {{ $json.investimento_justo }}
- `condicao_investir`: {{ $json.condicao_investir }}

**🔥 Motivação:**
- `porque_escolhido`: {{ $json.porque_escolhido }}
- `disposto_fazer`: {{ $json.disposto_fazer }}
- `custo_nao_conquistar`: {{ $json.custo_nao_conquistar }}

**📌 Informações Finais:**
- `como_conheceu`: {{ $json.como_conheceu }}
- `flexibilidade`: {{ $json.flexibilidade }}
- `informacoes_adicionais`: {{ $json.informacoes_adicionais }}

### 5️⃣ Adicionar Notas ao Lead (Opcional)

Você pode criar um nó adicional para adicionar uma nota formatada ao lead:

```
📋 NOVA APLICAÇÃO - MENTORIA NEXT LEVEL

👤 CANDIDATO: {{ $json.nome }}
📧 Email: {{ $json.email }}
📱 WhatsApp: {{ $json.whatsapp }}
📍 Localização: {{ $json.cidade }}

━━━━━━━━━━━━━━━━━━━━━━━━
📊 PERFIL ATUAL
━━━━━━━━━━━━━━━━━━━━━━━━
• Posição: {{ $json.posicao_atual }}
• Tempo na posição: {{ $json.tempo_posicao }}
• Salário atual: {{ $json.salario_atual }}
• Área: {{ $json.area }}

━━━━━━━━━━━━━━━━━━━━━━━━
🎯 OBJETIVO
━━━━━━━━━━━━━━━━━━━━━━━━
• Cargo desejado: {{ $json.cargo_desejado }}
• Salário ideal: {{ $json.salario_ideal }}
• Prazo: {{ $json.prazo_interno }}

💭 Por quê quer este cargo:
{{ $json.porque_cargo }}

🎯 Impacto esperado:
{{ $json.impacto_promocao }}

━━━━━━━━━━━━━━━━━━━━━━━━
🚧 BLOQUEIOS
━━━━━━━━━━━━━━━━━━━━━━━━
• Principal bloqueio: {{ $json.principal_bloqueio }}
• Última conversa com gestor: {{ $json.conversa_gestor }}

😤 Maior frustração:
{{ $json.maior_frustracao }}

━━━━━━━━━━━━━━━━━━━━━━━━
💡 MINDSET
━━━━━━━━━━━━━━━━━━━━━━━━
• Sair da zona de conforto: {{ $json.zona_conforto }}
• Comprometimento: {{ $json.comprometimento }}

━━━━━━━━━━━━━━━━━━━━━━━━
💰 INVESTIMENTO
━━━━━━━━━━━━━━━━━━━━━━━━
• Investimento anterior: {{ $json.investimento_anterior }}
• Considera justo: {{ $json.investimento_justo }}
• Condição atual: {{ $json.condicao_investir }}

━━━━━━━━━━━━━━━━━━━━━━━━
🔥 AUTO-QUALIFICAÇÃO
━━━━━━━━━━━━━━━━━━━━━━━━
Por que deveria ser escolhido:
{{ $json.porque_escolhido }}

Disposto a fazer:
{{ $json.disposto_fazer }}

Custo de não conquistar:
{{ $json.custo_nao_conquistar }}

━━━━━━━━━━━━━━━━━━━━━━━━
📌 INFORMAÇÕES ADICIONAIS
━━━━━━━━━━━━━━━━━━━━━━━━
• Origem: {{ $json.como_conheceu }}
• Flexibilidade: {{ $json.flexibilidade }}

{{ $json.informacoes_adicionais }}
```

### 6️⃣ Testar a Integração

1. Salve e ative o workflow no N8N
2. Preencha o formulário HTML com dados de teste
3. Clique em "Enviar Minha Aplicação"
4. Verifique:
   - ✅ Se apareceu mensagem de sucesso
   - ✅ Se o lead foi criado no Kommo
   - ✅ Se todos os campos foram preenchidos corretamente

### 7️⃣ Adicionar Automações Extras (Opcional)

No N8N você pode adicionar:

- 📧 **Email de confirmação** para o candidato
- 💬 **Mensagem no WhatsApp** via WhatsApp Business API
- 📊 **Google Sheets** para backup dos dados
- 🔔 **Notificação no Slack/Telegram** quando chegar nova aplicação
- 🏷️ **Tags automáticas** no Kommo baseadas nas respostas
- 📈 **Pontuação de qualificação** automática

---

## 🔧 Campos que Você Receberá do Formulário

O formulário envia um JSON com esta estrutura:

```json
{
  "nome": "João Silva",
  "email": "joao@example.com",
  "whatsapp": "(11) 99999-9999",
  "cidade": "São Paulo/SP",
  "posicao_atual": "coordenador",
  "tempo_posicao": "1_2",
  "salario_atual": "7_10",
  "area": "comercial",
  "cargo_desejado": "Gerente Regional de Vendas",
  "salario_ideal": "15_20",
  "porque_cargo": "Texto longo...",
  "impacto_promocao": "Texto longo...",
  "maior_frustracao": "Texto longo...",
  "situacoes": ["promovidos_antes", "ignorado_reunioes"],
  "principal_bloqueio": "visibilidade",
  "conversa_gestor": "6_meses",
  "zona_conforto": "9_10",
  "prazo_interno": "6_meses",
  "comprometimento": "principal",
  "investimento_anterior": "1k_5k",
  "investimento_justo": "7k_12k",
  "condicao_investir": "parcelar",
  "porque_escolhido": "Texto longo...",
  "disposto_fazer": "Texto longo...",
  "custo_nao_conquistar": "Texto longo...",
  "como_conheceu": "instagram",
  "flexibilidade": "total",
  "informacoes_adicionais": "Texto opcional..."
}
```

---

## ❓ Dúvidas Comuns

**Q: O formulário não está enviando**
- Verifique se a URL do webhook está correta
- Verifique se o workflow está ATIVO no N8N
- Abra o Console do navegador (F12) para ver erros

**Q: O lead está sendo criado mas os campos estão vazios**
- Verifique o mapeamento de campos no N8N
- Confirme que os campos customizados existem no Kommo
- Use o mesmo nome de campo (API name) no Kommo

**Q: Erro de CORS**
- Configure o CORS no seu N8N
- Ou use um proxy/backend intermediário

---

## 📞 Próximos Passos

1. Configure o webhook no N8N
2. Substitua a URL no formulário HTML
3. Crie os campos customizados no Kommo
4. Mapeie os campos no N8N
5. Teste com dados de exemplo
6. Coloque em produção!

Boa sorte com sua mentoria! 🚀
