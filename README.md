<div align="center">

<img src="assets/images/icon.png" alt="Ícone do aplicativo Zoo Bauru" width="140">

# Zoo Bauru

**O mapa interativo do Zoológico Municipal de Bauru, na palma da mão.**

Explore o mapa, toque em um animal, conheça suas curiosidades e ouça o som que ele faz.

![Flutter](https://img.shields.io/badge/Flutter-%E2%89%A5%203.27-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%E2%89%A5%203.7.2-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-02520D?style=for-the-badge&logo=android&logoColor=white)
![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-CDD400?style=for-the-badge)

[Sobre](#sobre) •
[Funcionalidades](#funcionalidades) •
[Animais](#animais) •
[Como executar](#como-executar) •
[Estrutura](#estrutura-do-projeto) •
[Equipe](#equipe)

</div>

<br>

<table align="center">
  <tr>
    <td align="center"><img src="assets/animals_images/onca%20pintada.jpg" alt="Onça-pintada" width="190" height="140"><br><sub><b>Onça-pintada</b></sub></td>
    <td align="center"><img src="assets/animals_images/Tucano.jpg" alt="Tucano" width="190" height="140"><br><sub><b>Tucano</b></sub></td>
    <td align="center"><img src="assets/animals_images/mico_leao_dourado.jpg" alt="Mico-leão-dourado" width="190" height="140"><br><sub><b>Mico-leão-dourado</b></sub></td>
  </tr>
</table>

## Sobre

O **Zoo Bauru** é um aplicativo Android feito em Flutter para aproximar o público do Zoológico Municipal de Bauru (SP). Ele reúne o mapa do parque, fichas ilustradas dos animais e a história do zoológico, e busca incentivar o turismo local, a conscientização ambiental e o respeito à vida animal.

O projeto foi desenvolvido por estudantes de **Ciência da Computação do UNISAGRADO**, na disciplina de Desenvolvimento de Software, com apoio da Coordenadoria de Extensão e colaboração da equipe do Zoo Bauru.

## Funcionalidades

<img src="assets/images/fundo_comecar.png" alt="Mapa do Zoológico Municipal de Bauru usado no aplicativo" width="250" align="right">

- 🗺️ **Mapa interativo:** arraste e amplie em até 5x para explorar o parque.
- 📍 **30 marcadores:** cada emoji no mapa abre a ficha de um animal.
- 🐾 **26 fichas de animais:** foto, curiosidades, espécie, status de conservação e tamanho.
- 🔊 **Sons dos animais:** um áudio para cada ficha.
- 🔗 **Ver mais:** atalho para o artigo do animal na Wikipédia.
- 🏛️ **História do zoológico:** das obras, em 1977, aos dias de hoje.

As fichas, fotos e sons ficam dentro do aplicativo e **funcionam sem internet**. Apenas o botão "Ver mais" precisa de conexão.

> [!NOTE]
> O aplicativo não contém todos os animais do zoológico, e alguns podem não estar em sua localização exata no mapa.

<br clear="right">

## Animais

<details open>
<summary><b>🐒 Mamíferos (14)</b></summary>

| Animal | Espécie | Grupo no aplicativo |
| :--- | :--- | :--- |
| Alpaca | *Vicugna pacos* | Camelídeos |
| Babuíno-sagrado | *Papio hamadryas* | Primatas Africanos |
| Canguru | *Macropus rufus* | Canguru |
| Cervo-dama | *Dama dama* | Cervídeos |
| Furão | *Mustela putorius furo* | Pequenos Mamíferos |
| Guariba | *Alouatta* sp. | Grandes Primatas Brasileiros |
| Irara | *Eira barbara* | Irara |
| Lobo-guará | *Chrysocyon brachyurus* | Lobo-Guará |
| Macaco-prego | *Sapajus apella* | Pequenos Primatas Brasileiros |
| Mico-leão-de-cara-dourada | *Leontopithecus chrysomelas* | Grandes Primatas Brasileiros |
| Mico-leão-dourado | *Leontopithecus rosalia* | Grandes Primatas Brasileiros |
| Onça-pintada | *Panthera onca* | Grandes Felinos |
| Ouriço-cacheiro | *Coendou* spp. | Ouriço |
| Tamanduá-mirim | *Tamandua tetradactyla* | Tamanduá |

</details>

<details>
<summary><b>🦜 Aves (11)</b></summary>

| Animal | Espécie | Grupo no aplicativo |
| :--- | :--- | :--- |
| Casuar | *Casuarius casuarius* | Aves Ratitas |
| Cisne-negro | *Cygnus atratus* | Aves Marinhas |
| Gralha | *Cyanocorax yucatanicus* | Pequenas Aves |
| Grou-coroado | *Balearica regulorum* | Grou-Coroado |
| Guará | *Eudocimus ruber* | Aves Ribeirinhas |
| Jandaia-verdadeira | *Aratinga jandaya* | Pequenos Psitacídeos |
| Papagaio-campeiro | *Amazona ochrocephala* | Grandes Psitacídeos |
| Pavão-arlequim | *Pavo cristatus* (mutação) | Pavão |
| Suindara | *Tyto furcata* | Corujas |
| Tucano | *Ramphastos toco* | Ramphastídeos |
| Urubu-rei | *Sarcoramphus papa* | Aves de Rapina |

</details>

<details>
<summary><b>🐍 Répteis (1)</b></summary>

| Animal | Espécie | Grupo no aplicativo |
| :--- | :--- | :--- |
| Jiboia | *Boa constrictor* | Répteis |

</details>

## Tecnologias

| Tecnologia | Uso no projeto |
| :--- | :--- |
| [Flutter](https://flutter.dev) e [Dart](https://dart.dev) | Interface e lógica do aplicativo |
| [audioplayers](https://pub.dev/packages/audioplayers) | Reprodução dos sons dos animais |
| [url_launcher](https://pub.dev/packages/url_launcher) | Abertura dos artigos da Wikipédia |
| [flutter_launcher_icons](https://pub.dev/packages/flutter_launcher_icons) | Geração do ícone do aplicativo |

## Como executar

### Pré-requisitos

- [Flutter](https://docs.flutter.dev/get-started/install) com Dart 3.7.2 ou superior
- Android Studio ou Android SDK, com o NDK `27.0.12077973`
- Um celular Android com depuração USB ativada, ou um emulador

Execute `flutter doctor` para conferir se o ambiente está pronto.

### 1. Clone o repositório e instale as dependências

```bash
git clone https://github.com/MuriloMoretto/Aplicativo_ZooBauru.git
cd Aplicativo_ZooBauru
flutter pub get
```

### 2. Configure a assinatura

O Gradle lê os dados de assinatura em `android/key.properties`, que não é versionado por segurança. Se você ainda não tem uma keystore, crie uma:

```bash
keytool -genkey -v -keystore android/app/upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```

Depois, crie o arquivo `android/key.properties`:

```properties
storePassword=SUA_SENHA
keyPassword=SUA_SENHA
keyAlias=upload
storeFile=upload-keystore.jks
```

> [!WARNING]
> Nunca envie a keystore nem o `key.properties` para o repositório. O `.gitignore` do projeto já ignora os dois.

### 3. Execute

```bash
flutter run
```

Para gerar o APK de distribuição:

```bash
flutter build apk --release
```

O arquivo é criado em `build/app/outputs/flutter-apk/app-release.apk`.

## Estrutura do projeto

```text
Aplicativo_ZooBauru/
├── android/                    # Projeto nativo Android
├── assets/
│   ├── animals_images/         # Fotos dos animais
│   ├── fonts/                  # Fontes Bangers e Chewy
│   ├── images/                 # Mapa, ícone, fundo e logotipos
│   └── sounds/                 # Sons dos animais
├── lib/
│   ├── main.dart               # Ponto de entrada
│   ├── background_widget.dart  # Fundo compartilhado entre telas
│   └── screens/
│       ├── home_screen.dart    # Menu inicial
│       ├── tela_comecar.dart   # Mapa interativo e marcadores
│       ├── tela_historia.dart  # História do zoológico
│       ├── tela_sobre.dart     # Sobre o aplicativo
│       ├── tela_creditos.dart  # Créditos
│       └── telas_animais/      # Uma tela para cada animal
└── pubspec.yaml                # Dependências e assets
```

## Sobre o zoológico

O Parque Zoológico de Bauru foi inaugurado em **24 de agosto de 1980** e ocupa uma área de 20 hectares, ao lado do Jardim Botânico Municipal. Além de cuidar do plantel, recebe animais silvestres resgatados pela Polícia Ambiental e pelo Corpo de Bombeiros, que voltam à natureza quando estão aptos.

Para planejar sua visita, acesse [zoobauru.com.br](https://www.zoobauru.com.br).

## Equipe

**Desenvolvimento**

- Carlos Eduardo Rodrigues Silva
- Daniel Lucarelli Cerri
- Melck Silva de Oliveira Nascimento
- Murilo Moretto Marques ([@MuriloMoretto](https://github.com/MuriloMoretto))
- Vinícius dos Santos

**Orientação**

- Prof. Dr. Elvio Gilberto da Silva

**Colaboração**

- Prof. Dr. João Marcelo Ribeiro Soares
- Júlia Pitta, Zoo Bauru
- Aline Pereira, Zoo Bauru

<br>

<div align="center">

<img src="assets/images/Ciencia_da_Computacao%20UNISAGRADO.jpg" alt="Ciência da Computação UNISAGRADO" height="70">
&nbsp;&nbsp;
<img src="assets/images/coordenadoria-de-extensao.jpg" alt="Coordenadoria de Extensão UNISAGRADO" height="70">

<br><br>

Feito com 💚 em Bauru, SP

</div>
