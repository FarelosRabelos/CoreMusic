# CoreMusic 1.11.0 para Android

Requer Android 7.0 ou superior. Abra o APK no telefone ou tablet e conceda acesso às músicas na primeira execução.

## Qual APK escolher?

Instale apenas um arquivo. Todos são da versão 1.11.0, build 20, com a mesma assinatura. Se não souber a arquitetura do aparelho, escolha **Universal**.

| Download | Tamanho | Indicado para |
| --- | ---: | --- |
| [Universal](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.11.0/CoreMusic-1.11.0.apk) | 235.6 MiB | Android com ARM de 32 ou 64 bits ou x86-64 |
| [ARM64 · arm64-v8a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.11.0/CoreMusic-1.11.0-arm64-v8a.apk) | 105.5 MiB | Celulares e tablets ARM de 64 bits, incluindo Galaxy Z Fold6 e Tab S10 |
| [ARM · armeabi-v7a](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.11.0/CoreMusic-1.11.0-armeabi-v7a.apk) | 97.9 MiB | Aparelhos com Android ARM de 32 bits |
| [x86-64](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.11.0/CoreMusic-1.11.0-x86_64.apk) | 110.3 MiB | Emuladores e dispositivos Android x86 de 64 bits |


[Verificar a integridade dos quatro APKs com SHA-256](https://github.com/FarelosRabelos/CoreMusic/releases/download/v1.11.0/SHA256SUMS.txt)

Esta distribuição é para Android. Não há IPA de distribuição para iPhone ou iPad nesta versão.

## Celulares dobráveis e tablets

O CoreMusic adapta a biblioteca, o miniplayer e os controles à largura da tela. Em dobráveis como o Galaxy Z Fold, a navegação inferior da tela externa dá lugar ao menu lateral quando há espaço na tela interna.

## Novidades no carro

- Acesse a biblioteca, favoritas, playlists e álbuns pelo Android Auto.
- Peça músicas por voz e controle a fila compartilhada com o celular.
- Consulte a biblioteca remota enquanto o Bridge estiver conectado.
- Navegue por listas grandes em páginas e consulte até 50 adições recentes em ordem de data.

O vídeo continua no celular. A integração com uma central física ainda aguarda validação. A instalação externa à loja pode afetar a visibilidade do app no Android Auto.

## Verificação

A versão 1.11.0 (build 20) passou por 33 testes automatizados de catálogo, busca, fila e CoreMix. A assinatura do APK foi verificada. Esses testes não cobrem a disponibilidade de serviços online externos nem todos os modelos de aparelho.

| Identificação | Valor |
| --- | --- |
| Pacote | `com.localfold.localfold_player` |
| SHA-256 do APK universal | `aa392ae3e2f9d0d3479ea170d3e6e62e329cd3894a32a39ca5e13f5a1c491b45` |
| SHA-256 do certificado | `918ccc8da02711957c1f00fb193ef4748264649d51423363ca62e19d891d3f0c` |

Para conferir o APK universal no macOS, salve o APK e o arquivo de verificação na mesma pasta e execute nela `shasum -a 256 -c CoreMusic-1.11.0.apk.sha256`. O resultado esperado é `CoreMusic-1.11.0.apk: OK`.
