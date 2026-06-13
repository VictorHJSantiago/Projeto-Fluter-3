<div align="center">

<img src="https://storage.googleapis.com/cms-storage-bucket/0dbfcc7a59cd1cf16282.png" alt="Flutter Logo" width="110" />

# 📱 Proyecto Flutter 3 — Contador Stateful

**Un proyecto de demostración fundamental que explora los conceptos centrales de**
**`StatefulWidget` y la gestión de estado con `setState()` en Flutter.**

<br>

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Material Design](https://img.shields.io/badge/Material%20Design-757575?style=for-the-badge&logo=materialdesign&logoColor=white)
![Status](https://img.shields.io/badge/Estado-Completo_(Demo)-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/Licencia-MIT-blue?style=for-the-badge)
![PRs](https://img.shields.io/badge/PRs-Welcome-ff69b4?style=for-the-badge)

<br>

### 🌐 Choose Language / Selecione o idioma / Elija el idioma

[![English](https://img.shields.io/badge/ENGLISH-README.MD-blue?style=for-the-badge)](./README.md)
[![Português](https://img.shields.io/badge/PORTUGU%C3%8AS-README__PT.MD-green?style=for-the-badge)](./README_PT.md)
[![Español](https://img.shields.io/badge/ESPA%C3%91OL-CURRENT-yellow?style=for-the-badge)](./README_ES.md)

</div>

---

## 📖 Sobre el Proyecto

> Este repositorio contiene la aplicación **"Contador"** — el punto de partida estándar de Flutter, reimaginado como una **lección fundamental** sobre la diferencia entre Widgets sin estado (Stateless) y con estado (Stateful).

El objetivo central es demostrar cómo la **UI (Interfaz de Usuario)** puede reaccionar y reconstruirse dinámicamente en respuesta a una interacción del usuario, modificando un dato interno — el **estado** de la aplicación.

Simple en apariencia, poderoso en los conceptos que enseña. Además del código en sí, este README documenta el proyecto siguiendo un **proceso ligero de ingeniería de software** (requisitos, casos de uso, matriz de trazabilidad, SRS y diagramas UML), sirviendo también como referencia didáctica de análisis y diseño de software.

---

<details>
<summary>📚 <b>Tabla de Contenidos</b> (clic para expandir)</summary>

- [✨ Conceptos Principales](#-conceptos-principales)
- [🛠️ Stack Tecnológico](#️-stack-tecnológico)
- [📋 1. Requisitos](#-1-requisitos)
  - [1.1 Requisitos Funcionales (RF)](#11-requisitos-funcionales-rf)
  - [1.2 Requisitos No Funcionales (RNF)](#12-requisitos-no-funcionales-rnf)
  - [1.3 Reglas de Negocio (RN)](#13-reglas-de-negocio-rn)
  - [1.4 Requisitos de Dominio](#14-requisitos-de-dominio)
  - [1.5 Requisitos de Datos](#15-requisitos-de-datos)
  - [1.6 Requisitos de Interfaz](#16-requisitos-de-interfaz)
- [🎯 2. Casos de Uso](#-2-casos-de-uso)
- [🔗 3. Matriz de Trazabilidad de Requisitos](#-3-matriz-de-trazabilidad-de-requisitos)
- [📄 4. Documento de Especificación de Requisitos de Software (SRS)](#-4-documento-de-especificación-de-requisitos-de-software-srs)
- [🗺️ 5. Diagramas UML y Estructurales](#️-5-diagramas-uml-y-estructurales)
  - [5.1 Diagrama de Casos de Uso](#51-diagrama-de-casos-de-uso)
  - [5.2 Diagrama de Clases](#52-diagrama-de-clases)
  - [5.3 Diagrama de Secuencia](#53-diagrama-de-secuencia)
  - [5.4 Diagrama de Actividades](#54-diagrama-de-actividades)
  - [5.5 Diagrama de Máquina de Estados](#55-diagrama-de-máquina-de-estados)
  - [5.6 Diagrama de Componentes](#56-diagrama-de-componentes)
- [🏗️ 6. Diagrama de Arquitectura y Diagrama de Flujo](#️-6-diagrama-de-arquitectura-y-diagrama-de-flujo)
- [🔑 El Corazón del Estado — Análisis del Código](#-el-corazón-del-estado--análisis-del-código)
- [🚀 Primeros Pasos](#-primeros-pasos)
- [📂 Estructura de Archivos](#-estructura-de-archivos)
- [🤝 Cómo Contribuir](#-cómo-contribuir)
- [👨‍💻 Autor](#-autor)
- [📄 Licencia](#-licencia)

</details>

---

## ✨ Conceptos Principales

> Este proyecto demuestra los pilares de la arquitectura reactiva de Flutter de forma clara y progresiva.

| Concepto | Clase / Método | Descripción |
|:---------|:---------------:|:----------|
| 🧱 **StatelessWidget** | `MyApp` | Widget inmutable — sus propiedades no cambian después de su creación. Ideal para la estructura estática de la aplicación. |
| 🔄 **StatefulWidget** | `MyHomePage` | Widget que mantiene un **estado mutable** a lo largo del tiempo (ej.: el valor del contador). |
| 📦 **State Object** | `_MyHomePageState` | Objeto que almacena la información mutable — la variable `_counter`. |
| ⚡ **setState()** | `setState()` | Función vital que **notifica a Flutter** sobre cambios de estado, activando el método `build()` para redibujar la UI. |
| 🌳 **Árbol de Widgets** | `Scaffold → AppBar → Center → Column → Text` | Estructura jerárquica que define el diseño visual de la pantalla. |
| 👆 **Interactividad** | `onPressed` | Captura eventos del usuario en el `FloatingActionButton` para activar la lógica de negocio. |

---

## 🛠️ Stack Tecnológico

> Tecnologías minimalistas, pero fundamentales — elegidas para mantener el enfoque total en los conceptos de estado.

| Tecnología | Función en el Proyecto |
|:-----------|:------------------|
| **Flutter 3** | UI Toolkit de Google para construir apps nativas multiplataforma (Android, iOS, Web, Desktop). |
| **Dart** | Lenguaje de programación moderno, optimizado para el desarrollo de UI reactiva. |
| **setState()** | Método nativo de Flutter para gestionar el **estado local** del widget. |
| **Material Design** | Biblioteca de componentes visuales: `Scaffold`, `AppBar`, `FloatingActionButton`. |
| **Flutter SDK** | Herramientas de compilación para Android, iOS, Web, Linux, macOS y Windows. |

---

## 📋 1. Requisitos

<details>
<summary>▶ Clic para expandir los <b>Requisitos</b> (Funcionales, No Funcionales, Reglas de Negocio, Dominio, Datos, Interfaz)</summary>

### 1.1 Requisitos Funcionales (RF)

| ID | Requisito | Prioridad |
|:---|:------------|:--------:|
| **RF01** | El sistema debe inicializar y mostrar un valor de contador comenzando en `0`. | Alta |
| **RF02** | El sistema debe incrementar el valor del contador exactamente en `1` cada vez que el usuario active el control de incremento (FloatingActionButton). | Alta |
| **RF03** | El sistema debe mostrar el valor actual del contador en tiempo real, centrado en la pantalla principal. | Alta |
| **RF04** | El sistema debe mostrar una barra superior (`AppBar`) con el título de la aplicación. | Media |
| **RF05** | El sistema debe proporcionar un tooltip en el control de incremento describiendo su acción. | Baja |
| **RF06** | El sistema debe reconstruir y redibujar automáticamente la UI cada vez que cambie el estado del contador. | Alta |

### 1.2 Requisitos No Funcionales (RNF)

| ID | Categoría | Requisito |
|:---|:----------|:------------|
| **RNF01** | Portabilidad | La aplicación debe ejecutarse en Android, iOS, Web, Windows, Linux y macOS desde una única base de código. |
| **RNF02** | Usabilidad | La UI debe seguir las directrices de Material Design para mantener la consistencia visual. |
| **RNF03** | Rendimiento | Las actualizaciones de estado deben reflejarse en pantalla dentro de un único frame (≈16ms / 60fps). |
| **RNF04** | Mantenibilidad | El código debe usar null-safety de Dart y seguir las reglas de lint definidas en `analysis_options.yaml`. |
| **RNF05** | Compatibilidad | La aplicación debe estar dirigida a Flutter SDK 3.x con una versión compatible de Dart SDK. |

### 1.3 Reglas de Negocio (RN)

| ID | Regla |
|:---|:-----|
| **RN01** | El contador **siempre comienza en `0`** cuando se inicia la aplicación. |
| **RN02** | El contador **solo puede incrementarse**; no existe acción de decremento o reinicio en esta versión. |
| **RN03** | El contador **no tiene un límite superior definido**, más allá del valor máximo del tipo `int` de Dart. |
| **RN04** | El valor del contador es **volátil** — no se persiste y vuelve a `0` cada vez que se reinicia la aplicación. |

### 1.4 Requisitos de Dominio

| ID | Requisito |
|:---|:------------|
| **RDOM01** | La entidad central del dominio es el **Contador**, representado como un valor entero (`_counter`) mantenido por el objeto `State`. |
| **RDOM02** | El modelo de dominio sigue el **patrón State** reactivo de Flutter: configuración inmutable (`Widget`) + datos mutables (`State`). |
| **RDOM03** | No existen entidades de dominio externas (usuarios, sesiones, persistencia) — es un único ciclo de interacción autocontenido. |

### 1.5 Requisitos de Datos

| ID | Requisito |
|:---|:------------|
| **RDATO01** | El único dato gestionado por la aplicación es `_counter: int`. |
| **RDATO02** | El ciclo de vida del dato está restringido al tiempo de vida en memoria del objeto `_MyHomePageState`; no se utiliza base de datos, archivo ni almacenamiento de red. |
| **RDATO03** | No se requiere validación de datos, ya que el contador es controlado internamente y nunca recibe entrada externa o digitada. |

### 1.6 Requisitos de Interfaz

| ID | Requisito |
|:---|:------------|
| **RI01** | La pantalla principal debe contener una `AppBar` que muestre la propiedad `title` pasada a `MyHomePage`. |
| **RI02** | La pantalla principal debe contener una `Column` centrada con dos widgets `Text`: una etiqueta estática y el valor dinámico del contador (estilo: `headlineMedium`). |
| **RI03** | La pantalla principal debe contener un `FloatingActionButton` posicionado según los valores predeterminados de Material Design, con un ícono de "agregar" y un tooltip "Incrementar". |
| **RI04** | Todo el texto de la interfaz debe proporcionarse mediante cadenas literales de Dart (sin archivos externos de i18n en esta versión). |

</details>

---

## 🎯 2. Casos de Uso

<details>
<summary>▶ Clic para expandir los <b>Casos de Uso</b></summary>

| ID | Nombre | Actor | Descripción |
|:---|:-----|:------|:------------|
| **UC01** | Iniciar Aplicación | Usuario | El usuario inicia la app; el sistema inicializa el estado y renderiza la UI inicial con el contador en 0. |
| **UC02** | Incrementar Contador | Usuario | El usuario toca el botón flotante para aumentar el contador en uno. |

### UC01 — Iniciar Aplicación

- **Actor:** Usuario
- **Precondiciones:** La app está instalada/disponible en una plataforma soportada.
- **Flujo principal:**
  1. El usuario abre la aplicación.
  2. `main()` llama a `runApp(MyApp())`.
  3. `MyApp` construye un `MaterialApp` que contiene `MyHomePage`.
  4. `createState()` inicializa `_counter = 0`.
  5. `build()` renderiza el `Scaffold` con el contador en `0`.
- **Postcondiciones:** La UI muestra `"0"`.

### UC02 — Incrementar Contador

- **Actor:** Usuario
- **Precondiciones:** La app está en ejecución y el UC01 se completó.
- **Flujo principal:**
  1. El usuario toca el `FloatingActionButton`.
  2. `onPressed` activa `_incrementCounter()`.
  3. `setState()` incrementa `_counter`.
  4. El framework llama a `build()` nuevamente.
  5. La UI muestra el nuevo valor.
- **Flujo alternativo:** Ninguno.
- **Postcondiciones:** El contador mostrado es igual al valor anterior + 1.

</details>

---

## 🔗 3. Matriz de Trazabilidad de Requisitos

<details>
<summary>▶ Clic para expandir la <b>Matriz de Trazabilidad</b></summary>

| Requisito | Descripción | Caso de Uso | Diagrama(s) Relacionado(s) | Método de Verificación |
|:------------|:-------------|:--------:|:--------------------|:---------------------|
| RF01 | Contador inicial = 0 | UC01 | Secuencia, Máquina de Estados | Test de widget |
| RF02 | Incremento al tocar | UC02 | Secuencia, Actividades, Clases | Test de widget (`widget_test.dart`) |
| RF03 | Visualización del valor del contador | UC01, UC02 | Componentes, Clases | Inspección visual / test de widget |
| RF04 | AppBar con título | UC01 | Componentes | Inspección visual |
| RF05 | Tooltip en el FAB | UC02 | Componentes | Inspección visual |
| RF06 | Reconstrucción de la UI al cambiar el estado | UC02 | Secuencia, Máquina de Estados, Actividades | Test de widget |
| RNF01 | Soporte multiplataforma | UC01 | Componentes, Arquitectura | Build manual por plataforma |
| RNF02 | Cumplimiento de Material Design | UC01, UC02 | Componentes | Inspección visual |
| RNF03 | Actualización de estado a 60fps | UC02 | Secuencia | Profiling de rendimiento |
| RN01 | El contador inicia en 0 | UC01 | Máquina de Estados | Test de widget |
| RN02 | El contador solo se incrementa | UC02 | Actividades | Revisión de código |

</details>

---

## 📄 4. Documento de Especificación de Requisitos de Software (SRS)

<details>
<summary>▶ Clic para expandir el <b>Resumen del SRS</b> (estilo IEEE 830)</summary>

### 4.1 Introducción

- **Propósito:** Definir el comportamiento funcional y no funcional de la app de demostración "Contador Stateful".
- **Alcance:** Una aplicación Flutter de pantalla única que demuestra `StatefulWidget` y `setState()`.
- **Definiciones:** *RF* = Requisito Funcional, *RNF* = Requisito No Funcional, *RN* = Regla de Negocio, *FAB* = Floating Action Button.
- **Referencias:** [Documentación de Flutter](https://docs.flutter.dev), [Guías de Material Design](https://m3.material.io).

### 4.2 Descripción General

- **Perspectiva del producto:** Aplicación educativa independiente, sin sistemas o APIs externas.
- **Funciones del producto:** Mostrar e incrementar un contador entero en memoria (ver [§1.1](#11-requisitos-funcionales-rf)).
- **Características de los usuarios:** Usuarios finales / estudiantes que aprenden gestión de estado en Flutter — no se requiere conocimiento técnico especial para operar la app.
- **Restricciones:** Debe ejecutarse en las plataformas listadas en [§1.2 RNF01](#12-requisitos-no-funcionales-rnf); construida con Flutter 3.x / Dart.
- **Suposiciones y dependencias:** Depende únicamente del Flutter SDK; no se requieren paquetes de terceros (`pubspec.yaml` no tiene dependencias externas).

### 4.3 Requisitos Específicos

Todos los requisitos específicos están detallados en la [Sección 1 — Requisitos](#-1-requisitos) (Funcionales, No Funcionales, Reglas de Negocio, Dominio, Datos e Interfaz).

### 4.4 Verificación

Los requisitos de comportamiento se verifican mediante el test de widget ubicado en `test/widget_test.dart`, que valida que el contador inicia en `0` y se incrementa a `1` después de tocar el `FloatingActionButton`.

</details>

---

## 🗺️ 5. Diagramas UML y Estructurales

<details>
<summary>▶ Clic para expandir los <b>Diagramas UML y Estructurales</b> (renderizados con Mermaid)</summary>

### 5.1 Diagrama de Casos de Uso

```mermaid
graph LR
    User((👤 Usuario))
    subgraph "Counter App"
        UC1([Iniciar Aplicación])
        UC2([Incrementar Contador])
    end
    User --> UC1
    User --> UC2
    UC2 -. extends .-> UC1
```

### 5.2 Diagrama de Clases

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

### 5.3 Diagrama de Secuencia

```mermaid
sequenceDiagram
    actor Usuario
    participant FAB as FloatingActionButton
    participant State as _MyHomePageState
    participant Flutter as Flutter Framework

    Usuario->>FAB: onPressed (toque)
    FAB->>State: _incrementCounter()
    State->>State: setState(() => _counter++)
    State->>Flutter: markNeedsBuild()
    Flutter->>State: build(context)
    State-->>Flutter: árbol de widgets actualizado
    Flutter-->>Usuario: renderiza la UI actualizada
```

### 5.4 Diagrama de Actividades

```mermaid
flowchart TD
    A([Inicio]) --> B[La app inicia, _counter = 0]
    B --> C[Muestra Scaffold con el contador]
    C --> D{¿El usuario tocó el FAB?}
    D -- Sí --> E[_incrementCounter se ejecuta]
    E --> F[setState actualiza _counter]
    F --> G[build reconstruye el árbol de widgets]
    G --> C
    D -- No --> C
```

### 5.5 Diagrama de Máquina de Estados

```mermaid
stateDiagram-v2
    [*] --> Creado : createState()
    Creado --> Inactivo : initState()
    Inactivo --> Actualizando : _incrementCounter()
    Actualizando --> Inactivo : setState() completado / build()
    Inactivo --> Descartado : dispose()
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
    Column --> Text1["Text: etiqueta estática"]
    Column --> Text2["Text: valor del contador"]
    Scaffold --> FAB[FloatingActionButton]
```

</details>

---

## 🏗️ 6. Diagrama de Arquitectura y Diagrama de Flujo

<details>
<summary>▶ Clic para expandir el <b>Diagrama de Arquitectura y Diagrama de Flujo</b></summary>

### 6.1 Visión General de la Arquitectura

La app sigue una **arquitectura reactiva ligera "View + State"** — un análogo simplificado de MVC, donde el objeto `State` desempeña tanto el rol de *Controller* (manejo de eventos) como de *Model* (almacenamiento de datos).

```mermaid
graph TD
    subgraph View
        Build["build() — árbol de widgets"]
    end
    subgraph "State / Controller"
        StateObj[_MyHomePageState]
        Handler[_incrementCounter]
    end
    subgraph Model
        Counter["_counter : int"]
    end

    User((Usuario)) -->|toque| Handler
    Handler --> Counter
    Handler --> StateObj
    StateObj -->|setState| Build
    Counter --> Build
    Build -->|renderiza| User
```

### 6.2 Diagrama de Flujo de la Aplicación

```mermaid
flowchart TD
    Start([main]) --> Run["runApp(MyApp())"]
    Run --> Build1["MyApp.build → MaterialApp"]
    Build1 --> Home[MyHomePage]
    Home --> CreateState["createState() → _MyHomePageState"]
    CreateState --> BuildUI["build() → Scaffold UI"]
    BuildUI --> Wait{Espera interacción}
    Wait -->|Toque en FAB| Increment[_incrementCounter]
    Increment --> SetState[setState]
    SetState --> BuildUI
    Wait -->|App cerrada| End([Fin])
```

</details>

---

## 🔑 El Corazón del Estado — Análisis del Código

> Toda la lógica interactiva reside en `lib/main.dart`. El flujo de datos es simple, directo y poderoso.

```dart
// 1. El StatefulWidget declara que posee estado mutable
class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key, required this.title});
  final String title;

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

// 2. El State Object almacena y gestiona el dato mutable
class _MyHomePageState extends State<MyHomePage> {
  int _counter = 0; // ← EL ESTADO: el dato que puede cambiar

  void _incrementCounter() {
    setState(() {
      // 3. setState() notifica a Flutter y dispara el rebuild de la UI
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    // 4. build() se llama de nuevo, mostrando el nuevo valor de _counter
    return Scaffold(
      appBar: AppBar(title: Text(widget.title)),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            const Text('Has presionado el botón esta cantidad de veces:'),
            Text(
              '$_counter', // ← El estado se refleja aquí
              style: Theme.of(context).textTheme.headlineMedium,
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _incrementCounter, // ← Evento del usuario
        tooltip: 'Incrementar',
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

**Flujo resumido:**

```
👆 El usuario presiona el botón
        ↓
⚡ Se llama a _incrementCounter()
        ↓
📦 setState() incrementa _counter
        ↓
🔄 Flutter llama a build() nuevamente
        ↓
🖥️ La UI se redibuja con el nuevo valor
```

---

## 🚀 Primeros Pasos

### 📋 Requisitos Previos

| Requisito | Detalle |
|:----------|:--------|
| **Flutter SDK** | Versión **3.x.x o superior**, instalada y configurada en el `PATH`. |
| **Editor de Código** | Se recomienda **VS Code** (con la extensión de Flutter) o **Android Studio**. |
| **Dispositivo/Emulador** | Android, iOS, Chrome (web) o Desktop, configurado y en ejecución. |

---

### 🔧 Paso a Paso

**1. Clona el repositorio:**

```bash
git clone https://github.com/VictorHJesusSantiago/projeto-flutter-1.git
cd projeto-flutter-1
```

**2. Instala las dependencias:**

```bash
# Este proyecto no tiene dependencias externas,
# pero este es el comando estándar de Flutter:
flutter pub get
```

**3. Verifica tu entorno Flutter:**

```bash
flutter doctor
```

**4. Ejecuta la aplicación:**

```bash
# En el dispositivo predeterminado (emulador o físico)
flutter run

# Específicamente en Chrome (Web)
flutter run -d chrome

# Listar todos los dispositivos disponibles
flutter devices
```

---

### 🛰️ Plataformas Soportadas

| Plataforma | Comando | Estado |
|:-----------|:--------|:------:|
| 🤖 **Android** | `flutter run -d android` | ✅ Soportado |
| 🍎 **iOS** | `flutter run -d ios` | ✅ Soportado |
| 🌐 **Web (Chrome)** | `flutter run -d chrome` | ✅ Soportado |
| 🪟 **Windows** | `flutter run -d windows` | ✅ Soportado |
| 🐧 **Linux** | `flutter run -d linux` | ✅ Soportado |
| 🍏 **macOS** | `flutter run -d macos` | ✅ Soportado |

---

## 📂 Estructura de Archivos

```plaintext
projeto-flutter-1/
│
├── 📁 android/                    # ⚙️  Configuración y código nativo de Android
├── 📁 ios/                        # ⚙️  Configuración y código nativo de iOS
├── 📁 linux/                      # ⚙️  Configuración nativa de Linux
├── 📁 macos/                      # ⚙️  Configuración nativa de macOS
├── 📁 windows/                    # ⚙️  Configuración nativa de Windows
├── 📁 web/                        # ⚙️  Configuración nativa de Web
│
├── 📁 lib/
│   └── 📄 main.dart               # ✨ PUNTO DE ENTRADA — Toda la lógica de la app
│
├── 📁 test/
│   └── 📄 widget_test.dart        # 🧪 Test de widget predeterminado de Flutter
│
├── 📄 pubspec.yaml                # 📦 Metadatos, dependencias y assets del proyecto
├── 📄 analysis_options.yaml       # 🔍 Reglas de lint de Dart
└── 📄 .gitignore                  # 🚫 Archivos ignorados por Git
```

---

## 🤝 Cómo Contribuir

> ¡Las contribuciones hacen que la comunidad open-source sea un lugar increíble para aprender y crecer! Cualquier mejora es muy apreciada.

| Paso | Acción | Comando |
|:-----:|:-----|:--------|
| 1️⃣ | **Fork** | Crea un fork del repositorio en tu propia cuenta. |
| 2️⃣ | **Branch** | Crea tu rama de funcionalidad. | `git checkout -b feature/NuevaFuncionalidad` |
| 3️⃣ | **Commit** | Guarda tus cambios con un mensaje claro. | `git commit -m 'feat: Agrega NuevaFuncionalidad'` |
| 4️⃣ | **Push** | Sube la rama al repositorio remoto. | `git push origin feature/NuevaFuncionalidad` |
| 5️⃣ | **Pull Request** | Abre un PR detallando los cambios realizados. | — |

<div align="center">

<br>

**Si este proyecto te fue útil para tus estudios, ¡deja una ⭐️ en el repositorio!**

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

## 📄 Licencia

<div align="center">

Este proyecto está distribuido bajo la **Licencia MIT**.
Consulta el archivo [`LICENSE`](./LICENSE) en el repositorio para más información.

![License](https://img.shields.io/badge/Licencia-MIT-blue?style=for-the-badge)

</div>

---

<div align="center">

*Hecho con 💙 y Flutter por **Victor H. J. Santiago***

</div>
