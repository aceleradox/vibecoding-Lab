# 🚀 Vibecoding Kit — Arquitetura e Diretrizes de Projeto

Este documento serve como guia mestre e prompt de contexto para desenvolvimento assistido por IA (**Vibecoding**). Ao iniciar ou continuar o desenvolvimento deste projeto, a IA deve criar, manter e utilizar rigorosamente os módulos e fluxos descritos abaixo.

---

## 🧠 1. Núcleo de Inteligência, Memória e Economia de Tokens

* **`MCP.js`**
  * **Função:** Executor cirúrgico de código. Permite que a IA dispare scripts JavaScript diretamente nos arquivos do projeto para editar trechos específicos sem precisar reescrever arquivos inteiros.
  * **Regra:** Sempre priorizar edições pontuais via `MCP.js` para evitar perda de código e gasto desnecessário de contexto.

* **`cognitive-abillity.js` & `maturity.log`**
  * **Função:** Sistema de aprendizado contínuo baseado em falhas. Sempre que a IA cometer um erro de sintaxe, lógica ou quebra de funcionalidade, o ocorrido e a solução devem ser registrados em `maturity.log`.
  * **Regra de Escrita:** Os registros em `maturity.log` devem ser adicionados **um abaixo do outro, pulando uma linha (append-only), nunca sobrescrevendo** o histórico anterior. A IA deve consultar este log antes de executar novas ações para não repetir erros passados.

* **`prompt.log`**
  * **Função:** Histórico persistente de intenções do usuário.
  * **Regra de Escrita:** Anotar cada novo prompt ou instrução importante **um abaixo do outro, pulando uma linha (append-only)**, garantindo que a IA não perca o contexto das diretrizes antigas mesmo após compactação de sessão.

* **`IAlongtoken.js`**
  * **Função:** Otimizador e economizador de tokens. Comprime leituras de arquivos, filtra saídas verbosas e torna ações pesadas mais leves para prolongar os créditos e o limite de contexto da IA.

---

## 🎨 2. Geradores de Assets Procedurais (SVG & Áudio)

Todos os recursos visuais e sonoros do jogo devem ser gerados via código leve, sem dependência de arquivos externos pesados:

* **`SVGchar.js`**: Gera personagens e sprites em SVG estático e **SVG animado** (estados de movimento, idle, combate, dano e ações especiais).
* **`SVGeffects.js`**: Gera efeitos visuais em SVG utilizando manipulação de opacidade, filtros e animações (explosões, impactos, partículas, brilhos).
* **`SVGmap.js`**: Gera a estrutura completa de mapas e fases em formato SVG.
* **`SVGtiles.js`**: Gera blocos, pisos e *tilesets* modulares em SVG para composição de cenários.
* **`svgbackground.js`**: Gera planos de fundo (cenários, céus, horizontes e camadas de paralaxe) em SVG.
* **`htmlaudioAPI-to-mp3.js`**: Sintetiza múltiplos efeitos sonoros (SFX) usando a Web Audio API e exporta/converte em arquivos `.mp3` de boa qualidade prontos para uso no jogo.

---

## 🛠️ 3. Engine Visual No-Code (Editor & Compilação)

* **`game-editor.html`**
  * **Função:** Interface visual completa (estilo *Game Engine* no-code) estilizada com CSS moderno para editar todo o conteúdo do jogo (atributos, mapas, personagens, textos, regras) sem precisar programar.
  * **Saída:** Exporta todas as configurações e alterações em um arquivo de dados `.json`.

* **`apply.js`**
  * **Função:** Lê o arquivo `.json` gerado pelo `game-editor.html` e compila/injeta essas informações no código-fonte, preparando o projeto para gerar uma nova build em `/dist`.

---

## 🧪 4. Testes, Depuração e Build (`/dist`)

* **`hiddenbrowserhability.js`**
  * **Função:** Habilidade de navegador *headless* (oculto) onde a IA executa e testa o jogo em segundo plano para validar renderização, logs de console e mecânicas sem renderizar imagens na tela da IA, economizando tokens.

* **`bug-hunt.js`**
  * **Função:** Varredura automatizada em todos os scripts e arquivos do projeto em busca de erros, referências quebradas ou conflitos, gerando um relatório direto para a IA corrigir todos os problemas de uma vez.

* **`copyfiles.js`**
  * **Função:** Empacotador e compilador de distribuição. Copia e organiza todos os arquivos necessários para a pasta `/dist` (**criando a pasta `/dist` automaticamente caso ela ainda não exista**).

* **`make-make.js` & `makerino.xml`**
  * **Função:** Sistema de controle de versão de builds. Sempre que uma nova versão for compilada na pasta `/dist` via `copyfiles.js`, o `make-make.js` diferencia a nova versão da anterior e registra o histórico, hash/versão e alterações no arquivo **`makerino.xml`**.
---

## 📂 Estrutura de Arquivos e Fluxo em Linha de Código (copie abaixo e salve como prompt-generate.txt)

```text
/raiz-do-projeto
├── MCP.js                     # Dispara JS cirúrgico nos arquivos para editar direto onde é preciso
├── cognitive-abillity.js      # Aprende com os erros e registra em maturity.log para não repetir falhas
├── maturity.log               # Log de erros anotados um abaixo do outro pulando linha (sem sobrescrever)
├── prompt.log                 # Histórico de prompts anotados um abaixo do outro pulando linha
├── IAlongtoken.js             # Economizador de tokens que deixa ações pesadas mais leves
├── hiddenbrowserhability.js   # Testa o jogo em browser oculto (sem renderizar na tela da IA)
├── bug-hunt.js                # Procura bugs em todos os scripts/arquivos e manda a IA corrigir
├── htmlaudioAPI-to-mp3.js     # Gera vários efeitos sonoros .mp3 em boa qualidade via Web Audio API
├── SVGchar.js                 # Cria personagens em SVG e SVG animado (movimentos, combate, etc.)
├── SVGeffects.js              # Cria efeitos visuais em SVG com opacidade e animação
├── SVGmap.js                  # Cria mapas completos em SVG
├── SVGtiles.js                # Cria tiles modulares em SVG
├── svgbackground.js           # Cria cenários/backgrounds em SVG
├── game-editor.html           # Engine visual no-code (HTML + CSS) que exporta configurações em .json
├── game-data.json             # Dados exportados pelo game-editor.html para guiar a compilação
├── apply.js                   # Lê o .json do editor e compila gerando uma nova build
├── copyfiles.js               # Compilador que copia os arquivos finais para /dist (cria /dist se não existir)
├── make-make.js               # Diferencia a nova versão compilada da anterior e registra o histórico
├── makerino.xml               # Arquivo XML gerado pelo make-make.js com o controle de versões da /dist
└── /dist                      # Pasta final compilada pronta para rodar/publicar
```

---

## 🔄 Fluxo de Trabalho Padrão da IA

1. Ler `prompt.log` e `maturity.log` antes de iniciar qualquer alteração.
2. Registrar o novo pedido em `prompt.log` (pulando linha, sem sobrescrever).
3. Executar edições pontuais usando `MCP.js` e otimizações de `IAlongtoken.js`.
4. Gerar/atualizar assets via módulos `SVG*.js` e `htmlaudioAPI-to-mp3.js`.
5. Validar o código com `bug-hunt.js` e testar via `hiddenbrowserhability.js` (registrando eventuais falhas em `maturity.log`).
6. Aplicar configurações do editor (`apply.js`), compilar para `/dist` (`copyfiles.js`) e versionar em `makerino.xml` (`make-make.js`).
