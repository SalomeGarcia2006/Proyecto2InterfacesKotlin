# Plan de Corrección de Errores - Proyecto P2

Este plan detalla las acciones necesarias para solucionar los errores de compilación y configuración detectados en el proyecto.

## Problemas Detectados

1.  **Recursos Faltantes:** Faltan los archivos `ic_home.xml`, `ic_favorite.xml` y `ic_account_box.xml` en `res/drawable`.
2.  **Configuración de Gradle Errónea:**
    *   `compileSdk` utiliza una sintaxis incorrecta (`release(37)`).
    *   Falta la versión para la dependencia `material3-adaptive-navigation-suite` en `libs.versions.toml`.
3.  **Errores en `MainActivity.kt`:**
    *   Importaciones no resueltas debido a la falta de configuración en Gradle.
    *   Error de contexto en la llamada a `Icon` dentro de `navigationSuiteItems`.

## Cambios Propuestos

### Gradle y Configuración

#### [MODIFY] [libs.versions.toml](file:///C:/ADSO/p2/gradle/libs.versions.toml)
Añadir la versión `1.4.0` para la biblioteca adaptive navigation suite.

#### [MODIFY] [app/build.gradle.kts](file:///C:/ADSO/p2/app/build.gradle.kts)
Corregir `compileSdk` y utilizar el alias de la biblioteca definida en el catálogo.

### Recursos (Drawables)

#### [NEW] [ic_home.xml](file:///C:/ADSO/p2/app/src/main/res/drawable/ic_home.xml)
Crear el icono de inicio.

#### [NEW] [ic_favorite.xml](file:///C:/ADSO/p2/app/src/main/res/drawable/ic_favorite.xml)
Crear el icono de favoritos.

#### [NEW] [ic_account_box.xml](file:///C:/ADSO/p2/app/src/main/res/drawable/ic_account_box.xml)
Crear el icono de perfil.

### Código Fuente

#### [MODIFY] [MainActivity.kt](file:///C:/ADSO/p2/app/src/main/java/com/example/p2/MainActivity.kt)
Corregir la sintaxis de `NavigationSuiteScaffold` y asegurar que las llamadas a composables sean válidas.

---

## Plan de Verificación

### Pruebas Automatizadas
*   Ejecutar `./gradlew :app:assembleDebug` para verificar que el proyecto compila correctamente.

### Verificación Manual
*   Desplegar la aplicación en un emulador o dispositivo para confirmar que la navegación funciona y los iconos se visualizan.
