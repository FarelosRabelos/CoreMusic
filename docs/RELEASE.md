# CoreMusic 1.14.2 para Android

Requer Android 7.0 ou superior. Quem já usa as versões **1.12.0** a **1.14.1** pode atualizar direto pelo app em **Configurações → Avançado → Atualizações do CoreMusic** (ou em **Sobre**).

## Novidades da 1.14.2

- **Streaming, Rádio e Clipes muito mais rápidos**: removida a causa dos atrasos de 12–20 s (`ANDROID_VR` 403 e competição de `yt-dlp` em segundo plano), priorizando **`ANDROID` → `IOS`** com **Opus/WebM** em ~280 ms, prioridade total de CPU/rede para o player ativo e fim do buffer duplo ao abrir clipes.
- **CoreRadio instantânea**: inicia imediatamente pela primeira faixa compatível (0 ms para baixadas ou 1 busca rápida online) enquanto expande a fila em segundo plano.
- **Animações nativas `CoreMotion`**: novas animações de sintonia da CoreRadio no player, ondas de carregamento (`CoreWave`), equalizador vivo na faixa ativa (`CorePlaying`) e indicador suave de buffer no botão Play/Pause.
- **Carrosséis *edge-to-edge* na Home e Biblioteca**: removido o recorte lateral que deixava bordas pretas cortando os cartões na esquerda e na direita.

## Qual APK escolher?

Instale apenas um arquivo. Todos são da versão 1.14.2, build 25, com a mesma assinatura. Se não souber a arquitetura do aparelho, escolha **Universal**.

| Download | Tamanho | Indicado para |
| --- | ---: | --- |
| [Universal](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.2/CoreMusic-1.14.2.apk) | 236.2 MiB | Android com ARM de 32 ou 64 bits ou x86-64 |
| [ARM64 · arm64-v8a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.2/CoreMusic-1.14.2-arm64-v8a.apk) | 105.9 MiB | Celulares e tablets ARM de 64 bits, incluindo Galaxy Z Fold6 e Tab S10 |
| [ARM · armeabi-v7a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.2/CoreMusic-1.14.2-armeabi-v7a.apk) | 98.3 MiB | Aparelhos com Android ARM de 32 bits |
| [x86-64](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.2/CoreMusic-1.14.2-x86_64.apk) | 110.6 MiB | Emuladores e dispositivos Android x86 de 64 bits |


[Verificar a integridade dos quatro APKs com SHA-256](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.14.2/SHA256SUMS.txt)

Esta distribuição é para Android. Não há IPA de distribuição para iPhone ou iPad nesta versão.

## Verificação

A versão 1.14.2 (build 25) passou por 32 testes automatizados de CoreMotion, layout do player, CoreRadio, descoberta, temas e atualizador OTA, além da verificação da assinatura V2 dos quatro APKs.

| Identificação | Valor |
| --- | --- |
| Pacote | `com.localfold.localfold_player` |
| SHA-256 do APK universal | `9c7db53f7adb9f1e8395bd15de8962f2b87ea2bdeb22562e6ae2552b565e5ec3` |
| SHA-256 do certificado | `918ccc8da02711957c1f00fb193ef4748264649d51423363ca62e19d891d3f0c` |

Para conferir o APK universal no macOS, salve o APK e o arquivo de verificação na mesma pasta e execute nela `shasum -a 256 -c CoreMusic-1.14.2.apk.sha256`. O resultado esperado é `CoreMusic-1.14.2.apk: OK`.
