<p align="center"><img src="docs/icone.png" width="96" alt="Ícone do CoreMusic"></p>
<h1 align="center">CoreMusic</h1>
<p align="center">Sua biblioteca de música no celular, no dobrável, no tablet e no carro.</p>
<p align="center">
  <a href="https://github.com/FarelosRabelos/CoreMusic/releases/tag/v1.14.5"><strong>Baixar · 1.14.5</strong></a> ·
  <a href="docs/GUIA.md">Guia ilustrado</a> ·
  <a href="docs/RELEASE.md">Notas da versão</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <img width="29%" src="docs/telas/artista.webp" alt="Página de artista com álbuns da coleção">
  <img width="29%" src="docs/telas/player.webp" alt="Player com capa e controle do CoreMix">
  <img width="29%" src="docs/telas/fila.webp" alt="Fila de reprodução com AutoMix">
</p>

O CoreMusic organiza as músicas do aparelho por artista, álbum e playlist. Você pode começar por uma favorita, montar a fila enquanto ouve e acompanhar a letra sincronizada quando disponível. Em telas grandes, a navegação passa para a lateral.

## Dobráveis · da tela externa à interna

No Galaxy Z Fold, a biblioteca se adapta ao espaço disponível. Com o aparelho fechado, os atalhos ficam acima do miniplayer e a navegação fica na base. Ao abrir, o menu passa para a lateral e os cartões se alargam para mostrar mais informações. Em tablets, o layout também aproveita a largura extra.

<p align="center">
  <img width="27%" src="docs/telas/biblioteca.webp" alt="Galaxy Z Fold fechado com navegação inferior">
  <img width="57%" src="docs/telas/aberto.webp" alt="Galaxy Z Fold aberto com biblioteca em duas colunas e menu lateral">
</p>

## Qual APK escolher?

Instale apenas um arquivo. Todos são da versão 1.14.5, build 28, com a mesma assinatura. Se não souber a arquitetura do aparelho, escolha **Universal**.

| Download | Tamanho | Indicado para |
| --- | ---: | --- |
| [Universal](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.5/CoreMusic-1.14.5.apk) | 236.4 MiB | Android com ARM de 32 ou 64 bits ou x86-64 |
| [ARM64 · arm64-v8a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.5/CoreMusic-1.14.5-arm64-v8a.apk) | 105.9 MiB | Celulares e tablets ARM de 64 bits, incluindo Galaxy Z Fold6 e Tab S10 |
| [ARM · armeabi-v7a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.5/CoreMusic-1.14.5-armeabi-v7a.apk) | 98.4 MiB | Aparelhos com Android ARM de 32 bits |
| [x86-64](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.5/CoreMusic-1.14.5-x86_64.apk) | 110.7 MiB | Emuladores e dispositivos Android x86 de 64 bits |
| [macOS · Apple Silicon](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.5/CoreMusic-1.14.5-macOS-arm64.zip) | 14.2 MiB | Mac com Apple Silicon (macOS 12 ou superior) |

[Verificar integridade com SHA-256](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.5/SHA256SUMS.txt) · Compatível com **Android 7.0+** e **macOS 12+ (Apple Silicon)**.

## Instale no Android

1. Baixe o APK escolhido na tabela ou em **Assets** na [página da versão](https://github.com/FarelosRabelos/CoreMusic/releases/tag/v1.14.5). Os arquivos ZIP e TAR são do repositório.
2. Abra o APK no celular ou tablet com Android 7.0 ou superior. Se solicitado, permita a instalação pelo navegador ou gerenciador de arquivos que você usou.
3. Abra o CoreMusic e permita o acesso às músicas. Para acompanhar os downloads em segundo plano, habilite as notificações.

Para atualizar, instale sobre a versão anterior assinada com a mesma chave. Se o Android informar conflito, preserve a instalação atual e confira a origem do APK antes de prosseguir.

## Música local e pela internet

Além de tocar arquivos do aparelho, o CoreMusic permite buscar e reproduzir faixas e clipes online e **baixar músicas e playlists da internet** por links compatíveis. O CoreDownload usa yt-dlp por meio do youtubedl-android e FFmpeg para processamento de mídia. Você pode escolher a pasta, acompanhar o progresso em segundo plano e ouvir os arquivos salvos offline. A compatibilidade varia conforme o serviço.

## Explore o aplicativo

| Recurso | O que você pode fazer |
| --- | --- |
| CoreMix e AutoMix | Combinar faixas com crossfade, sincronização de batidas e Vocal Bridge quando a análise permite. |
| CoreRadio 2.0 | Estações por estilo ou por faixa que misturam sua biblioteca baixada com descobertas online e artistas novos. |
| CoreSense | Encontrar sugestões com base nas músicas que ouve e favorita. |
| Música e Clipe | Alternar entre áudio e vídeo quando houver um clipe disponível. |
| CoreTag | Conferir título, artista, álbum e capa antes de salvar no catálogo ou no arquivo. |
| CoreDownload | Escolher formato e destino, acompanhar a fila e extrair áudio de vídeos locais. |
| CoreMusic Connect e CoreSync | Transferir entre aparelhos e exportar ou importar dados. |
| Ícones temáticos | Escolher entre 8 cores de ícone do aplicativo em **Configurações → Aparência**. |
| Atualizações OTA | Verificar novas versões no GitHub Releases com seleção automática de arquitetura e validação SHA-256. |
| Android Auto | Navegar pela biblioteca, usar a busca por voz e controlar a mesma fila do celular. |

<p align="center">
  <img src="docs/telas/busca.webp" width="46%" alt="Busca em tela ampla com filtros e miniplayer">
  <img src="docs/telas/clipe.webp" width="46%" alt="Clipe em tela ampla com seletor de qualidade">
</p>

A coleção mostrada nas capturas é ilustrativa. O APK não inclui essas músicas. Consultas online, vídeos e downloads dependem da conexão e da disponibilidade da fonte. Use mídias que você tem autorização para acessar e salvar.

[Configurar o player, corrigir metadados e usar o Android Auto](docs/GUIA.md)

## Sobre o repositório

Este é o canal de documentação e distribuição do CoreMusic para Android. O código-fonte do aplicativo e a implementação do CoreMix permanecem privados. Os componentes de terceiros mantêm suas próprias licenças. Consulte **Configurações → Sobre** no aplicativo e os projetos [yt-dlp](https://github.com/yt-dlp/yt-dlp), [youtubedl-android](https://github.com/JunkFood02/youtubedl-android) e [FFmpeg](https://ffmpeg.org/).
