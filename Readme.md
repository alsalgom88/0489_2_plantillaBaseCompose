# 📱 Plantilla Base Android Compose

Proyecto base de Android creado con **Android Studio** utilizando **Jetpack Compose** como sistema de interfaz declarativa.  
Sirve como punto de partida para prácticas y proyectos modernos de desarrollo Android.

---

## 🧩 Información del proyecto

- **Nombre:** plantillaBaseCompose
- **Lenguaje:** Kotlin
- **UI:** Jetpack Compose
- **Tema:** Material 3
- **IDE:** Android Studio
- **SDK mínimo:** API 21+
- **Arquitectura:** ComponentActivity + Composables

---

## 📂 Estructura del proyecto

```text
app/
 ├─ manifests/
 │   └─ AndroidManifest.xml
 │
 ├─ kotlin-java/
 │   └─ com.example.plantillabasecompose/
 │       ├─ MainActivity.kt
 │       └─ ui.theme/
 │           ├─ Color.kt
 │           ├─ Theme.kt
 │           └─ Type.kt
 │
 ├─ res/
 │   ├─ drawable/
 │   │   ├─ ic_launcher_background.xml
 │   │   └─ ic_launcher_foreground.xml
 │   ├─ mipmap/
 │   ├─ values/
 │   │   ├─ colors.xml
 │   │   ├─ strings.xml
 │   │   └─ themes.xml
 │   └─ xml/
 │       ├─ backup_rules.xml
 │       └─ data_extraction_rules.xml
 │
 └─ Gradle Scripts/
````

---

## 🧭 Componentes principales

### 🔹 MainActivity

* Extiende de `ComponentActivity`
* Usa `setContent {}` para definir la UI
* Aplica el tema personalizado del proyecto
* Carga la pantalla principal mediante un composable

### 🔹 Composable `PantallaPrincipal`

* Función composable principal
* Ejemplo de:

  * Estado con `remember` y `mutableStateOf`
  * Layout `Column`
  * Modificadores (`padding`, `fillMaxSize`, alineación)
  * Texto dinámico

---

## ⚙️ Tecnologías usadas

* Kotlin
* Jetpack Compose
* Material 3
* State management (`remember`)
* Gradle Kotlin DSL (`.kts`)

---

## ▶️ Ejecución del proyecto

1. Abrir el proyecto en **Android Studio**
2. Esperar a que finalice la sincronización de Gradle
3. Seleccionar emulador o dispositivo físico
4. Ejecutar con **Run ▶**

---

## 🧪 Uso educativo

Proyecto diseñado como **plantilla base** para:

* DAM / DAW
* Introducción a Jetpack Compose
* Comparar UI declarativa vs XML
* Prácticas de layouts y estado
* Aprender Material Design moderno

---

## 🚀 Posibles ampliaciones

* Navegación con `NavHost`
* Múltiples pantallas composables
* ViewModel + StateFlow
* Animaciones
* Consumo de APIs REST
* Comparativa con XML (proyecto híbrido)

---

## 🧑‍💻 Autor

* **Autor:** *Alejandro*
* **Curso:** DAM / DAW
* **Módulo:** Programació multimèdia / Android
* **Centro:** *El puig castellar*

---

## 📄 Licencia

Proyecto de uso educativo.
Libre para modificar y reutilizar con fines formativos.

---

## Posada en marxa

| Component | Versió configurada |
|---|---|
| Android SDK (target) | 36 |
| Android SDK mínim | 24 |
| Kotlin | 2.0.21 |
| Android Gradle Plugin | 8.13.2 |
| Gradle Wrapper | 8.13 |

1. Clona el repositori amb `git clone https://github.com/alsalgom88/0489_2_plantillaBaseCompose.git`.
2. Obre la carpeta del projecte amb Android Studio.
3. Instal·la l’SDK indicat i sincronitza el projecte amb Gradle. Utilitza un JDK compatible amb l’Android Gradle Plugin.
4. Selecciona un emulador o dispositiu compatible i executa la configuració `app`.

Per comprovar la compilació des del directori arrel:

```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

A Windows, substitueix `./gradlew` per `gradlew.bat`. Les versions provenen dels fitxers de configuració del repositori; la compilació s’ha de verificar localment.

## Estructura i bones pràctiques

- `app/src/main/`: codi i recursos de l’aplicació.
- `app/build.gradle.kts`: configuració del mòdul Android.
- `gradle/libs.versions.toml`: catàleg de dependències.
- No pugis credencials, claus de signatura ni configuracions locals amb dades personals.

## Recursos relacionats

Consulta la [col·lecció de projectes del mòdul 0489](https://github.com/alsalgom88?tab=repositories&q=0489) i la [documentació oficial d’Android](https://developer.android.com/).
