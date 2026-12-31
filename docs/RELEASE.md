# CoreMusic 1.14.1 para Android

Requer Android 7.0 ou superior. Quem já usa as versões **1.12.0**, **1.13.0** ou **1.14.0** pode atualizar direto pelo app em **Configurações → Avançado → Atualizações do CoreMusic** (ou em **Sobre**).

## Novidades da 1.14.1

- **Pré-buffer real das próximas 5 faixas online**: além de resolver a URL antecipadamente, o app agora pré-carrega o áudio completo em cache LRU (até 100 MB) em ordem de prioridade (+1 → +5, 1 por vez para não disputar banda no 4G/5G), deixando a troca de músicas praticamente instantânea.
- **Carregamento online muito mais rápido**: cliente rápido `ANDROID_VR` com memorização do cliente preferencial, pool exclusivo de pré-aquecimento, caminho só-áudio no fallback (`yt-dlp` sem probes desnecessários de vídeo) e conexões HTTP *keep-alive* na busca, catálogo e CoreRadio.
- **Tela Início instantânea**: *Publicações recentes*, *Álbuns para explorar* e *Para você* abrem imediatamente do cache salvo em disco e atualizam silenciosamente em segundo plano.
- **Pré-carregamento inteligente de capas e telas**: capas das próximas 5 músicas pré-carregadas e pré-aquecimento automático em Álbuns, Artistas, Início e resultados da Busca.
- **Gerenciamento do cache de pré-carregamento**: veja o espaço usado e limpe com um toque em **Configurações → Dados e rede**.

## Qual APK escolher?

Instale apenas um arquivo. Todos são da versão 1.14.1, build 24, com a mesma assinatura. Se não souber a arquitetura do aparelho, escolha **Universal**.

| Download | Tamanho | Indicado para |
| --- | ---: | --- |
| [Universal](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.1/CoreMusic-1.14.1.apk) | 236.1 MiB | Android com ARM de 32 ou 64 bits ou x86-64 |
| [ARM64 · arm64-v8a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.1/CoreMusic-1.14.1-arm64-v8a.apk) | 105.8 MiB | Celulares e tablets ARM de 64 bits, incluindo Galaxy Z Fold6 e Tab S10 |
| [ARM · armeabi-v7a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.1/CoreMusic-1.14.1-armeabi-v7a.apk) | 98.3 MiB | Aparelhos com Android ARM de 32 bits |
| [x86-64](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.1/CoreMusic-1.14.1-x86_64.apk) | 110.6 MiB | Emuladores e dispositivos Android x86 de 64 bits |


[Verificar a integridade dos quatro APKs com SHA-256](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.1/SHA256SUMS.txt)

Esta distribuição é para Android. Não há IPA de distribuição para iPhone ou iPad nesta versão.

## Verificação

A versão 1.14.1 (build 24) passou por 353 testes automatizados de CoreRadio, descoberta, reprodução, fila, navegação, temas e atualizador OTA, além da verificação da assinatura V2 dos quatro APKs.

| Identificação | Valor |
| --- | --- |
| Pacote | `com.localfold.localfold_player` |
| SHA-256 do APK universal | `d3e668e5ccbad128d54de38ad431af01c8dc90b7c8c71f30eca5905c6825d7a0` |
| SHA-256 do certificado | `918ccc8da02711957c1f00fb193ef4748264649d51423363ca62e19d891d3f0c` |

Para conferir o APK universal no macOS, salve o APK e o arquivo de verificação na mesma pasta e execute nela `shasum -a 256 -c CoreMusic-1.14.1.apk.sha256`. O resultado esperado é `CoreMusic-1.14.1.apk: OK`.
