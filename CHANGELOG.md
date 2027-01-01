# Changelog · CoreMusic

Todas as mudanças relevantes publicadas no CoreMusic.

## [1.14.5] · Build 28 — 2027-01-01

- **Capas oficiais nas músicas online**: faixas reproduzidas do catálogo online, busca e CoreRadio agora exibem a capa oficial em alta resolução do álbum em vez de capas genéricas ou miniaturas de vídeo.
- **Conexão em rede local muito mais estável (Android ↔ Mac)**: servidor de rede local no Android atualizado com suporte a Android 14–16, maior concorrência (24 conexões), suporte a requisições `HEAD`, `MulticastLock` para descoberta rápida no Wi-Fi e sincronização unificada dentro de um único player no Mac.
- **CoreMusic para macOS renovado**: visual nativo com barra lateral translúcida, cápsula de player flutuante com barra clicável e controle de volume, streaming online e CoreRadio nativos, atalhos globais de teclado (`Espaço`, `⌘→/←`, `⌘↑/↓`, `⌘F`), drag-and-drop de pastas do Finder, busca inline nos álbuns, CoreAudio em Sinal de Áudio e importação USB aprimorada (ADB + MTP).

---

## [1.14.4] · Build 27 — 2027-01-01

- **Android Auto**: controles de faixa anterior/próxima corrigidos, catálogo acessível sem abrir o app no celular (*Músicas*, *CoreRadio*, *Favoritas*, *Playlists*, *Álbuns* e *Artistas*), capas nos itens e fila real sincronizada.
- **Reprodução em segundo plano**: avanço automático entre faixas online, reabastecimento da CoreRadio e recuperação de conexão funcionam com a tela bloqueada, sem repetições involuntárias.
- **CoreRadio**: recomendações ordenadas por afinidade musical real, sem misturar estilos incompatíveis e mantendo a identidade da estação.
- **Fila híbrida**: *Tocar a seguir* e *Adicionar à fila* funcionam entre músicas baixadas e online, inclusive na CoreRadio.
- **Downloads de álbuns online**: atualização imediata do ícone de baixado e preservação automática de título, artista, álbum, ano, número da faixa e capa quadrada oficial.
- **Letras sincronizadas**: destaque progressivo palavra por palavra, quebras de linha estáveis e suporte nas legendas dos clipes.
- **Interface**: contraste automático no botão de favoritar ao deslizar faixas em temas claros.

---

## [1.14.3] · Build 26 — 2026-12-31

### Player de Clipes, Busca e Descoberta refinados
- **Minimizar clipe continua tocando**: ao minimizar o player em tela cheia durante um clipe, o áudio continua tocando do mesmo segundo no miniplayer (inclusive se minimizado durante o carregamento), e tocar no miniplayer reabre direto em modo Clipe.
- **Modo Clipe / Música persistente**: assistindo em Clipe, as próximas faixas da fila/rádio continuam abrindo como Clipe automaticamente até você alternar de volta para Música.
- **Tela cheia automática em paisagem e retorno ao retrato**: girar para paisagem entra direto em tela cheia (inclusive em dobráveis) e voltar para retrato sai da tela cheia automaticamente.
- **Seletor de qualidade de vídeo corrigido**: abre consistentemente em retrato e paisagem/tela cheia com rolagem segura e indicador visual.
- **Busca com fila inteligente**: pesquisar e tocar qualquer música ou clipe inicia a reprodução imediatamente e organiza sugestões relacionadas diferentes em seguida.
- **Teclado estável nos campos de busca**: corrigido o fechamento inesperado do teclado na aba *Buscar*, no *CoreTag* e no *Editor de Playlists*.
- ***Publicações recentes* e *Álbuns para explorar* limpos**: bloqueados vídeos longos de spam/compilação (`TOP 100`, 1 hora) e álbuns genéricos (*Músicas para Lojas e Shopping*), priorizando músicas e lançamentos reais do catálogo.

---

## [1.14.2] · Build 25 — 2026-12-31

