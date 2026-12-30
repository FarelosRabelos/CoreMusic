# CoreMusic 1.12.0 para Android

Requer Android 7.0 ou superior. Abra o APK no telefone ou tablet e conceda acesso às músicas na primeira execução.

## Qual APK escolher?

Instale apenas um arquivo. Todos são da versão 1.12.0, build 21, com a mesma assinatura. Se não souber a arquitetura do aparelho, escolha **Universal**.

| Download | Tamanho | Indicado para |
| --- | ---: | --- |
| [Universal](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.12.0/CoreMusic-1.12.0.apk) | 237.4 MiB | Android com ARM de 32 ou 64 bits ou x86-64 |
| [ARM64 · arm64-v8a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.12.0/CoreMusic-1.12.0-arm64-v8a.apk) | 107.2 MiB | Celulares e tablets ARM de 64 bits, incluindo Galaxy Z Fold6 e Tab S10 |
| [ARM · armeabi-v7a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.12.0/CoreMusic-1.12.0-armeabi-v7a.apk) | 99.7 MiB | Aparelhos com Android ARM de 32 bits |
| [x86-64](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.12.0/CoreMusic-1.12.0-x86_64.apk) | 112.0 MiB | Emuladores e dispositivos Android x86 de 64 bits |


[Verificar a integridade dos quatro APKs com SHA-256](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.12.0/SHA256SUMS.txt)

Esta distribuição é para Android. Não há IPA de distribuição para iPhone ou iPad nesta versão.

## Novidades da 1.12.0

- **Ícones temáticos do aplicativo**: 8 variantes de ícone (*Grafite, Coral, Meia-Noite, Esmeralda, Âmbar, Ametista, Claro Azul e Claro Estúdio*) com proporção nativa de Adaptive Icon no Android e suporte a ícone monocromático (Material You), selecionáveis em **Configurações → Aparência**.
- **Descoberta expandida para novos artistas**: as seções *Publicações recentes*, *Álbuns para explorar* e *Para você* agora combinam seus artistas favoritos com artistas novos/desconhecidos descobertos por faixas relacionadas, colaboradores inéditos e gêneros da sua biblioteca.
- **Atualizações OTA pelo GitHub Releases**: o próprio CoreMusic verifica novas versões em **Configurações → Avançado** e **Sobre** (além de checagem silenciosa a cada 24h), seleciona automaticamente o APK da arquitetura do aparelho, valida a integridade **SHA-256** e inicia o instalador do Android.

## Celulares dobráveis e tablets

O CoreMusic adapta a biblioteca, o miniplayer e os controles à largura da tela. Em dobráveis como o Galaxy Z Fold, a navegação inferior da tela externa dá lugar ao menu lateral quando há espaço na tela interna.

## Verificação

A versão 1.12.0 (build 21) passou pelos testes automatizados de descoberta, catálogo e atualizador OTA, além da verificação de assinatura dos quatro APKs. Esses testes não cobrem a disponibilidade de serviços online externos nem todos os modelos de aparelho.

| Identificação | Valor |
| --- | --- |
| Pacote | `com.localfold.localfold_player` |
| SHA-256 do APK universal | `28d4dacd1b84612da0fe1e9fe71033f26c4ef415fe66884d2c373c008d2b4172` |
| SHA-256 do certificado | `918ccc8da02711957c1f00fb193ef4748264649d51423363ca62e19d891d3f0c` |

Para conferir o APK universal no macOS, salve o APK e o arquivo de verificação na mesma pasta e execute nela `shasum -a 256 -c CoreMusic-1.12.0.apk.sha256`. O resultado esperado é `CoreMusic-1.12.0.apk: OK`.
