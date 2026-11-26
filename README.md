# 💎 Sistema de Assinaturas e Códigos de Ativação

Sistema simples e elegante de validação de códigos de ativação com integração ao Supabase, desenvolvido para gerenciar planos de assinatura com testes grátis e códigos promocionais.

---

## ✨ Funcionalidades

- 📦 **Planos Mensal e Anual** — exibição clara de valores e economia
- 🎟️ **Códigos de ativação** — formato seguro com validação por hash
- ⏳ **Validade configurável** — códigos com data de expiração
- 🔒 **Uso único** — cada código pode ser utilizado apenas uma vez
- 📱 **Interface responsiva** — design moderno e intuitivo
- 🔗 **Integração com Supabase** — banco de dados e funções em tempo real

---

## 🛠️ Tecnologias

- **HTML5** — Estrutura da aplicação
- **JavaScript (Vanilla)** — Lógica e integração com API
- **Supabase** — Backend, banco de dados PostgreSQL e funções

---

## ⚙️ Configuração

### 1. Pré-requisitos
- Conta no [Supabase](https://supabase.com/)
- Editor de código (VS Code recomendado)

### 2. Configurar Variáveis
Edite as configurações no início do arquivo HTML:

```javascript
// ==============================================
// CONFIGURAÇÃO DO SUPABASE
// ==============================================
var SUPABASE_URL = 'https://seu-projeto.supabase.co';
var SUPABASE_ANON = 'sb_publishable_sua-chave-aqui';

// ==============================================
// CONFIGURAÇÃO COMERCIAL
// ==============================================
var TRIAL_DAYS = 7;                    // Dias de teste grátis
var VENDEDOR_WA = '5511999999999';     // Seu WhatsApp
