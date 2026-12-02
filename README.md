<img src="[https://github.com/dgabrieldgs/capiquest/blob/main/src/assets/img/Favicon.png?raw=true]" width="200" height="200" />



> Jogo de perguntas e respostas estilo **Passa ou Repassa**, conduzido por um apresentador e integrado a **botões físicos com Arduino**.  
> O sistema é **real e funcional**, publicado online e utilizável em sala de aula ou eventos.

![Status](https://img.shields.io/badge/status-Em%20Desenvolvimento-yellow)
![Version](https://img.shields.io/badge/version-0.1-blue)
![Stack](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20JavaScript%20%7C%20Arduino-green)
![Deploy](https://img.shields.io/badge/deploy-Netlify-00C7B7?logo=netlify&logoColor=white)

🔗 [**Demo online:** (https://capi-quest.netlify.app)]

---

## 📑 Sumário
- [Sobre o Projeto](#-sobre-o-projeto)
- [Arquitetura](#-arquitetura)
- [Fluxograma](#-fluxograma)
- [Requisitos de Sistema](#-requisitos-de-sistema)
- [Como Executar](#-como-executar)
- [Deploy](#-deploy)
- [Equipe](#-equipe)
- [Licença](#-licença)

## 📖 Sobre o Projeto
O Capi-quest é um jogo de perguntas com **múltipla escolha (A–D)**, conduzido por um apresentador.  
Cada jogador tem um **botão físico ligado ao Arduino**. O navegador recebe o sinal pela **Web Serial API** e registra quem apertou primeiro.

Tudo roda em **um único arquivo HTML**, sem frameworks e sem instalação. Quem não tem o hardware pode usar o **modo de simulação**.

---

## 🏗 Arquitetura

### Hardware
- **Arduino** com um botão para cada jogador
- Sketch `.ino` que envia o evento de cada botão pela porta serial

### Interface (navegador)
- **HTML, CSS e JavaScript puro**
- Comunicação com o Arduino via **Web Serial API**
- Dados salvos no navegador com **localStorage**
- Requisitos Funcionais:  
  - [x] Cadastro de jogadores ligados aos botões do Arduino  
  - [x] Modo de simulação sem hardware  
  - [x] Banco de perguntas com alternativas A–D  
  - [x] Ranking sempre visível  
  - [x] Persistência local (localStorage)  
  - [x] Controle da partida pelo apresentador  

---

## 🔀 Fluxograma

```mermaid
flowchart TD

    Apresentador["Apresentador"] --> Pagina["Página do jogo (HTML)"]
    Pagina --> Cadastro["Cadastro de jogadores"]
    Cadastro --> Vinculo["Vincular jogador ao botão"]

    Pagina --> Modo{"Hardware disponível?"}
    Modo -->|Sim| WebSerial["Web Serial API"]
    Modo -->|Não| Simulacao["Modo de simulação"]

    Botoes["Botões dos jogadores"] --> Arduino["Arduino (.ino)"]
    Arduino -->|Porta serial| WebSerial

    WebSerial --> Rodada["Rodada"]
    Simulacao --> Rodada

    Rodada --> Pergunta["Exibe pergunta (A–D)"]
    Pergunta --> Resposta["Jogador aperta o botão"]
    Resposta --> Resultado["Apresentador valida a resposta"]
    Resultado --> Ranking["Atualiza ranking"]
    Ranking --> Storage["localStorage"]
    Ranking --> Rodada
```

---

## 💻 Requisitos de Sistema

- **Navegador**: Chrome ou Edge (necessários para a Web Serial API)  
- **Arduino**: qualquer placa compatível com comunicação serial  
- **Arduino IDE**: para carregar o sketch `.ino`  
- **Conexão**: HTTPS ou `localhost` (exigência da Web Serial API)  
- **Sem Arduino?** Use o modo de simulação, que funciona em qualquer navegador moderno  

## 🚀 Como Executar

### Online (recomendado)
Acesse a [versão publicada](https://capi-quest.netlify.app).

### Localmente
```bash
# Clone o repositório
git clone https://github.com/seu-usuario/passa-ou-repassa.git
cd passa-ou-repassa

# Abra o arquivo HTML no Chrome ou Edge
# (ou sirva com qualquer servidor estático)
```

### Com o Arduino
1. Monte os botões e carregue o sketch `.ino` na placa.
2. Abra o jogo e clique em **Conectar**.
3. Selecione a porta do Arduino.
4. Cadastre os jogadores e associe cada um a um botão.
5. Inicie a partida.

## ☁️ Deploy

O projeto está hospedado no [Netlify](https://www.netlify.com/) como site estático, sem etapa de build. O Netlify fornece HTTPS por padrão, requisito para o uso da Web Serial API.

## 👥 Equipe

| Avatar | Nome | GitHub |
|--------|------|--------|
| <img src="https://avatars.githubusercontent.com/u/169189388?v=4" width="60"> | **Diego Gabriel** | [@dgabrieldgs](https://github.com/dgabrieldgs) |
| <img src="https://avatars.githubusercontent.com/u/346569732?v=4" width="60"> | **Gabriel Guerra** | [@gabrielsguerra](https://github.com/gabrielsguerra) |
| <img src="https://avatars.githubusercontent.com/u/203916133?v=4" width="60"> | **Marcos Henrique** | [@marcoshffb](https://github.com/marcoshffb) |
| <img src="https://avatars.githubusercontent.com/u/99653338?v=4" width="60"> | **Victor Dantas** | [@victormcdantas](https://github.com/victormcdantas02)|
| <img src="https://avatars.githubusercontent.com/u/318050923?v=4" width="60"> | **Davi Barros** | [@davi-barros12](https://github.com/davi-barros12) |
| <img src="https://avatars.githubusercontent.com/u/349594908?v=4" width="60"> | **Irardes Luna** | [@IrardesLuna]((https://github.com/IrardesLuna))|