### Correções críticas de velocidade (Rádio, Próxima faixa e Clipes)
- **Resolução instantânea (~280 ms)**: removido o cliente `ANDROID_VR` (que retornava HTTP 403 em streams abertos), priorizando **`ANDROID` → `IOS`** com preferência para **Opus/WebM** (evitando bloqueios 403 do `itag 140` em redes móveis) e fallback automático para o codec alternativo na mesma resposta.
- **Fim dos travamentos de 12–20 s no pré-carregamento**: prioridade absoluta de CPU/rede para a música ou clipe clicado em primeiro plano (`activeForegroundResolves`) e limite de 1 processo `yt-dlp` em segundo plano (`bgYtDlpSemaphore`), impedindo competição com o player.
- **CoreRadio instantânea por estilo**: se houver músicas baixadas do estilo, a estação começa a tocar na hora (~0 ms) enquanto expande o catálogo online em segundo plano; sem músicas locais, faz apenas 1 busca rápida e já inicia a reprodução.
- **Clipes sem buffer duplo**: ao abrir um clipe diretamente, o `just_audio` não faz mais pré-buffer redundante de áudio antes de abrir o player de vídeo, e a busca de clipe pareado ganhou timeout de `1,8 s`.
- **Cache de catálogo ampliado**: capacidade em memória elevada de `24` para `80` entradas para navegação instantânea entre buscas, álbuns e rádios.

### Animações nativas de movimento (`CoreMotion`) e visual contínuo
- **Animações de sintonia e carregamento no player**: novo sistema `CoreMotion` (`CoreRadio`, `CoreWave` com atraso anti-piscada de 145 ms, `CorePlaying` com equalizador vivo na faixa ativa e pausa automática de tickers fora da tela / *reduced motion*) + indicador suave de buffer no botão Play/Pause.
- **Carrosséis contínuos de ponta a ponta (*edge-to-edge*)**: removido o recorte lateral ("moldura preta") nas abas **Início** e **Biblioteca** (*Adicionadas recentemente*, *CoreSense*, *CoreRadio*, *Álbuns para explorar*, *Meus artistas* e *Álbuns da coleção*).

---

## [1.14.1] · Build 24 — 2026-12-31

### Streaming muito mais rápido e pré-carregamento das próximas 5 faixas
- **Pré-buffer real de áudio em disco (LRU)**: as próximas **5 faixas online** da fila (e do CoreRadio) agora têm o áudio completo pré-carregado em segundo plano em `cacheDir/stream_prebuffer` (limite automático de 100 MB / 14 faixas), permitindo troca de música quase instantânea (~15 ms) mesmo no 4G/5G.
- **Fila ordenada de pré-carregamento (+1 → +5)**: resolução de URLs em paralelo e download do áudio sequencial 1 por vez na ordem da fila para não disputar banda com a faixa atual, descartando automaticamente pré-carregamentos antigos ao trocar de fila, álbum ou rádio.
- **Resolução online acelerada**: novo cliente rápido `ANDROID_VR` com memorização do cliente que respondeu melhor, pool dedicado de pré-aquecimento sem travar a música clicada, caminho rápido só-áudio no fallback (`yt-dlp` sem probes desnecessários de vídeo) e conexões HTTP persistentes (*keep-alive*) na busca, catálogo e CoreRadio.
- **Tela Início instantânea (*stale-while-revalidate*)**: *Publicações recentes*, *Álbuns para explorar* e *Para você* abrem imediatamente do cache em disco e atualizam em segundo plano sem apagar a tela.
- **Pré-carregamento de capas e telas**: capas das próximas 5 faixas pré-carregadas em memória, além de pré-aquecimento antecipado ao abrir Álbuns, Artistas, Início e resultados da Busca.
- **Controle de cache em Configurações**: visualização do tamanho ocupado e botão **Limpar** para o *Cache de áudio pré-carregado* em **Configurações → Dados e rede**.

---

## [1.14.0] · Build 23 — 2026-12-31

### CoreRadio 2.0 (Híbrida: Por Estilo + Local + Online + Infinita)
- **Estante CoreRadio na Home**: escolha um estilo pronto (combinado aos gêneros da sua biblioteca) ou digite qualquer vibe em *Outro estilo…* para tocar na hora.
- **Mistura inteligente de baixadas + descobertas online**: combina músicas da sua biblioteca do mesmo estilo com faixas relacionadas online de artistas novos (tocando arquivos locais diretamente do aparelho quando disponíveis).
- **Busca online com rádio relacionada**: tocar em uma música pesquisada (mesmo se já estiver baixada) inicia a faixa imediatamente e monta a sequência com músicas diferentes e relacionadas — filtrando covers, remixes e versões ao vivo com o mesmo título e evitando repetir o mesmo artista em sequência.
- **Rádio infinita**: reabastecimento automático em lote atômico sempre que restarem poucas faixas na fila, com fallback contínuo no modo offline.

