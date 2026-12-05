<div align="center">

# 👋 Olá, eu sou Victor Marcial

### Desenvolvedor focado em IoT, aplicações Web, automação, sistemas desktop e integrações

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Victor%20Marcial-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/victor-marcial-7ab310373)
[![Email](https://img.shields.io/badge/Email-Victor.marcial.124@ufrn.edu.br-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:Victor.marcial.124@ufrn.edu.br)
[![GitHub](https://img.shields.io/badge/GitHub-VICTORGG04-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/VICTORGG04)

</div>

---

## 🧑‍💻 Sobre Mim

Sou estudante do curso **Técnico de Internet das Coisas** na **Universidade Federal do Rio Grande do Norte (UFRN)**, com foco em programação de sistemas, desenvolvimento web e aplicações embarcadas. Minha trajetória combina projetos práticos de IoT, sistemas desktop e aplicações web, sempre buscando soluções eficientes, organizadas e de impacto real.

---

## 📚 Stack de Tecnologias

<div align="center">

| Linguagem / Tecnologia | Uso Principal |
|---|---|
| ![C/C++](https://img.shields.io/badge/C%2FC++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white) | Algoritmos, sistemas embarcados, IoT e jogos de terminal |
| ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) | Automação, bots e backends com Flask |
| ![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white) | Sistemas Web, automação, launchers, backends locais e aplicações desktop |
| ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white) | Aplicações robustas e escaláveis |
| ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) | Aplicações desktop com JavaFX |
| ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) | Banco de dados local embarcado |
| ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) | Banco de dados relacional em projetos web |
| ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) | Estruturação de interfaces Web |
| ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) | Interfaces responsivas e temas visuais |
| ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) | Interatividade no frontend |
| ![Discord](https://img.shields.io/badge/Discord%20API-5865F2?style=flat-square&logo=discord&logoColor=white) | Bots, automações e integração com comunidades |
| ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) | Controle de versão e colaboração |

</div>

---

## 🎯 Portfólio de Projetos

---

### 1. 🎮 RubyMC Launcher — Launcher Web para Minecraft

