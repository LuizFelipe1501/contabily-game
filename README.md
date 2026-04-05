# ContaBoard v2 🎲

Jogo de tabuleiro multiplayer de Contabilidade — estilo Monopoly.

## Novidades da versão 2

- ✅ **Dado 3D corrigido** — face exibida = número sorteado (mapeamento preciso)
- ✅ **43 perguntas** — mais questões sobre entidades normativas (CPC, CFC, CVM, IASB, FASB, BACEN, SUSEP, IBRACON, IFAC)
- ✅ **Casas surpresa visíveis** no tabuleiro (⭐ Bônus, ⚠️ Perigo, 🍀 Sorte) com cores distintas
- ✅ **Sistema de salas** — multiplayer online via código de sala (estilo Ludo/Gartic)

## Sistema de Salas (Multiplayer)

### Como funciona
1. Um jogador clica **"Criar Sala"** e compartilha o código de 4 letras
2. Os outros clicam **"Entrar na Sala"** e digitam o código
3. Com 2–4 jogadores, o host clica **"Iniciar Partida"**
4. O jogo sincroniza automaticamente entre os dispositivos

### Configurar Firebase (obrigatório para multiplayer)

O sistema de salas usa o Firebase Realtime Database (plano gratuito).

1. Acesse [console.firebase.google.com](https://console.firebase.google.com)
2. Crie um novo projeto
3. Vá em **Build → Realtime Database → Criar banco de dados**
4. Escolha o modo **teste** (por 30 dias)
5. Copie a URL do banco (ex: `https://SEU-PROJETO-default-rtdb.firebaseio.com`)
6. No `index.html`, substitua a linha:
   ```js
   const FB_URL = 'https://contaboard-game-default-rtdb.firebaseio.com';
   ```
   pela sua URL:
   ```js
   const FB_URL = 'https://SEU-PROJETO-default-rtdb.firebaseio.com';
   ```

> **Sem Firebase configurado**: o modo "Jogar Localmente" funciona sem internet, ideal para usar em sala de aula num único computador/TV.

## Deploy no Vercel

### Opção 1 — Arrastar e soltar (mais fácil)
1. Acesse [vercel.com](https://vercel.com) e faça login
2. Clique em **"Add New Project"**
3. Arraste esta pasta para o campo de upload
4. Clique **Deploy**

### Opção 2 — Via GitHub
1. Suba os arquivos para um repositório GitHub
2. No Vercel, importe o repositório
3. Deploy automático a cada push

## Tipos de casas no tabuleiro

| Ícone | Tipo | Posições | Efeito |
|-------|------|----------|--------|
| ⭐ | Bônus | 4, 13, 22 | Avança casas ou ganha pontos |
| ⚠️ | Perigo | 7, 16, 25 | Retrocede casas ou perde pontos |
| 🍀 | Sorte | 10, 19, 28 | Efeito positivo aleatório |

## Temas das perguntas (43 questões)

**Entidades normativas:** CPC, CFC, CVM, IASB, FASB, BACEN, SUSEP, IBRACON, IFAC, NBC TA, IFAC

**Princípios contábeis:** Competência, Entidade, Continuidade, Regime de Caixa, Depreciação

**Índices:** Liquidez corrente, seca, imediata, geral; ROE, Margem Líquida, EBITDA, Giro do Ativo, Endividamento, Cobertura de Juros

**Demonstrações:** BP, DRE, DFC, DMPL, Notas Explicativas

---
Desenvolvido para fins acadêmicos 📚
