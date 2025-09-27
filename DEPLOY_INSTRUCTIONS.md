# GetMore Restaurant System - Instruções de Deploy

## 📁 Conteúdo do Projeto

Este arquivo ZIP contém um sistema completo de gestão de restaurante com as seguintes funcionalidades:

### ✨ Funcionalidades Implementadas

- **Dashboard**: Visão geral com estatísticas e gráficos
- **Controle de Pedidos**: Sistema Kanban para gerenciar status dos pedidos
- **Clientes**: Gestão completa de clientes
- **Produtos**: Catálogo com gestão de produtos
- **Campanhas**: Sistema de campanhas promocionais
- **Ajustar**: Configurações e integrações (WhatsApp + IA)

### 🔧 Integração WhatsApp

- **QR Code**: Sistema robusto que aceita diferentes formatos de resposta do webhook
- **Interface Melhorada**: Modal com design atrativo e instruções claras
- **Suporte a Múltiplos Formatos**: 
  - JSON estruturado com base64
  - String base64 direta com prefixo data URI
  - String base64 sem prefixo
  - Detecção automática via regex

## 🚀 Como Fazer Deploy

### 1. Extrair Arquivos
```bash
unzip getmore-restaurant-system.zip
cd getmore-restaurant-system
```

### 2. Instalar Dependências
```bash
npm install
```

### 3. Configurar Banco de Dados
```bash
# Configurar DATABASE_URL no ambiente
export DATABASE_URL="sua_string_de_conexao_postgresql"

# Executar migrações (se necessário)
npm run db:push
```

### 4. Configurar Variáveis de Ambiente
Criar arquivo `.env` com:
```env
DATABASE_URL=sua_string_de_conexao_postgresql
NODE_ENV=production
PORT=5000
```

### 5. Build e Deploy
```bash
# Para desenvolvimento
npm run dev

# Para produção
npm run build
npm start
```

## 📋 Tecnologias Utilizadas

- **Frontend**: React + TypeScript + Tailwind CSS + shadcn/ui
- **Backend**: Express.js + TypeScript
- **Banco de Dados**: PostgreSQL + Drizzle ORM
- **Roteamento**: Wouter
- **Estado**: TanStack Query
- **Formulários**: React Hook Form + Zod
- **UI Components**: Radix UI + Lucide Icons

## 🔧 Configurações de Deploy

### Plataformas Recomendadas
- **Vercel**: Suporte nativo para full-stack
- **Railway**: PostgreSQL incluído
- **DigitalOcean App Platform**: Escalável
- **Heroku**: Simples de usar

### Requisitos do Sistema
- Node.js 18+ 
- PostgreSQL 12+
- Porta 5000 disponível

## 📞 Suporte

O sistema está pronto para produção com:
- ✅ Tratamento robusto de erros
- ✅ Interface responsiva
- ✅ Integração WhatsApp funcional
- ✅ Sistema de notificações
- ✅ Gestão completa de estado

---

**Desenvolvido com ❤️ para GetMore Restaurant System**