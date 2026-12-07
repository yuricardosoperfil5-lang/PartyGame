# Party Rush

Minigames 3D multiplayer para jogar com os amigos no celular. Entre na sala, compartilhe o código e bora!

![Party Rush](https://img.shields.io/badge/Party-Rush-7ccbff) ![Node](https://img.shields.io/badge/Node-%3E%3D18-339933) ![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8.4-010101)

## Sobre

Party Rush é um jogo de festa multiplayer em tempo real feito com **Socket.IO** e **WebGL** (three.js). Um jogador cria a sala, compartilha o código de 4 letras e os amigos entram pelo celular. Vários minigames 3D, sistema de rodadas e campeão no final.

## Estrutura do projeto

```
PartyGame/
├── client/
│   └── index.html          # Cliente single-file (HTML + CSS + JS + assets embutidos)
├── server/
│   └── party-rush-server.js  # Servidor Socket.IO (rooms, matchmaking, minigames)
├── package.json
└── README.md
```

O servidor também serve o `client/index.html` automaticamente — basta hospedar o servidor em um lugar público e todos jogam pelo navegador.

## Rodando localmente

Pré-requisitos: **Node.js 18+** (https://nodejs.org).

```bash
git clone https://github.com/yuricardosoperfil5-lang/PartyGame.git
cd PartyGame
npm install
npm start
```

Abra **http://localhost:3000** no navegador (você e quem estiver na mesma rede Wi-Fi também consegue acessar via seu IP local).

> Gire o celular para a horizontal para jogar.

## Jogando com amigos online

Para jogar com amigos fora da sua rede, você precisa **hospedar o servidor** em um serviço público. O GitHub Pages **não funciona** porque ele só serve arquivos estáticos — o Party Rush precisa de um servidor Node.js rodando em tempo real.

### Opção recomendada: Render (gratuito)

1. Faça push deste repositório para o GitHub.
2. Acesse https://render.com e crie uma conta (pode ser com GitHub).
3. **New + → Web Service → Conecte seu repositório `PartyGame`**.
4. Configure:
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: Free
5. Clique em **Create Web Service**.
6. Em ~1 min você recebe uma URL pública tipo `https://party-rush-xxxx.onrender.com`.
7. Compartilhe essa URL com seus amigos. Eles abrem no celular, criam uma sala, mandam o código e jogam.

> No plano free do Render, o serviço "dorme" depois de 15 min sem uso e demora ~30s para acordar na primeira requisição. Para uso com amigos esporádico isso é perfeito.

### Outras opções

- **Railway** (https://railway.app): tem trial gratuito, deploy mais rápido.
- **Fly.io** (https://fly.io): gratuita para apps pequenos.
- **Glitch** (https://glitch.com): gratuito, ideal para protótipos.

## Como jogar

1. Um jogador clica em **JOGAR**, digita o apelido e escolhe **Criar sala**.
2. Vão aparecer 4 letras (ex: `ABCD`) — esse é o código da sala.
3. Os amigos abrem a mesma URL, digitam o apelido e o código, e clicam em **Entrar**.
4. O anfitrião escolhe o minigame, número de rodadas e clica em **Iniciar**.
5. Minigames disponíveis:
   - **Corrida nas Alturas** — pule plataformas até o topo
   - **Chão Escorregadio** — arena de gelo, derrube os outros
   - **Caça aos Cristais** — pegue mais cristais que os outros
   - **Plataformas Instáveis** — plataformas que caem ao pisar
   - E mais...
6. No fim das rodadas, o campeão é coroado.

## Configurações opcionais (variáveis de ambiente)

| Variável | Default | Descrição |
|---|---|---|
| `PORT` | `3000` | Porta do servidor |
| `CLIENT_ORIGIN` | `*` | Origens permitidas via CORS (separe por vírgula) |
| `CLIENT_DIR` | `../client` | Diretório do cliente |
| `PR_TIME_SCALE` | `1` | Multiplicador da duração dos minigames |
| `ALLOW_SOLO` | (off) | Permitir iniciar partida sozinho |

## Créditos

- Assets 3D: [Kenney](https://kenney.nl), [KayKit](https://kaylousberg.itch.io), [Quaternius](https://quaternius.com) (CC0)
- Engine: Socket.IO v4.8.4 (MIT)
- Construído com 💙 para a festa

## Licença

MIT — faça o que quiser.
