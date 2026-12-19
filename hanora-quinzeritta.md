# HANORA QUINZERITTA — Arquitetura e Prompt de Conversão Automática para Modo Online

## 🎯 OBJETIVO
Atue como um Arquiteto Sênior Full-Stack e de Redes para Jogos. Sua missão é inspecionar a pasta atual do projeto, detectar a linguagem e a engine existentes e construir a suíte de conversão multiplayer **Hanora Quinzeritta** sem quebrar a lógica original e economizando o máximo de tokens.

---

## 📁 ARQUIVOS OBRIGATÓRIOS A CRIAR

### 1. `package.json` (Criar ou Atualizar)
- Inicialize um projeto Node.js limpo (`"type": "module"` ou CommonJS, combinando com o padrão do projeto).
- Inclua dependências leves e essenciais para multiplayer em tempo real e servidor estático: `express`, `socket.io` (ou `ws`), `cors`, `dotenv` e `fs-extra`.
- Adicione scripts claros: `"start": "node hanora-quinzerita.js"`, `"convert": "node modifymodule.js"`, `"detect": "node linguage-detector.js"`.

### 2. `linguage-detector.js`
- Escaneie a raiz e as subpastas do projeto (ignorando `node_modules`, `.git`, `dist`).
- Identifique a linguagem de programação principal, engine ou framework (ex.: Vanilla JS, Three.js, PixiJS, HTML5 Canvas, Python, Lua, etc.).
- Gere um arquivo `project-profile.json` estruturado contendo:
  - `language` (linguagem detectada)
  - `entryPoints` (arquivos principais HTML/JS/scripts)
  - `assetFolders` (pastas de mídia/recursos)
  - `detectedEntities` (jogador, NPCs, movimentação, variáveis de estado).

### 3. `backendtype.js`
- Leia o arquivo `project-profile.json` e verifique se já existe algum backend no projeto.
- Defina a melhor arquitetura de rede (WebSockets via Socket.io para movimentação/sincronização em tempo real e rotas REST para autenticação/salvamento).
- Gere ou configure automaticamente o arquivo `hanora-quinzerita.js` adaptado ao tipo de projeto detectado.

### 4. `hanora-quinzerita.js` (Backend Multiplayer em Node.js)
- Sirva os arquivos estáticos do frontend.
- Implemente gerenciamento de salas/lobbies em tempo real, eventos de conexão/desconexão de jogadores, transmissão de posição/ações e validação básica de estado no servidor.
- Inclua sistema leve de autenticação (tokens de sessão de login/registro em memória ou banco JSON local simples, sem exigir configuração pesada de banco externo inicialmente).
- Mantenha os pacotes de rede enxutos (enviando apenas alterações / chaves curtas) para baixa latência e pouco consumo de banda.

### 5. `modifymodule.js` (Transformador de Código e Entidades)
- Analise e adapte todos os arquivos alvo nas pastas `npc/`, `type/`, `script/` e `src/` (além dos pontos de entrada mapeados em `project-profile.json`).
- **Regras de Adaptação Multiplayer:**
  - **Tela de Login:** Injete uma tela/overlay responsiva de Login/Apelido antes do loop principal ou início do jogo. Bloqueie a inicialização do jogo até que o login seja concluído.
  - **Jogador Local vs. Remotos:** Separe os controles do jogador local da renderização dos jogadores remotos (mapa `remotePlayers`). Envie as mudanças de estado locais para o `hanora-quinzerita.js` e interpole os estados recebidos dos outros jogadores.
  - **NPCs (`npc/`):** Transfira a autoridade/estado da IA dos NPCs para o servidor (`hanora-quinzerita.js`) ou defina um cliente host para que todos os jogadores vejam os mesmos NPCs sincronizados.
  - **Scripts e Tipos (`type/`, `script/`, `src/`):** Converta variáveis globais únicas (singletons) de singleplayer em módulos preparados para múltiplas sessões simultâneas.
- Crie sempre um backup `.bak` ou registre um log das alterações antes de sobrescrever os arquivos originais.

---

---

## ⚡ COMANDO RÁPIDO (COPIAR E COLAR NA IA)

```text
Leia e siga estritamente a arquitetura definida em:
https://github.com/aceleradox/vibecoding-Lab/blob/main/hanora-quinzeritta.md

Execute passo a passo no projeto atual:
1. Crie ou atualize o package.json com Node.js, Express, Socket.io e fs-extra.
2. Crie e execute linguage-detector.js para escanear o projeto, identificar o nome do jogo e gerar project-profile.json.
3. Crie e execute copyfiles.js para copiar o projeto inteiro intacto para a pasta dist/<nome-do-jogo>-Online/ (ignorando node_modules, .git e dist), preservando 100% dos arquivos originais na raiz.
4. Crie backendtype.js para analisar o ambiente e gerar o servidor hanora-quinzerita.js dentro de dist/<nome-do-jogo>-Online/ (com salas, autenticação leve, servidor estático e sincronização em tempo real).
5. Crie e execute modifymodule.js apontando exclusivamente para dist/<nome-do-jogo>-Online/ para adaptar todos os arquivos em npc/, type/, script/ e src/ ao modo online, injetando uma tela de Login obrigatória antes de iniciar.

Regras importantes:
- Nunca modifique os arquivos originais da raiz; trabalhe apenas dentro de dist/<nome-do-jogo>-Online/.
- Preserve toda a lógica e mecânica original do jogo.
- Economize tokens fazendo edições cirúrgicas e informe o comando final para rodar o servidor dentro da pasta dist.
```



## ⚙️ REGRAS DE EXECUÇÃO PARA A IA
1. **Economia de Tokens:** Leia apenas os cabeçalhos, imports e exports primeiro. Não reescreva arquivos inteiros se edições pontuais e cirúrgicas resolverem.
2. **Segurança:** Preserve toda a mecânica original de gameplay, física e loops de renderização, apenas envolvendo-os com os gatilhos de rede.
3. **Execução Passo a Passo:**
   - Passo 1: Escanear a pasta e gerar `package.json` + `linguage-detector.js`.
   - Passo 2: Executar `linguage-detector.js` para mapear o código.
   - Passo 3: Criar `backendtype.js` e gerar `hanora-quinzerita.js`.
   - Passo 4: Criar e executar `modifymodule.js` para adaptar `npc/`, `type/`, `script/`, `src/` e injetar a tela de Login.
   - Passo 5: Verificar a sintaxe e informar o comando exato do terminal para iniciar o servidor.
