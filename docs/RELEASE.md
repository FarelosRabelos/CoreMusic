# CoreMusic 1.13.0 para Android

Requer Android 7.0 ou superior. Quem já usa a versão **1.12.0** pode atualizar direto pelo app em **Configurações → Avançado → Atualizações do CoreMusic** (ou em **Sobre**).

## Novidades da 1.13.0

- **Páginas de Álbuns e Artistas renovadas**: fundo ambiente desfocado também nos álbuns online, `AppBar` translúcida com título dinâmico ao rolar, transição suave no tema claro para o hero de artista e alinhamento unificado em telas grandes e dobráveis.
- **Destaque ao vivo da faixa tocando**: indicador de equalizador, título em destaque e realce suave nas páginas de álbum local, catálogo online e perfil de artista.
- **Álbuns mais completos**: ano e gênero nos metadados locais, cabeçalhos automáticos `DISCO 1 / DISCO 2` em álbuns multi-disco, duração alinhada à direita no catálogo online e preview ampliado ao tocar na capa.
- **Perfil de Artista refinado**: álbuns ordenados por ano (mais recentes primeiro), ranking destacado em *Mais ouvidas*, subtítulo para artistas online e menu de faixa em `GlassSurface`.
- **Miniplayer e Configurações**: linha fina de progresso na base do miniplayer, remoção de cores rosa fixas fora do tema, cartões centralizados (`maxWidth: 720`) em *Biblioteca e arquivos*, *Avançado*, *Sobre* e *CoreSync*, borda sutil nas capas da Home e modal OTA em `GlassSurface`.

## Qual APK escolher?

Instale apenas um arquivo. Todos são da versão 1.13.0, build 22, com a mesma assinatura. Se não souber a arquitetura do aparelho, escolha **Universal**.

| Download | Tamanho | Indicado para |
| --- | ---: | --- |
| [Universal](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.13.0/CoreMusic-1.13.0.apk) | 236.0 MiB | Android com ARM de 32 ou 64 bits ou x86-64 |
| [ARM64 · arm64-v8a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.13.0/CoreMusic-1.13.0-arm64-v8a.apk) | 105.8 MiB | Celulares e tablets ARM de 64 bits, incluindo Galaxy Z Fold6 e Tab S10 |
| [ARM · armeabi-v7a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.13.0/CoreMusic-1.13.0-armeabi-v7a.apk) | 98.2 MiB | Aparelhos com Android ARM de 32 bits |
| [x86-64](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.13.0/CoreMusic-1.13.0-x86_64.apk) | 110.6 MiB | Emuladores e dispositivos Android x86 de 64 bits |


[Verificar a integridade dos quatro APKs com SHA-256](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.13.0/SHA256SUMS.txt)

Esta distribuição é para Android. Não há IPA de distribuição para iPhone ou iPad nesta versão.

## Verificação

A versão 1.13.0 (build 22) passou por 26 testes automatizados de interface, navegação, temas, descoberta e atualizador OTA, além da verificação da assinatura V2 dos quatro APKs.

| Identificação | Valor |
| --- | --- |
| Pacote | `com.localfold.localfold_player` |
| SHA-256 do APK universal | `facc2cfbf9bdcda5144423d3a30dbb0de630cb9d24462cdcb9cc2ea61cb5f004` |
| SHA-256 do certificado | `918ccc8da02711957c1f00fb193ef4748264649d51423363ca62e19d891d3f0c` |

Para conferir o APK universal no macOS, salve o APK e o arquivo de verificação na mesma pasta e execute nela `shasum -a 256 -c CoreMusic-1.13.0.apk.sha256`. O resultado esperado é `CoreMusic-1.13.0.apk: OK`.
