# Aplicação - Mentoria Next Level

Formulário de aplicação para a Mentoria Executiva Next Level com Juliano Bianchesi.

## 📋 Sobre

Este é um formulário de candidatura completo e profissional para seleção de mentorados para programas executivos. O formulário foi desenvolvido para:

- ✅ Qualificar candidatos de forma eficiente
- ✅ Coletar informações detalhadas sobre perfil, objetivos e motivação
- ✅ Integrar automaticamente com Kommo CRM via N8N
- ✅ Proporcionar uma experiência profissional aos candidatos

## 🚀 Tecnologias

- HTML5
- CSS3 (Design responsivo)
- JavaScript vanilla
- Integração com webhook N8N
- Deploy na Vercel

## 📁 Estrutura do Projeto

```
.
├── aplicacao-mentoria-next-level.html  # Formulário principal
├── INSTRUCOES-N8N-KOMMO.md            # Instruções de integração
└── README.md                           # Este arquivo
```

## 🎯 Funcionalidades

- Formulário multi-seção com validação em tempo real
- Barra de progresso visual
- Contadores de caracteres para respostas longas
- Validação de campos obrigatórios
- Envio automático para N8N/Kommo
- Design responsivo (mobile-friendly)
- Feedback visual ao usuário

## 🔗 Deploy

### Vercel

1. Faça push do código para o GitHub
2. Acesse [vercel.com](https://vercel.com)
3. Importe o repositório
4. A Vercel detectará automaticamente o HTML
5. Deploy automático!

## 🛠️ Configuração

### Webhook N8N

A URL do webhook está configurada no arquivo `aplicacao-mentoria-next-level.html` na linha 912:

```javascript
const webhookURL = 'https://api.layermarketing.com.br/webhook/480e196d-63bc-4d21-a668-09bfefe22e36';
```

Para alterar, edite esta linha com sua URL do N8N.

### Integração com Kommo

Consulte o arquivo `INSTRUCOES-N8N-KOMMO.md` para instruções detalhadas sobre como configurar a integração completa com o Kommo CRM.

## 📊 Campos do Formulário

O formulário coleta:

1. **Perfil Profissional**: Cargo atual, salário, área de atuação
2. **Objetivos**: Cargo desejado, metas salariais, motivação
3. **Bloqueios**: Frustrações e obstáculos percebidos
4. **Mindset**: Nível de comprometimento e disposição
5. **Investimento**: Capacidade e histórico de investimento
6. **Motivação**: Auto-qualificação do candidato
7. **Informações Finais**: Origem e disponibilidade

## 📝 Licença

Este projeto é propriedade de Layer Marketing / Juliano Bianchesi.

## 👤 Autor

**Juliano Bianchesi**
- Mentoria Executiva Next Level
- 18+ anos de experiência em desenvolvimento executivo
- 340+ carreiras transformadas

---

**Desenvolvido para qualificação e seleção de mentorados de alto nível.**
