# CoreMusic 1.14.0 para Android

Requer Android 7.0 ou superior. Quem já usa a versão **1.12.0** ou **1.13.0** pode atualizar direto pelo app em **Configurações → Avançado → Atualizações do CoreMusic** (ou em **Sobre**).

## Novidades da 1.14.0

- **CoreRadio 2.0 (Híbrida: Por Estilo + Local + Online)**: escolha um estilo direto na Home (ou digite qualquer vibe em *Outro estilo…*) para misturar músicas da sua biblioteca com descobertas online de artistas novos.
- **Busca online com rádio inteligente**: tocar em uma música pesquisada inicia a reprodução na hora e preenche a fila com faixas realmente diferentes e relacionadas (filtrando covers/remixes/ao vivo com o mesmo título e evitando repetir artistas seguidos), com reabastecimento infinito automático.
- **Visual limpo sem barras sólidas**: removidas as barras opacas no topo e atrás do miniplayer em *Artistas*, *Álbuns* (locais e online), *Coleções* e *Mixes*, com `AppBar` transparente, botões flutuantes simétricos e miniplayer flutuando livre sobre o fundo desfocado.
- **Telas padronizadas**: `AppBar` sem mudança de cor ao rolar em todo o app e todas as subpáginas de Configurações centralizadas para dobráveis e tablets.

## Qual APK escolher?

Instale apenas um arquivo. Todos são da versão 1.14.0, build 23, com a mesma assinatura. Se não souber a arquitetura do aparelho, escolha **Universal**.

| Download | Tamanho | Indicado para |
| --- | ---: | --- |
| [Universal](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.0/CoreMusic-1.14.0.apk) | 236.1 MiB | Android com ARM de 32 ou 64 bits ou x86-64 |
| [ARM64 · arm64-v8a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.0/CoreMusic-1.14.0-arm64-v8a.apk) | 105.8 MiB | Celulares e tablets ARM de 64 bits, incluindo Galaxy Z Fold6 e Tab S10 |
| [ARM · armeabi-v7a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.0/CoreMusic-1.14.0-armeabi-v7a.apk) | 98.2 MiB | Aparelhos com Android ARM de 32 bits |
| [x86-64](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.0/CoreMusic-1.14.0-x86_64.apk) | 110.6 MiB | Emuladores e dispositivos Android x86 de 64 bits |


[Verificar a integridade dos quatro APKs com SHA-256](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.0/SHA256SUMS.txt)

Esta distribuição é para Android. Não há IPA de distribuição para iPhone ou iPad nesta versão.

## Verificação

A versão 1.14.0 (build 23) passou por 37 testes automatizados de CoreRadio, descoberta, navegação, temas, layout e atualizador OTA, além da verificação da assinatura V2 dos quatro APKs.

| Identificação | Valor |
| --- | --- |
| Pacote | `com.localfold.localfold_player` |
| SHA-256 do APK universal | `69a5837aabb0c74d6a606ae8e5dff552af3d5e9a6af2d6ccd86e7697e4a258f7` |
| SHA-256 do certificado | `918ccc8da02711957c1f00fb193ef4748264649d51423363ca62e19d891d3f0c` |

Para conferir o APK universal no macOS, salve o APK e o arquivo de verificação na mesma pasta e execute nela `shasum -a 256 -c CoreMusic-1.14.0.apk.sha256`. O resultado esperado é `CoreMusic-1.14.0.apk: OK`.
