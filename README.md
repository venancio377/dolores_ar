# Dolores AR: turismo con realidad aumentada

App turística con GPS, brújula, cámara, trigonometría, modelos 3D y pasaporte turístico para Dolores Hidalgo.

**Autor:** Jonathan Venancio Aguilar Hernandez  
**Materia:** Desarrollo Móvil Integral · UTNG  
**Basado en:** Manual paso a paso con TDD del Prof. Anastacio Rodríguez García

## Descripción

Para esta actividad armé "Dolores AR", una app turística que usa el GPS, la brújula y la cámara para mostrar los lugares históricos de Dolores Hidalgo que están alrededor del usuario. Se armó con TDD, empezando por la matemática: distancia entre dos puntos, rumbo, y si un lugar cae dentro del campo de visión de la cámara.

El proyecto va en capas (dominio en Dart puro, datos y presentación). Los lugares se muestran con modelos 3D (`model_viewer_plus`) y el pasaporte turístico lleva el registro de los sitios visitados. Todo lo que es cálculo se prueba sin teléfono; solo la cámara, el GPS y la brújula necesitan dispositivo real.

## Estructura del proyecto

```text
dolores_ar/
  lib/
    main.dart
  lib/datos/
    fuentes_reales.dart  fuentes_simuladas.dart
  lib/dominio/
    catalogo.dart  excepciones.dart  fuentes.dart  geo.dart  geo.dart  geo.dart  lugar.dart  motor_ar.dart  pasaporte.dart
  lib/presentacion/
    ar_viewmodel.dart  fondo_camara.dart  pantalla_ar.dart  pantalla_inicio.dart  pantalla_modelo3d.dart
  test/
    ar_viewmodel_test.dart  ayudas_geo.dart  geo_test.dart  geo_test.dart  geo_test.dart  motor_ar_test.dart  pasaporte_test.dart
```

## Cómo correrlo

Todo esto se corre desde la terminal de Visual Studio Code, parado en la carpeta de la app. El repo trae solo el código (`lib/`, `test/` y `pubspec.yaml`), por eso el primer paso es generar la plataforma Android:

```bash
flutter create .
flutter pub get
flutter test
flutter run
```

`flutter create .` no pisa el código de `lib/`; solo agrega las carpetas `android/`, `ios/` y las demás que faltan. Si `flutter pub get` se queja de alguna versión, borra esa línea del `pubspec.yaml` y mete el paquete con `flutter pub add`, que siempre elige una versión compatible.

### Configuración de Android

En `android/app/src/main/AndroidManifest.xml`, dentro de `<manifest>` y fuera de `<application>`:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.CAMERA"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-feature android:name="android.hardware.camera" android:required="false"/>
```

Para iOS, en `ios/Runner/Info.plist` van `NSCameraUsageDescription` y `NSLocationWhenInUseUsageDescription` con el texto de por qué se usan la cámara y la ubicación (el manual trae las frases). El APK es solo para Android, así que esto aplica si algún día la corres en iPhone.

La brújula y el GPS no sirven en el emulador de forma confiable. Para ver de verdad el radar y la cámara usa un teléfono físico.

## Generar el APK para el teléfono

Ya con la configuración de Android lista, desde la misma carpeta:

```bash
flutter build apk
```

El archivo queda en `build\app\outputs\flutter-apk\app-release.apk`. Lo pasas al teléfono (cable USB, Drive o como prefieras), lo abres y aceptas instalar apps de origen desconocido. Igual, con el teléfono conectado y la depuración USB activa, puedes correrla directo con `flutter run`.

## Capturas de la app funcionando

Capturas tomadas en el celular con la app corriendo:

<img src="capturas/app/app_1.jpg" alt="Pantalla de inicio con los lugares del recorrido" width="240">

## Pruebas con TDD, ronda por ronda

Cada ronda sigue el ciclo del manual: primero la prueba falla en rojo porque el código todavía no existe, luego se escribe lo mínimo para que pase en verde y al final se ordena sin romper nada.

### Ronda 1. ¿A qué distancia está? (Haversine)

**Código:** `lib/dominio/geo.dart`

**Pruebas:** `test/ayudas_geo.dart`, `test/geo_test.dart`

```bash
flutter test test/ayudas_geo.dart
```

```bash
flutter test test/geo_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 1 en rojo](capturas/fases/fase_01_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 1 en verde](capturas/fases/fase_01_verde.png)

### Ronda 2. ¿Hacia dónde queda? Rumbo y ángulos

**Código:** `lib/dominio/geo.dart`

**Pruebas:** `test/geo_test.dart`

```bash
flutter test test/geo_test.dart
```

### Ronda 3. De ángulo a pantalla: el campo de visión

**Código:** `lib/dominio/geo.dart`, `lib/dominio/lugar.dart`, `lib/dominio/catalogo.dart`

**Pruebas:** `test/geo_test.dart`

```bash
flutter test test/geo_test.dart
```

### Ronda 4. El motor de realidad aumentada

**Código:** `lib/dominio/motor_ar.dart`

**Pruebas:** `test/motor_ar_test.dart`

```bash
flutter test test/motor_ar_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 4 en rojo](capturas/fases/fase_04_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 4 en verde](capturas/fases/fase_04_verde.png)

### Ronda 5. El pasaporte turístico (gamificación)

**Código:** `lib/dominio/pasaporte.dart`

**Pruebas:** `test/pasaporte_test.dart`

```bash
flutter test test/pasaporte_test.dart
```

### Ronda 6. Fuentes de datos y el ViewModel

**Código:** `lib/dominio/fuentes.dart`, `lib/dominio/excepciones.dart`, `lib/presentacion/ar_viewmodel.dart`, `lib/datos/fuentes_reales.dart`, `lib/datos/fuentes_simuladas.dart`

**Pruebas:** `test/ar_viewmodel_test.dart`

```bash
flutter test test/ar_viewmodel_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 6 en rojo](capturas/fases/fase_06_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 6 en verde](capturas/fases/fase_06_verde.png)

### Ronda 7. La pantalla de realidad aumentada

**Código:** `lib/presentacion/fondo_camara.dart`, `lib/presentacion/pantalla_ar.dart`, `lib/presentacion/pantalla_inicio.dart`, `lib/main.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 8. RA de superficie: modelo 3D en tu espacio

**Código:** `lib/presentacion/pantalla_modelo3d.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Suite completa en verde

Al terminar todas las rondas corrí `flutter test` sobre el proyecto completo y pasaron todas las pruebas.

![Suite de pruebas completa en verde, con el nombre del autor](capturas/flutter_test_final.png)

![Todas las pruebas en verde, corridas con --concurrency=1](capturas/fases/fase_final_verde.png)

## Nota

El código está tal cual viene en el manual. Lo único que cambié fue la sangría, que venía con espacios especiales del Word y rompe el YAML y Dart.
