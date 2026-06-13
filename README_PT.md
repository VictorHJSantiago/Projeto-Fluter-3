<div align="center">

<img src="https://storage.googleapis.com/cms-storage-bucket/0dbfcc7a59cd1cf16282.png" alt="Flutter Logo" width="110" />

# 📱 Projeto Flutter 3 — Contador Stateful

**Um projeto de demonstração fundamental que explora os conceitos centrais de**
**`StatefulWidget` e gestão de estado com `setState()` no Flutter.**

<br>

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Material Design](https://img.shields.io/badge/Material%20Design-757575?style=for-the-badge&logo=materialdesign&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completo_(Demo)-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/Licença-MIT-blue?style=for-the-badge)
![PRs](https://img.shields.io/badge/PRs-Welcome-ff69b4?style=for-the-badge)

<br>

### 🌐 Choose Language / Selecione o idioma / Elija el idioma

[![English](https://img.shields.io/badge/ENGLISH-README.MD-blue?style=for-the-badge)](./README.md)
[![Português](https://img.shields.io/badge/PORTUGU%C3%8AS-CURRENT-green?style=for-the-badge)](./README_PT.md)
[![Español](https://img.shields.io/badge/ESPA%C3%91OL-README__ES.MD-yellow?style=for-the-badge)](./README_ES.md)

</div>

---

## 📖 Sobre o Projeto

> Este repositório contém o aplicativo **"Contador"** — o ponto de partida padrão do Flutter, reimaginado como uma **lição fundamental** sobre a diferença entre Widgets Estáticos e Widgets com Estado.

O objetivo central é demonstrar como a **UI (Interface do Usuário)** pode reagir e ser reconstruída dinamicamente em resposta a uma interação do usuário, alterando um dado interno — o **estado** da aplicação.

Simples na aparência, poderoso nos conceitos que ensina. Além do código em si, este README documenta o projeto seguindo um **processo leve de engenharia de software** (requisitos, casos de uso, matriz de rastreabilidade, SRS e diagramas UML), servindo também como referência didática de análise e projeto de software.

---

<details>
<summary>📚 <b>Sumário</b> (clique para expandir)</summary>

- [✨ Conceitos Principais](#-conceitos-principais)
- [🛠️ Pilha de Tecnologias](#️-pilha-de-tecnologias)
- [📋 1. Requisitos](#-1-requisitos)
  - [1.1 Requisitos Funcionais (RF)](#11-requisitos-funcionais-rf)
  - [1.2 Requisitos Não Funcionais (RNF)](#12-requisitos-não-funcionais-rnf)
  - [1.3 Regras de Negócio (RN)](#13-regras-de-negócio-rn)
  - [1.4 Requisitos de Domínio](#14-requisitos-de-domínio)
  - [1.5 Requisitos de Dados](#15-requisitos-de-dados)
  - [1.6 Requisitos de Interface](#16-requisitos-de-interface)
- [🎯 2. Casos de Uso](#-2-casos-de-uso)
- [🔗 3. Matriz de Rastreabilidade de Requisitos](#-3-matriz-de-rastreabilidade-de-requisitos)
- [📄 4. Documento de Especificação de Requisitos de Software (SRS)](#-4-documento-de-especificação-de-requisitos-de-software-srs)
- [🗺️ 5. Diagramas UML & Estruturais](#️-5-diagramas-uml--estruturais)
  - [5.1 Diagrama de Casos de Uso](#51-diagrama-de-casos-de-uso)
  - [5.2 Diagrama de Classes](#52-diagrama-de-classes)
  - [5.3 Diagrama de Sequência](#53-diagrama-de-sequência)
  - [5.4 Diagrama de Atividades](#54-diagrama-de-atividades)
  - [5.5 Diagrama de Máquina de Estados](#55-diagrama-de-máquina-de-estados)
  - [5.6 Diagrama de Componentes](#56-diagrama-de-componentes)
- [🏗️ 6. Diagrama de Arquitetura & Fluxograma](#️-6-diagrama-de-arquitetura--fluxograma)
- [🔑 O Coração do Estado — Análise do Código](#-o-coração-do-estado--análise-do-código)
- [🚀 Começando (Getting Started)](#-começando-getting-started)
- [📂 Estrutura de Arquivos](#-estrutura-de-arquivos)
- [🤝 Como Contribuir](#-como-contribuir)
- [👨‍💻 Autor](#-autor)
- [📄 Licença](#-licença)

</details>

---

## ✨ Conceitos Principais

> Este projeto demonstra os pilares da arquitetura reativa do Flutter de forma clara e progressiva.

| Conceito | Classe / Método | Descrição |
|:---------|:---------------:|:----------|
| 🧱 **StatelessWidget** | `MyApp` | Widget imutável — suas propriedades não mudam após a criação. Ideal para estrutura estática da aplicação. |
| 🔄 **StatefulWidget** | `MyHomePage` | Widget que mantém um **estado mutável** ao longo do tempo (ex: o número do contador). |
| 📦 **State Object** | `_MyHomePageState` | Objeto que armazena a informação mutável — a variável `_counter`. |
| ⚡ **setState()** | `setState()` | Função vital que **notifica o Flutter** sobre mudanças de estado, acionando o método `build()` para redesenhar a UI. |
| 🌳 **Árvore de Widgets** | `Scaffold → AppBar → Center → Column → Text` | Estrutura hierárquica que define o layout visual da tela. |
| 👆 **Interatividade** | `onPressed` | Captura eventos do usuário no `FloatingActionButton` para acionar a lógica de negócio. |

---

## 🛠️ Pilha de Tecnologias

> Tecnologias minimalistas, mas fundamentais — escolhidas para manter o foco total nos conceitos de estado.

| Tecnologia | Função no Projeto |
|:-----------|:------------------|
| **Flutter 3** | UI Toolkit da Google para construção de apps nativas multiplataforma (Android, iOS, Web, Desktop). |
| **Dart** | Linguagem de programação moderna, otimizada para desenvolvimento de UI reativa. |
| **setState()** | Método nativo do Flutter para gerenciamento de **estado local** do widget. |
| **Material Design** | Biblioteca de componentes visuais: `Scaffold`, `AppBar`, `FloatingActionButton`. |
| **Flutter SDK** | Ferramentas de compilação para Android, iOS, Web, Linux, macOS e Windows. |

---

## 📋 1. Requisitos

<details>
<summary>▶ Clique para expandir os <b>Requisitos</b> (Funcionais, Não Funcionais, Regras de Negócio, Domínio, Dados, Interface)</summary>

### 1.1 Requisitos Funcionais (RF)

| ID | Requisito | Prioridade |
|:---|:------------|:--------:|
| **RF01** | O sistema deve inicializar e exibir um valor de contador começando em `0`. | Alta |
| **RF02** | O sistema deve incrementar o valor do contador em exatamente `1` cada vez que o usuário acionar o controle de incremento (FloatingActionButton). | Alta |
| **RF03** | O sistema deve exibir o valor atual do contador em tempo real, centralizado na tela principal. | Alta |
| **RF04** | O sistema deve exibir uma barra superior (`AppBar`) mostrando o título da aplicação. | Média |
| **RF05** | O sistema deve fornecer uma dica (tooltip) no controle de incremento descrevendo sua ação. | Baixa |
| **RF06** | O sistema deve reconstruir e redesenhar automaticamente a UI sempre que o estado do contador mudar. | Alta |

### 1.2 Requisitos Não Funcionais (RNF)

| ID | Categoria | Requisito |
|:---|:----------|:------------|
| **RNF01** | Portabilidade | A aplicação deve executar em Android, iOS, Web, Windows, Linux e macOS a partir de uma única base de código. |
| **RNF02** | Usabilidade | A UI deve seguir as diretrizes do Material Design para consistência visual. |
| **RNF03** | Desempenho | As atualizações de estado devem ser refletidas na tela dentro de um único frame (≈16ms / 60fps). |
| **RNF04** | Manutenibilidade | O código deve usar null-safety do Dart e seguir as regras de lint definidas em `analysis_options.yaml`. |
| **RNF05** | Compatibilidade | A aplicação deve ter como alvo o Flutter SDK 3.x com uma versão compatível do Dart SDK. |

### 1.3 Regras de Negócio (RN)

| ID | Regra |
|:---|:-----|
| **RN01** | O contador **sempre começa em `0`** quando a aplicação é iniciada. |
| **RN02** | O contador pode **apenas ser incrementado**; não há ação de decremento ou reset nesta versão. |
| **RN03** | O contador **não possui limite superior definido**, além do valor máximo do tipo `int` do Dart. |
| **RN04** | O valor do contador é **volátil** — não é persistido e volta para `0` sempre que a aplicação é reiniciada. |

### 1.4 Requisitos de Domínio

| ID | Requisito |
|:---|:------------|
| **RDOM01** | A entidade central do domínio é o **Contador**, representado como um valor inteiro (`_counter`) mantido pelo objeto `State`. |
| **RDOM02** | O modelo de domínio segue o **padrão State** reativo do Flutter: configuração imutável (`Widget`) + dados mutáveis (`State`). |
| **RDOM03** | Não existem entidades de domínio externas (usuários, sessões, persistência) — trata-se de um único ciclo de interação autocontido. |

### 1.5 Requisitos de Dados

| ID | Requisito |
|:---|:------------|
| **RDADO01** | O único item de dado gerenciado pela aplicação é `_counter: int`. |
| **RDADO02** | O ciclo de vida do dado está restrito ao tempo de vida em memória do objeto `_MyHomePageState`; nenhum banco de dados, arquivo ou armazenamento de rede é utilizado. |
| **RDADO03** | Nenhuma validação de dados é necessária, pois o contador é controlado internamente e nunca recebe entrada externa/digitada. |

### 1.6 Requisitos de Interface

| ID | Requisito |
|:---|:------------|
| **RI01** | A tela principal deve conter uma `AppBar` exibindo a propriedade `title` passada para `MyHomePage`. |
| **RI02** | A tela principal deve conter uma `Column` centralizada com dois widgets `Text`: um rótulo estático e o valor dinâmico do contador (estilo: `headlineMedium`). |
| **RI03** | A tela principal deve conter um `FloatingActionButton` posicionado conforme os padrões do Material Design, com ícone de "adicionar" e tooltip "Incrementar". |
| **RI04** | Todo o texto da interface deve ser fornecido via strings literais do Dart (sem arquivos externos de i18n nesta versão). |

</details>

---

## 🎯 2. Casos de Uso

<details>
<summary>▶ Clique para expandir os <b>Casos de Uso</b></summary>

| ID | Nome | Ator | Descrição |
|:---|:-----|:------|:------------|
| **UC01** | Iniciar Aplicação | Usuário | O usuário inicia o app; o sistema inicializa o estado e renderiza a UI inicial com o contador em 0. |
| **UC02** | Incrementar Contador | Usuário | O usuário toca no botão flutuante para aumentar o contador em um. |

### UC01 — Iniciar Aplicação

- **Ator:** Usuário
- **Pré-condições:** O app está instalado/disponível em uma plataforma suportada.
- **Fluxo principal:**
  1. O usuário abre a aplicação.
  2. `main()` chama `runApp(MyApp())`.
  3. `MyApp` constrói um `MaterialApp` contendo `MyHomePage`.
  4. `createState()` inicializa `_counter = 0`.
  5. `build()` renderiza o `Scaffold` com o contador em `0`.
- **Pós-condições:** A UI exibe `"0"`.

### UC02 — Incrementar Contador

- **Ator:** Usuário
- **Pré-condições:** O app está em execução e o UC01 foi concluído.
- **Fluxo principal:**
  1. O usuário toca no `FloatingActionButton`.
  2. `onPressed` aciona `_incrementCounter()`.
  3. `setState()` incrementa `_counter`.
  4. O framework chama `build()` novamente.
  5. A UI exibe o novo valor.
- **Fluxo alternativo:** Nenhum.
- **Pós-condições:** O contador exibido é igual ao valor anterior + 1.

</details>

---

## 🔗 3. Matriz de Rastreabilidade de Requisitos

<details>
<summary>▶ Clique para expandir a <b>Matriz de Rastreabilidade</b></summary>

| Requisito | Descrição | Caso de Uso | Diagrama(s) Relacionado(s) | Método de Verificação |
|:------------|:-------------|:--------:|:--------------------|:---------------------|
| RF01 | Contador inicial = 0 | UC01 | Sequência, Máquina de Estados | Teste de widget |
| RF02 | Incremento ao toque | UC02 | Sequência, Atividades, Classes | Teste de widget (`widget_test.dart`) |
| RF03 | Exibição do valor do contador | UC01, UC02 | Componentes, Classes | Inspeção visual / teste de widget |
| RF04 | AppBar com título | UC01 | Componentes | Inspeção visual |
| RF05 | Tooltip no FAB | UC02 | Componentes | Inspeção visual |
| RF06 | Reconstrução da UI ao mudar o estado | UC02 | Sequência, Máquina de Estados, Atividades | Teste de widget |
| RNF01 | Suporte multiplataforma | UC01 | Componentes, Arquitetura | Build manual por plataforma |
| RNF02 | Conformidade com Material Design | UC01, UC02 | Componentes | Inspeção visual |
| RNF03 | Atualização de estado a 60fps | UC02 | Sequência | Profiling de desempenho |
| RN01 | Contador começa em 0 | UC01 | Máquina de Estados | Teste de widget |
| RN02 | Contador só incrementa | UC02 | Atividades | Revisão de código |

</details>

---

## 📄 4. Documento de Especificação de Requisitos de Software (SRS)

<details>
<summary>▶ Clique para expandir o <b>Resumo do SRS</b> (estilo IEEE 830)</summary>

### 4.1 Introdução

- **Propósito:** Definir o comportamento funcional e não funcional do app de demonstração "Contador Stateful".
- **Escopo:** Uma aplicação Flutter de tela única que demonstra `StatefulWidget` e `setState()`.
- **Definições:** *RF* = Requisito Funcional, *RNF* = Requisito Não Funcional, *RN* = Regra de Negócio, *FAB* = Floating Action Button.
- **Referências:** [Documentação do Flutter](https://docs.flutter.dev), [Diretrizes do Material Design](https://m3.material.io).

### 4.2 Descrição Geral

- **Perspectiva do produto:** Aplicação educacional independente, sem sistemas ou APIs externas.
- **Funções do produto:** Exibir e incrementar um contador inteiro em memória (ver [§1.1](#11-requisitos-funcionais-rf)).
- **Características dos usuários:** Usuários finais / estudantes aprendendo gerenciamento de estado no Flutter — nenhum conhecimento técnico especial é necessário para operar o app.
- **Restrições:** Deve executar nas plataformas listadas em [§1.2 RNF01](#12-requisitos-não-funcionais-rnf); construído com Flutter 3.x / Dart.
- **Suposições e dependências:** Depende apenas do Flutter SDK; nenhum pacote de terceiros é necessário (`pubspec.yaml` não possui dependências externas).

### 4.3 Requisitos Específicos

Todos os requisitos específicos estão detalhados na [Seção 1 — Requisitos](#-1-requisitos) (Funcionais, Não Funcionais, Regras de Negócio, Domínio, Dados e Interface).

### 4.4 Verificação

Os requisitos comportamentais são verificados pelo teste de widget localizado em `test/widget_test.dart`, que valida que o contador inicia em `0` e incrementa para `1` após um toque no `FloatingActionButton`.

</details>

---

## 🗺️ 5. Diagramas UML & Estruturais

<details>
<summary>▶ Clique para expandir os <b>Diagramas UML & Estruturais</b> (renderizados com Mermaid)</summary>

### 5.1 Diagrama de Casos de Uso

```mermaid
graph LR
    User((👤 Usuário))
    subgraph "Counter App"
        UC1([Iniciar Aplicação])
        UC2([Incrementar Contador])
    end
    User --> UC1
    User --> UC2
    UC2 -. extends .-> UC1
```

### 5.2 Diagrama de Classes

```mermaid
classDiagram
    class StatelessWidget
    class StatefulWidget
    class State~T~

    class MyApp {
        +build(BuildContext) Widget
    }
    class MyHomePage {
        +String title
        +createState() State
    }
    class _MyHomePageState {
        -int _counter
        +_incrementCounter() void
        +build(BuildContext) Widget
    }

    StatelessWidget <|-- MyApp
    StatefulWidget <|-- MyHomePage
    State <|-- _MyHomePageState
    MyHomePage --> _MyHomePageState : creates
    MyApp --> MyHomePage : contains
```

### 5.3 Diagrama de Sequência

```mermaid
sequenceDiagram
    actor Usuário
    participant FAB as FloatingActionButton
    participant State as _MyHomePageState
    participant Flutter as Flutter Framework

    Usuário->>FAB: onPressed (toque)
    FAB->>State: _incrementCounter()
    State->>State: setState(() => _counter++)
    State->>Flutter: markNeedsBuild()
    Flutter->>State: build(context)
    State-->>Flutter: árvore de widgets atualizada
    Flutter-->>Usuário: renderiza UI atualizada
```

### 5.4 Diagrama de Atividades

```mermaid
flowchart TD
    A([Início]) --> B[App inicia, _counter = 0]
    B --> C[Exibe Scaffold com o contador]
    C --> D{Usuário tocou no FAB?}
    D -- Sim --> E[_incrementCounter executa]
    E --> F[setState atualiza _counter]
    F --> G[build reconstrói a árvore de widgets]
    G --> C
    D -- Não --> C
```

### 5.5 Diagrama de Máquina de Estados

```mermaid
stateDiagram-v2
    [*] --> Criado : createState()
    Criado --> Ocioso : initState()
    Ocioso --> Atualizando : _incrementCounter()
    Atualizando --> Ocioso : setState() concluído / build()
    Ocioso --> Descartado : dispose()
    Descartado --> [*]
```

### 5.6 Diagrama de Componentes

```mermaid
graph TD
    main[main.dart] --> MyApp
    MyApp --> MaterialApp
    MaterialApp --> MyHomePage
    MyHomePage --> Scaffold
    Scaffold --> AppBar
    Scaffold --> Center
    Center --> Column
    Column --> Text1["Text: rótulo estático"]
    Column --> Text2["Text: valor do contador"]
    Scaffold --> FAB[FloatingActionButton]
```

</details>

---

## 🏗️ 6. Diagrama de Arquitetura & Fluxograma

<details>
<summary>▶ Clique para expandir o <b>Diagrama de Arquitetura & Fluxograma</b></summary>

### 6.1 Visão Geral da Arquitetura

O app segue uma **arquitetura reativa leve "View + State"** — um análogo simplificado do MVC, onde o objeto `State` desempenha o papel tanto de *Controller* (tratamento de eventos) quanto de *Model* (armazenamento de dados).

```mermaid
graph TD
    subgraph View
        Build["build() — árvore de widgets"]
    end
    subgraph "State / Controller"
        StateObj[_MyHomePageState]
        Handler[_incrementCounter]
    end
    subgraph Model
        Counter["_counter : int"]
    end

    User((Usuário)) -->|toque| Handler
    Handler --> Counter
    Handler --> StateObj
    StateObj -->|setState| Build
    Counter --> Build
    Build -->|renderiza| User
```

### 6.2 Fluxograma da Aplicação

```mermaid
flowchart TD
    Start([main]) --> Run["runApp(MyApp())"]
    Run --> Build1["MyApp.build → MaterialApp"]
    Build1 --> Home[MyHomePage]
    Home --> CreateState["createState() → _MyHomePageState"]
    CreateState --> BuildUI["build() → Scaffold UI"]
    BuildUI --> Wait{Aguarda interação}
    Wait -->|Toque no FAB| Increment[_incrementCounter]
    Increment --> SetState[setState]
    SetState --> BuildUI
    Wait -->|App encerrado| End([Fim])
```

</details>

---

## 🔑 O Coração do Estado — Análise do Código

> Toda a lógica interativa reside em `lib/main.dart`. O fluxo de dados é simples, direto e poderoso.

```dart
// 1. O StatefulWidget declara que possui estado mutável
class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key, required this.title});
  final String title;

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

// 2. O State Object armazena e gerencia o dado mutável
class _MyHomePageState extends State<MyHomePage> {
  int _counter = 0; // ← O ESTADO: o dado que pode mudar

  void _incrementCounter() {
    setState(() {
      // 3. setState() notifica o Flutter e dispara o rebuild da UI
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    // 4. build() é chamado novamente, exibindo o novo valor de _counter
    return Scaffold(
      appBar: AppBar(title: Text(widget.title)),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            const Text('Você pressionou o botão este número de vezes:'),
            Text(
              '$_counter', // ← O estado é refletido aqui
              style: Theme.of(context).textTheme.headlineMedium,
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _incrementCounter, // ← Evento do usuário
        tooltip: 'Incrementar',
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

**Fluxo resumido:**

```
👆 Usuário pressiona o botão
        ↓
⚡ _incrementCounter() é chamado
        ↓
📦 setState() incrementa _counter
        ↓
🔄 Flutter chama build() novamente
        ↓
🖥️ UI é redesenhada com o novo valor
```

---

## 🚀 Começando (Getting Started)

### 📋 Pré-requisitos

| Requisito | Detalhe |
|:----------|:--------|
| **Flutter SDK** | Versão **3.x.x ou superior** instalada e configurada no `PATH`. |
| **Editor de Código** | Recomenda-se **VS Code** (com extensão Flutter) ou **Android Studio**. |
| **Dispositivo/Emulador** | Android, iOS, Chrome (web) ou Desktop configurado e em execução. |

---

### 🔧 Passo a Passo

**1. Clone o repositório:**

```bash
git clone https://github.com/VictorHJesusSantiago/projeto-flutter-1.git
cd projeto-flutter-1
```

**2. Instale as dependências:**

```bash
# Este projeto não possui dependências externas,
# mas este é o comando padrão do Flutter:
flutter pub get
```

**3. Verifique o ambiente Flutter:**

```bash
flutter doctor
```

**4. Execute a aplicação:**

```bash
# Em dispositivo padrão (emulador ou físico)
flutter run

# Especificamente no Chrome (Web)
flutter run -d chrome

# Listar todos os dispositivos disponíveis
flutter devices
```

---

### 🛰️ Plataformas Suportadas

| Plataforma | Comando | Status |
|:-----------|:--------|:------:|
| 🤖 **Android** | `flutter run -d android` | ✅ Suportado |
| 🍎 **iOS** | `flutter run -d ios` | ✅ Suportado |
| 🌐 **Web (Chrome)** | `flutter run -d chrome` | ✅ Suportado |
| 🪟 **Windows** | `flutter run -d windows` | ✅ Suportado |
| 🐧 **Linux** | `flutter run -d linux` | ✅ Suportado |
| 🍏 **macOS** | `flutter run -d macos` | ✅ Suportado |

---

## 📂 Estrutura de Arquivos

```plaintext
projeto-flutter-1/
│
├── 📁 android/                    # ⚙️  Configuração e código nativo Android
├── 📁 ios/                        # ⚙️  Configuração e código nativo iOS
├── 📁 linux/                      # ⚙️  Configuração nativa Linux
├── 📁 macos/                      # ⚙️  Configuração nativa macOS
├── 📁 windows/                    # ⚙️  Configuração nativa Windows
├── 📁 web/                        # ⚙️  Configuração nativa Web
│
├── 📁 lib/
│   └── 📄 main.dart               # ✨ PONTO DE ENTRADA — Toda a lógica do app
│
├── 📁 test/
│   └── 📄 widget_test.dart        # 🧪 Teste de widget padrão do Flutter
│
├── 📄 pubspec.yaml                # 📦 Metadados, dependências e assets do projeto
├── 📄 analysis_options.yaml       # 🔍 Regras de linter do Dart
└── 📄 .gitignore                  # 🚫 Arquivos ignorados pelo Git
```

---

## 🤝 Como Contribuir

> Contribuições tornam a comunidade open-source um lugar incrível para aprender e crescer. Qualquer melhoria é muito apreciada!

| Passo | Ação | Comando |
|:-----:|:-----|:--------|
| 1️⃣ | **Fork** | Crie um fork do repositório para a sua conta. |
| 2️⃣ | **Branch** | Crie sua feature branch. | `git checkout -b feature/NovaFeature` |
| 3️⃣ | **Commit** | Salve suas alterações com mensagem clara. | `git commit -m 'feat: Adiciona NovaFeature'` |
| 4️⃣ | **Push** | Envie a branch para o repositório remoto. | `git push origin feature/NovaFeature` |
| 5️⃣ | **Pull Request** | Abra um PR detalhando as mudanças realizadas. | — |

<div align="center">

<br>

**Se este projeto foi útil para os seus estudos, deixe uma estrela ⭐️ no repositório!**

</div>

---

## 👨‍💻 Autor

<div align="center">

<br>

**Victor H. J. Santiago**

<br>

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/VictorHJesusSantiago)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/victor-henrique-de-jesus-santiago/)

</div>

---

## 📄 Licença

<div align="center">

Este projeto está distribuído sob a **Licença MIT**.
Consulte o arquivo [`LICENSE`](./LICENSE) no repositório para mais informações.

![License](https://img.shields.io/badge/Licença-MIT-blue?style=for-the-badge)

</div>

---

<div align="center">

*Feito com 💙 e Flutter por **Victor H. J. Santiago***

</div>