### Visual sem barras sólidas em todo o app
- **Fim das barras sólidas no topo e embaixo**: páginas de *Artista*, *Álbuns* (locais e online), *Coleções* e *Mixes* agora usam `AppBar` transparente com botões flutuantes simétricos, degradê suave ao rolar e `extendBody: true` para o miniplayer flutuar limpo sobre o conteúdo e o fundo desfocado.
- **`AppBarTheme` global sem tint ao rolar** (`scrolledUnderElevation: 0`) em todo o aplicativo.
- **Todas as subpáginas de Configurações** centralizadas em `maxWidth: 720` para dobráveis e tablets.

---

## [1.13.0] · Build 22 — 2026-12-31

### Visual e experiência nas páginas de Álbuns e Artistas
- **Páginas de Álbuns (local e catálogo online)** alinhadas ao sistema visual do app: fundo ambiente desfocado adaptado ao tema claro/escuro, `AppBar` translúcida com título dinâmico ao rolar, alinhamento centralizado (`maxWidth: 1240`) para dobráveis/tablets e capas com borda sutil.
- **Destaque ao vivo da faixa em reprodução** nas páginas de álbum local, catálogo online e perfil de artista (ícone de equalizador, título/duração em `accent` e cartão suave na faixa ativa).
- **Álbuns locais mais ricos**: exibição de ano e gênero nos metadados, cabeçalhos automáticos `DISCO 1 / DISCO 2` em álbuns multi-disco e preview ampliado da capa ao tocar.
- **Álbum do catálogo online**: duração das faixas alinhada à direita (tabular), skeleton cards durante o carregamento e preview ampliado da capa.
- **Perfil de Artista**: degradê inferior do hero corrigido no tema claro (transição suave para o fundo), título na barra recolhida ao rolar, álbuns ordenados por ano (mais recentes primeiro), ranking destacado em *Mais ouvidas*, botão de ordenação em formato pill e menu de faixa em `GlassSurface`.
- **Seção de Descoberta**: margens e cartões de álbuns (`150×150`, `MusicRadii.card`) alinhados ao carrossel local, além de botão *Ver mais / Mostrar menos* em formato pill.

### Melhorias gerais de aparência
- **Miniplayer com linha de progresso**: barra fina de `2.2 px` na base do miniplayer acompanhando o andamento da faixa na cor adaptativa da capa ou do tema.
- **Temas 100% consistentes**: removidas cores rosa fixas nas Configurações em favor da cor `accent` do tema ativo.
- **Subpáginas de Configurações e CoreSync**: cartões agrupados arredondados com borda sutil e largura máxima (`720 px`) para telas amplas em *Biblioteca e arquivos*, *Avançado*, *Sobre* e *CoreSync*.
- **Capas na Home e bottom sheet OTA**: borda sutil nas capas da Home no tema claro e modal de atualização em `GlassSurface`.

---

## [1.12.0] · Build 21 — 2026-12-30

### Novidades
- **Ícones temáticos do aplicativo**: 8 variantes (*Grafite, Coral, Meia-Noite, Esmeralda, Âmbar, Ametista, Claro Azul e Claro Estúdio*) com proporção nativa de Adaptive Icon no Android e suporte a ícone monocromático (Material You), selecionáveis em **Configurações → Aparência**.
- **Descoberta expandida para novos artistas**: *Publicações recentes*, *Álbuns para explorar* e *Para você* agora combinam seus artistas favoritos com artistas novos descobertos por faixas relacionadas, colaboradores inéditos e gêneros da sua biblioteca.
- **Atualizações OTA pelo GitHub Releases**: verificação automática (24h) e manual em **Configurações → Avançado** e **Sobre**, com seleção automática da arquitetura do aparelho (ABI), validação **SHA-256** e instalação nativa.

---

## [1.11.0] · Build 20 — 2026-12-28

### Novidades
- **Dobráveis e tablets**: adaptação automática entre navegação inferior (tela externa) e menu lateral (tela interna / tablet).
- **Android Auto**: navegação pela biblioteca, favoritas, playlists e álbuns, busca por voz e controle da fila compartilhada.
- **Quatro instaladores Android**: Universal, `arm64-v8a`, `armeabi-v7a` e `x86_64` com verificação `SHA256SUMS.txt`.
