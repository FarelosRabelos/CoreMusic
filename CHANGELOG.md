# Changelog · CoreMusic

Todas as mudanças relevantes publicadas no CoreMusic para Android.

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