[![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white)](https://www.ruby-lang.org/)
[![Minecraft](https://img.shields.io/badge/Minecraft-Java%20Edition-62B47A?style=flat-square&logo=minecraft&logoColor=white)](https://www.minecraft.net/)
[![Discord](https://img.shields.io/badge/Discord-Bot%20%2B%20API-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com/developers/docs/intro)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)

**Launcher próprio para Minecraft Java Edition**, desenvolvido em **Ruby**, com interface Web local, tema visual **RubyMC Neon**, suporte a modpacks, servidor da comunidade, integração com Discord Bot e automação por comando único.

O projeto começou como um launcher clássico de terminal e evoluiu para uma aplicação completa com painel Web, backend Ruby, Display interno de logs e integração real com Discord.

**Funcionalidades principais:**

| Módulo | Descrição |
|---|---|
| 🌐 Launcher Web | Painel local em `http://127.0.0.1:4567` com CSS, abas e visual RubyMC Neon |
| 🖥️ Launcher Clássico | Fluxo tradicional em terminal para iniciar o Minecraft |
| 📦 Modpacks | Importação de arquivos `.mrpack` e `.zip` diretamente pela aba Modpacks |
| 🌍 Servidor | Configuração e teste de servidor Minecraft local, LAN ou público |
| 🤖 Discord Bot | Validação de bot, servidor, canais, cargos e envio de teste para canal de logs |
| 📟 Display Interno | Logs em tempo real de testes, ações, erros e respostas do backend |
| ⚡ Comando Único | Script `./rubymc` para iniciar, parar, reiniciar, testar e organizar o projeto |
| 🧹 Organização | Scripts para organização da raiz, documentação e estrutura modular |

**Tecnologias:** Ruby · WEBrick · HTTParty · RubyZip · YAML · HTML5 · CSS3 · JavaScript · Discord API · Minecraft Java

**Estrutura principal:**

```text
RubyMC-Launcher/
├── launcher.rb                 # Launcher clássico em terminal
├── rubymc                      # Comando único do projeto
├── Gemfile                     # Dependências Ruby
├── config/
│   └── settings.example.yml    # Exemplo de configuração segura
├── lib/
│   ├── web_launcher_app.rb     # Backend Web local
│   ├── discord_config.rb       # Validação de canais/cargos Discord
│   ├── discord_bot_service.rb  # Integração com Discord API
│   ├── modpack_manager.rb      # Gerenciamento de modpacks
│   └── community_server.rb     # Servidor da comunidade
├── web/
│   ├── index.html
│   └── assets/
│       ├── css/launcher.css
│       ├── js/launcher.js
│       └── img/
├── scripts/
└── docs/
```

**Como executar:**

```bash
git clone https://github.com/VICTORGG04/RubyMC-Launcher.git
cd RubyMC-Launcher

bundle install

# iniciar launcher web
./rubymc

# ou reiniciar
./rubymc restart

# acessar no navegador
# http://127.0.0.1:4567
```

**Comandos disponíveis:**

```bash
./rubymc start      # inicia o launcher Web
./rubymc stop       # para o launcher Web
./rubymc restart    # reinicia o launcher Web
./rubymc status     # mostra status, PID e porta
./rubymc logs       # acompanha logs
./rubymc test       # roda testes básicos
./rubymc classic    # abre o launcher clássico
./rubymc organize   # organiza a estrutura do projeto
```

**Destaques técnicos:**

- Backend Web local com Ruby + WEBrick
- Frontend com HTML, CSS e JavaScript puro
- Comunicação entre botões da interface e backend Ruby
- Validação real de bot Discord via API
- Leitura de configurações por YAML
- Proteção contra vazamento de token usando `settings.example.yml`
- Display interno para depuração e acompanhamento
- Importação de modpacks pelo navegador
- Organização de projeto com `bin/`, `config/`, `docs/`, `lib/`, `scripts/`, `test/` e `web/`

🔗 [Ver Repositório](https://github.com/VICTORGG04/RubyMC-Launcher)

### 2. 🗄️ GerenciadorERP — Sistema Web ERP de Estoque

[![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white)](https://www.ruby-lang.org/)
[![Sinatra](https://img.shields.io/badge/Sinatra-black?style=flat-square&logo=ruby&logoColor=white)](http://sinatrarb.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

**Sistema web ERP completo** de gerenciamento de estoque desenvolvido em **Ruby + Sinatra + PostgreSQL**, com controle de produtos, categorias, movimentações, pedidos, relatórios e backups. Suporte a perfis de usuário (Administrador e Operador) e acesso via **Android (APK)** e **iPhone (PWA)**.

**Funcionalidades principais:**

| Módulo | Descrição |
|---|---|
| 🏠 Dashboard | Visão geral com totais de produtos e alertas de estoque baixo |
| 📦 Produtos | CRUD completo com SKU, preço, custo, quantidade mínima e categoria |
| ⇅ Movimentações | Registro de entradas e saídas com histórico completo |
| 🛒 Pedidos | Criação e acompanhamento por status |
| ⚡ Baixa Rápida | Saída de estoque sem necessidade de criar pedido |
| 📊 Relatórios | Exportação de dados em múltiplos formatos |
| 💾 Backups | Geração e download de backups do banco |
| 👤 Usuários | Gerenciamento de usuários (somente Administrador) |
| 📱 Mobile | App Android (APK WebView) + iPhone (PWA via Safari) |
| 💳 Pagamentos | Integração com Stripe e licenciamento por planos (Free, Mensal, Semestral, Anual) |
| 🏦 Disputas | Rastreamento de contestações Stripe na aba "Contestações" do Google Sheets |
| 📋 Planilhas | Google Sheets como fonte de licenças e contestações |

**v2.1.0 — Novidades:**
- 👤 **Cadastro de usuários**: página `/register` com auto-login e sincronização com Google Sheets (aba Cadastros)
- 💳 **SMTP configurado**: emails de licença enviados automaticamente após pagamento via Stripe
- 🔓 **Planos Platinum/Enterprise**: sem limite de usuários (`unlimited_users`)
- 🔗 **Conexão por IP direto**: servidor aceita conexões via IP local (não só por hostname)
- 📱 **APK Android corrigido**: porta padrão alterada de 4567 para 4568

**Tecnologias:** Ruby 3.2.3 · Sinatra 4.x · Puma · PostgreSQL · BCrypt · Roo/Rubyzip · Nokogiri · Rack Protection · Stripe API · Google Sheets API

**Estrutura:**
```
GerenciadorERP/
├── app.rb              # Ponto de entrada
├── models/             # User, Category, Product, Movement, Order
├── controllers/        # Auth, Dashboard, Products, Orders, Reports, License
├── services/           # License, Email, Inventory, Backups, Stripe
├── views/              # ERB templates
└── public/style.css    # Estilos globais
```

**Como executar:**
```bash
git clone https://github.com/VICTORGG04/GerenciadorERP.git
cd GerenciadorERP
bundle install
bundle exec ruby app.rb
# Acesse: http://localhost:4568
```

> **Perfis:** `admin` — acesso total | `operator` — consultas, movimentações e pedidos

#### 📱 GerenciadorERP — App Android (Companion)

[![Kotlin](https://img.shields.io/badge/Kotlin-2.3.20-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Android](https://img.shields.io/badge/Android-SDK%2035-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com/)
[![AGP](https://img.shields.io/badge/AGP-8.9.2-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com/build)

APK Android que conecta ao servidor Ruby/Sinatra via **Wi-Fi local**, exibindo o ERP completo em WebView. Sem dependências no celular — toda a lógica, banco de dados e autenticação rodam no PC/servidor.

```
[Celular Android]  ←── Wi-Fi ───→  [PC da empresa]
  APK (WebView)                    Ruby + Sinatra + PostgreSQL
  porta: qualquer                  porta: 4568
```

**Fluxo de uso:**
1. Abertura → Splash screen (1.8 s)
2. Primeira vez → Tela de configuração do IP do servidor
3. Digite o IP **ou** use "Encontrar automaticamente"
4. App conecta e exibe o ERP inteiro no WebView
5. Nas próximas aberturas, vai direto para o sistema

**Tecnologias:** Kotlin 2.3.20 · Android SDK 35 · AGP 8.9.2 · Gradle 8.11.1 · JDK 17

**Estrutura:**
```
GerenciadorERP-Android/
├── ui/
│   ├── SplashActivity.kt     # Tela inicial (1.8s)
│   ├── SetupActivity.kt      # Configuração do IP do servidor
│   └── MainActivity.kt       # WebView principal + monitoramento de rede
├── network/
│   ├── NetworkChecker.kt     # Verifica Wi-Fi e alcançabilidade
│   └── ServerScanner.kt      # Varre a rede para localizar o servidor
└── utils/
    └── PreferencesManager.kt # Salva IP/porta em SharedPreferences
```

**Como compilar:**
```bash
# APK de debug
./gradlew assembleDebug

# Instalar direto via USB
./gradlew installDebug
```

> ℹ️ O celular e o PC devem estar conectados ao **mesmo Wi-Fi**. Para trocar o servidor: Menu (⋮) → Trocar Servidor.

🔗 [Ver Repositório Principal](https://github.com/VICTORGG04/GerenciadorERP)
🔗 [Ver Repositório Android](https://github.com/VICTORGG04/GerenciadorERPAndroide)

---

### 3. 🛠️ RB-GerenciadorEstoque — Gestão de Estoque Ruby (Web)

[![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white)](https://www.ruby-lang.org/)
[![Sinatra](https://img.shields.io/badge/Sinatra-black?style=flat-square&logo=ruby&logoColor=white)](http://sinatrarb.com/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)

App **web** de gestão de estoque em **Ruby + Sinatra + Puma + SQLite**, com **Google Sheets** sincronizado, autenticação e gráficos. Porta **4567**.

**Funcionalidades:** cadastro, edição, exclusão individual/em lote; exportação **CSV**; exportação/atualização **Google Sheets**; gráficos por categoria (quantidade/valor); `estoque.db` local; `cria_usuario.rb`, `gera_hash.rb`, `migracao_relatorios.rb`.

**Tecnologias:** Sinatra · Puma · SQLite3 · BCrypt · Nokogiri · CSV · Roo · roo-xls · google-api-client · Google Sheets API

**Como executar:**
```bash
git clone https://github.com/VICTORGG04/RB-GerenciadorEstoque.git   # branch master
cd RB-GerenciadorEstoque
bundle install
ruby app.rb          # http://localhost:4567
```

> Google Sheets: `credentials.json` (service account); **nunca versione**.
> ℹ️ Conflito no repositório: `README` diz **FXRuby/desktop**, mas `Gemfile` + `app.rb` são **Sinatra web**. O código é a fonte verdadeira.


🔗 [Ver Repositório](https://github.com/VICTORGG04/RB-GerenciadorEstoque)

---

### 4. 🏢 Sistema ERP Elite — Gerenciador de Estoque Java

[![Java](https://img.shields.io/badge/Java-17+-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://www.java.com/)
[![JavaFX](https://img.shields.io/badge/JavaFX-26-0078D4?style=flat-square&logo=java&logoColor=white)](https://openjfx.io/)

Aplicação desktop desenvolvida em **Java 17+ com JavaFX**, seguindo arquitetura em camadas (Model / Repository / Service / UI) e princípios de **POO**. Persiste dados localmente em JSON (sem banco de dados externo), com interface estilizada em CSS.

**Funcionalidades:**
- Cadastro, listagem e remoção de produtos
- Busca dinâmica em tempo real
- Dashboard com métricas e alertas de estoque baixo
- Cálculo automático do valor total em estoque
- Persistência offline em `produtos.json`

**Arquitetura:**
```
src/
├── model/       → Entidades (Produto)
├── repository/  → Acesso a dados (JSON via Gson)
├── service/     → Regras de negócio
└── ui/          → Interface JavaFX + CSS
```

**Tecnologias:** Java 17+ · JavaFX · Gson 2.10.1 · CSS

**Como executar:**
```bash
# Via script (Linux)
chmod +x run.sh && ./run.sh

# Via terminal (ajuste o caminho do JavaFX SDK)
javac --module-path /caminho/javafx-sdk/lib --add-modules javafx.controls \
      -cp gson-2.10.1.jar -d bin src/**/*.java

java --module-path /caminho/javafx-sdk/lib --add-modules javafx.controls \
     -cp "bin:gson-2.10.1.jar" ui.Main
```

> Acesso inicial — Senha padrão: `admin123`

---

### 5. 🌸 Ruiva da Shopee — Loja Online com Sinatra

[![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white)](https://www.ruby-lang.org/)
[![Sinatra](https://img.shields.io/badge/Sinatra-black?style=flat-square&logo=ruby&logoColor=white)](http://sinatrarb.com/)
[![Google Sheets](https://img.shields.io/badge/Google%20Sheets-API-34A853?style=flat-square&logo=google-sheets&logoColor=white)](https://developers.google.com/sheets/api)

Loja online e portfólio de serviços de tranças, desenvolvida em **Ruby + Sinatra** e integrada ao **Google Sheets** como fonte de dados dinâmica — produtos, links e contatos são atualizados na planilha sem necessidade de redeploy. Interface responsiva com **modo claro/escuro** e layout mobile-first.

**Funcionalidades:**
- Produtos carregados dinamicamente via Google Sheets com botão de compra
- Seção de serviços de tranças com agendamento
- Links úteis e contatos atualizados pela planilha
- Modo claro/escuro com persistência via localStorage
- Layout responsivo e mobile-first com animações suaves

**Tecnologias:** Ruby · Sinatra · Google Sheets API · ERB · HTML5/CSS3 · JavaScript

**Como executar:**
```bash
git clone https://github.com/VICTORGG04/RuivaDaShopee.git
cd RuivaDaShopee
bundle install
# Coloque o credentials.json da conta de serviço na raiz do projeto
bundle exec ruby app.rb
# Acesse: http://localhost:4567
```

> ⚠️ Nunca versione o `credentials.json` — adicione-o ao `.gitignore`

---

### 6. 🤖 BotChatWhatsAppPizzaria — Bot de Atendimento

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)

Bot de atendimento automatizado para WhatsApp voltado a uma pizzaria, com fluxo de conversa para receber pedidos, responder dúvidas e interagir com clientes de forma automatizada.

**Tecnologias:** Python

🔗 [Ver Repositório](https://github.com/VICTORGG04/BotChatWhatsAppPizzaria)

---

### 7. 🏥 Sistema de Monitoramento de Vitais

[![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)

Sistema de monitoramento contínuo e remoto de sinais vitais, projetado para ambientes hospitalares, clínicas ou uso domiciliar. Foco em soluções de **baixo custo e alta eficiência** para o setor da saúde.

**Tecnologias:** C++, HTML

🔗 [Ver Repositório](https://github.com/VICTORGG04/Sistema-de-Monitoramento-Vitais)

---

### 8. 💧 Sistema de Irrigação Inteligente com Blynk

[![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)
[![Blynk](https://img.shields.io/badge/Blynk-IoT-23C48E?style=flat-square)](https://blynk.io/)

Sistema de irrigação automatizada com sensores de umidade do solo. Aciona a irrigação de forma autônoma e permite **monitoramento e controle remoto** via aplicativo Blynk.

**Tecnologias:** C++, Blynk

🔗 [Ver Repositório](https://github.com/VICTORGG04/Sistema-de-Irriga-o-Inteligente-com-Blynker)

---

### 9. 🏠 Monitoramento de Casa IoT

[![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)

Projeto de **automação residencial** com monitoramento de sensores para maior segurança e praticidade no ambiente doméstico.

**Tecnologias:** C++, IoT

🔗 [Ver Repositório](https://github.com/VICTORGG04/Monitoramento-de-Casa-IoT)

---

### 10. 🚰 Monitoramento de Bomba D'água

[![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)

Sistema de monitoramento de bomba d'água com controle e análise em tempo real, aumentando a eficiência no uso de recursos hídricos.

**Tecnologias:** C++, IoT

🔗 [Ver Repositório](https://github.com/VICTORGG04/Projeto-de-Monitoramento-de-Bomba-D-agua-CV)

---

### 11. ♻️ Coleta Inteligente de Lixo IoT

[![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)

Sistema IoT para gerenciamento inteligente de resíduos, com otimização de rotas de coleta e redução de custos operacionais.

**Tecnologias:** C++, IoT

🔗 [Ver Repositório](https://github.com/VICTORGG04/Projeto-IoT-Coleta-Inteligente-de-Lixo)

---

### 12. 🌡️ Sensor BMP-180

[![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)

Projeto de integração com o sensor BMP-180 para coleta e processamento de dados de **pressão atmosférica e temperatura**, voltado a sistemas embarcados e IoT.

**Tecnologias:** C++

🔗 [Ver Repositório](https://github.com/VICTORGG04/PROJECT-SENSOR-BMP-180)

---

### 13. 🧩 Campo Minado — Versão Terminal

[![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white)](https://en.wikipedia.org/wiki/C_(programming_language))

Implementação do clássico Campo Minado em **linguagem C** para terminal, com uma mecânica original: as **bandeiras estão separadas das minas**, exigindo que o jogador identifique ambas de forma independente — aumentando a complexidade estratégica.

**Destaques:**
- Objetivo inédito: vencer exige encontrar todas as bandeiras (separadas das minas)
- Interface de terminal leve e portável
- Código modular com separação entre lógica e interface

**Tecnologias:** C (GCC/Clang)

**Como compilar e executar:**
```bash
git clone https://github.com/VICTORGG04/CAMPO_MINADO.git
cd CAMPO_MINADO

# Compilar
gcc src/main.c src/game_logic.c -o campo_minado

# Executar
./campo_minado
```

**Estrutura:**
```
CampoMinadoTerminal/
├── src/
│   ├── main.c         # Loop principal do jogo
│   ├── game_logic.c   # Lógica do tabuleiro, minas e bandeiras
│   └── game_logic.h   # Declarações e structs
├── Makefile
└── LICENSE
```

> Desenvolvido em colaboração com Victor Guilherme Costa Firmino e Victor Medeiros Maia Barbosa, como atividade prática do curso Técnico de IoT — UFRN.

🔗 [Ver Repositório](https://github.com/VICTORGG04/CAMPO_MINADO)

---

### 14. 🔥 Golden Ring of Flames

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Canvas](https://img.shields.io/badge/Canvas_2D-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/API/Canvas_API)
[![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white)](https://www.ruby-lang.org/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](https://github.com/VICTORGG04/Golden_Ring_of_Flames/blob/main/LICENSE)

**Dungeon crawler top-down 100% procedural** em **TypeScript + Canvas 2D**, **sem imagens/sprites externos e sem motor de jogo**; rendering via Canvas, armas/projéteis procedurais, taverna + dungeon infinita, combate, esquiva, loot, XP, relíquias, missões, salas especiais, **áudio sintetizado (Web Audio API)**, hit-stop, pausa, diálogos, `localStorage`. **Servidor Ruby aninhado** (`server-dev`/`server-prod`, WEBrick + PostgreSQL, Docker/Fly/Render) opcional. **v0.2.0.**

**Estrutura (raiz do repo):** `package.json`, `.gitignore`, `README`, `LICENSE`, `assets/raw/*`, `Golden_Ring_of_Flames/client/` (TS `module None`+`outFile`, `src/core|gameplay|render|app`, `dist/game.js`, `tests`, `tsconfig`) + `Golden_Ring_of_Flames/server-*`. 

**Como executar / verificar:**
```bash
git clone https://github.com/VICTORGG04/Golden_Ring_of_Flames.git
cd Golden_Ring_of_Flames

npm run install:client     # ou cd Golden_Ring_of_Flames/client && npm install
npm run check              # tsc -p client --noEmit
npm run build              # gera Golden_Ring_of_Flames/client/dist/game.js
npm test

npm start                  # python3 -m http.server 8000 --directory Golden_Ring_of_Flames/client
# abrir http://localhost:8000
```

**Controles:** WASD/setas mover · mouse mirar/disparar · Espaço/Shift esquiva · E interagir · I inventário · 1–9 itens · Esc pausa · M áudio.

🔗 [Ver Repositório](https://github.com/VICTORGG04/Golden_Ring_of_Flames)

---

## 🌐 Contato

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Victor%20Marcial-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/victor-marcial-7ab310373)
[![Email](https://img.shields.io/badge/Email-Victor.marcial.124@ufrn.edu.br-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:Victor.marcial.124@ufrn.edu.br)
[![GitHub](https://img.shields.io/badge/GitHub-VICTORGG04-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/VICTORGG04)

</div>
