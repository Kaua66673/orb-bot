# 🤖 Orb Bot

Bot completo para Discord com música, moderação e diversão.

## Comandos

### 🎵 Música
| Comando | Descrição |
|---------|-----------|
| `/play [música]` | Toca uma música do YouTube |
| `/skip` | Pula a música atual |
| `/stop` | Para a música |
| `/pause` | Pausa a música |
| `/resume` | Continua a música |
| `/queue` | Mostra a fila |

### 🔨 Moderação
| Comando | Descrição |
|---------|-----------|
| `/ban [membro] [motivo]` | Bane um membro |
| `/kick [membro] [motivo]` | Expulsa um membro |
| `/mute [membro] [minutos]` | Silencia um membro |
| `/clear [quantidade]` | Apaga mensagens |

### 😄 Diversão
| Comando | Descrição |
|---------|-----------|
| `/coinflip` | Cara ou coroa |
| `/dado [lados]` | Rola um dado |
| `/8ball [pergunta]` | Pergunta ao Orb |
| `/userinfo [membro]` | Info de um membro |
| `/serverinfo` | Info do servidor |

## Como configurar

### 1. Criar o bot no Discord
1. Acessa discord.com/developers/applications
2. Clica em **New Application** → nome: Orb
3. Vai em **Bot** → clica em **Add Bot**
4. Copia o **Token**
5. Em **Privileged Gateway Intents**, ativa:
   - Server Members Intent
   - Message Content Intent

### 2. Convidar o bot
1. Vai em **OAuth2 → URL Generator**
2. Marca: `bot` e `applications.commands`
3. Permissões: Administrator
4. Copia o link e abre no navegador

### 3. Configurar o .env
Cria um arquivo `.env` com:
```
TOKEN=seu_token_aqui
CLIENT_ID=id_do_bot
GUILD_ID=id_do_servidor
```

### 4. Deploy no Railway
1. Sobe o projeto no GitHub
2. Acessa railway.app → New Project → GitHub
3. Adiciona as variáveis de ambiente (TOKEN, CLIENT_ID, GUILD_ID)
4. Deploy automático!

### 5. Registrar os slash commands
```bash
npm install
node deploy-commands.js
```

## Canais necessários no servidor
- `boas-vindas` — mensagem de entrada de membros
- `logs` — registro de ações de moderação
