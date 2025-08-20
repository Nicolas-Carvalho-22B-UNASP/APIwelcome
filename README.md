# Sistema de Boas-Vindas

> Sistema simples para envio de emails de boas-vindas personalizados

## 📋 Sobre o Projeto

Sistema web desenvolvido em Node.js que permite enviar emails de boas-vindas personalizados de forma automatizada. Possui interface web intuitiva e API REST para integração.

## 👥 Equipe de Desenvolvimento

- **Frontend**: Marcos e Matheus - Desenvolvimento da interface web (HTML, CSS, JavaScript)
- **Backend**: Nicolas e Ronny - Configuração da API e integração com Resend

## 🚀 Tecnologias Utilizadas

- **Backend**: Node.js, Express.js
- **Envio de Email**: Resend API
- **Frontend**: HTML5, CSS3, JavaScript Vanilla

## 📦 Instalação

### Pré-requisitos
- Node.js (versão 16 ou superior)
- npm
- Conta no [Resend](https://resend.com) para envio de emails

### Passos de Instalação

1. **Clone ou baixe o projeto**
   ```bash
   cd API_EMAIL
   ```

2. **Instale as dependências**
   ```bash
   npm install
   ```

3. **Configure as variáveis de ambiente**
   
   Crie um arquivo `.env` na raiz do projeto:
   ```env
   PORT=3000
   RESEND_API_KEY=sua_chave_do_resend_aqui
   FROM_EMAIL=seu_email@resend.dev
   NODE_ENV=development
   ```

4. **Obtenha sua chave do Resend**
   - Acesse [resend.com](https://resend.com)
   - Crie uma conta gratuita
   - Gere uma API Key no painel
   - Cole a chave no arquivo `.env`

## 🔧 Como Usar

### Executar o Sistema

**Modo desenvolvimento (recomendado):**
```bash
npm run dev
```

**Modo produção:**
```bash
npm start
```

### Acessar o Sistema

1. **Interface Web**: http://localhost:3000
   - Preencha o formulário com nome e email
   - Clique em "Enviar" para receber o email de boas-vindas

2. **API Diretamente**: 
   ```bash
   POST http://localhost:3000/send-welcome
   Content-Type: application/json
   
   {
     "nome": "João Silva",
     "email": "joao@exemplo.com"
   }
   ```

3. **Verificar Status**: http://localhost:3000/api/status

## 📁 Estrutura do Projeto

```
API_EMAIL/
├── server.js              # Servidor principal Express
├── mensagem.js            # Templates de email
├── package.json           # Dependências e scripts
├── .env                   # Configurações (criar manualmente)
├── public/                # Frontend
│   ├── index.html         # Página principal
│   ├── style.css          # Estilos CSS
│   ├── script.js          # JavaScript do frontend
│   └── assets/            # Recursos estáticos
└── README.md              # Este arquivo
```

## 🎯 Funcionalidades

- ✅ Envio de emails personalizados
- ✅ Validação de dados de entrada
- ✅ Interface web responsiva
- ✅ API REST para integração
- ✅ Templates customizáveis
- ✅ Tratamento de erros
- ✅ Logs de acompanhamento

## 🔗 Endpoints da API

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/` | Página principal do sistema |
| `POST` | `/send-welcome` | Enviar email de boas-vindas |
| `GET` | `/api/status` | Verificar status da API |

## ⚙️ Personalização

### Alterar Templates de Email
Edite o arquivo `mensagem.js` para personalizar:
- Assunto do email
- Conteúdo em texto
- Conteúdo em HTML

Use `{{nome}}` onde desejar que o nome do usuário apareça.

### Alterar Porta
Modifique a variável `PORT` no arquivo `.env`.

### Alterar Visual
Customize os estilos editando `public/style.css`.

## 🐛 Solução de Problemas

**Erro "Cannot find module":**
```bash
npm install
```

**Porta já em uso:**
- Altere a `PORT` no `.env` ou finalize o processo existente

**Email não enviado:**
- Verifique se `RESEND_API_KEY` está correto
- Confirme se `FROM_EMAIL` está configurado no Resend

**Servidor não inicia:**
- Verifique se o arquivo `.env` existe
- Confirme se todas as variáveis estão definidas

*Desenvolvido em 2025 - Sistema de Boas-Vindas*
