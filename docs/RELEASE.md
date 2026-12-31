# CoreMusic 1.14.3 para Android

Requer Android 7.0 ou superior. Quem já usa as versões **1.12.0** a **1.14.2** pode atualizar direto pelo app em **Configurações → Avançado → Atualizações do CoreMusic** (ou em **Sobre**).

## Novidades da 1.14.3

- **Minimizar clipe sem parar**: minimizar o player durante um clipe mantém o áudio tocando do mesmo segundo no miniplayer e reabre em Clipe ao tocar no miniplayer.
- **Modo Clipe persistente e tela cheia inteligente**: as próximas faixas da fila seguem em Clipe até você alternar para Música; girar para paisagem entra direto em tela cheia (inclusive em dobráveis) e voltar para retrato sai automaticamente.
- **Seletor de qualidade de clipes corrigido**: abre corretamente em retrato e paisagem/tela cheia com rolagem segura.
- **Busca com fila relacionada + teclado estável**: pesquisar e tocar uma música ou clipe organiza sugestões relacionadas em seguida; corrigido o fechamento inesperado do teclado nos campos de busca (*Buscar*, *CoreTag* e *Editor de Playlists*).
- **Descoberta limpa na Home**: removidos vídeos longos de spam/compilação de *Publicações recentes* e álbuns genéricos de *Álbuns para explorar*.

## Qual APK escolher?

Instale apenas um arquivo. Todos são da versão 1.14.3, build 26, com a mesma assinatura. Se não souber a arquitetura do aparelho, escolha **Universal**.

| Download | Tamanho | Indicado para |
| --- | ---: | --- |
| [Universal](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.3/CoreMusic-1.14.3.apk) | 236.2 MiB | Android com ARM de 32 ou 64 bits ou x86-64 |
| [ARM64 · arm64-v8a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.3/CoreMusic-1.14.3-arm64-v8a.apk) | 105.9 MiB | Celulares e tablets ARM de 64 bits, incluindo Galaxy Z Fold6 e Tab S10 |
| [ARM · armeabi-v7a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.3/CoreMusic-1.14.3-armeabi-v7a.apk) | 98.3 MiB | Aparelhos com Android ARM de 32 bits |
| [x86-64](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.3/CoreMusic-1.14.3-x86_64.apk) | 110.6 MiB | Emuladores e dispositivos Android x86 de 64 bits |


[Verificar a integridade dos quatro APKs com SHA-256](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.3/SHA256SUMS.txt)

Esta distribuição é para Android. Não há IPA de distribuição para iPhone ou iPad nesta versão.

## Verificação

A versão 1.14.3 (build 26) passou por todos os testes automatizados de CoreMotion, layout do player, CoreRadio, descoberta, temas e atualizador OTA, além da verificação da assinatura V2 dos quatro APKs.

| Identificação | Valor |
| --- | --- |
| Pacote | `com.localfold.localfold_player` |
| SHA-256 do APK universal | `4a08c4bd3510fe853045322df378d183ed062e86901e0f8cc83f987b4bcfe597` |
| SHA-256 do certificado | `918ccc8da02711957c1f00fb193ef4748264649d51423363ca62e19d891d3f0c` |

Para conferir o APK universal no macOS, salve o APK e o arquivo de verificação na mesma pasta e execute nela `shasum -a 256 -c CoreMusic-1.14.3.apk.sha256`. O resultado esperado é `CoreMusic-1.14.3.apk: OK`.
