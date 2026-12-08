# Visión AI 2.0 | Tecnología sin barreras

**Asistente de voz para la accesibilidad visual y la inclusión digital, desarrollado con Flutter y Dart.**

[![Flutter](https://img.shields.io/badge/Flutter-SDK-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-3.13.5%2B-0175C2?logo=dart&logoColor=white)](https://dart.dev/)
![Accessibility](https://img.shields.io/badge/Accessibility-Assistive%20Technology-6D28D9)
![Status](https://img.shields.io/badge/Status-Prototype-orange)

> Transformar la interacción con la tecnología en una experiencia más accesible, mediante la voz.

<p align="center">
  <a href="https://maoyinggomez.github.io/ASISTENTE/">
    <img src="https://img.shields.io/badge/%E2%96%B6%20Probar%20demostraci%C3%B3n%20en%20vivo-Visi%C3%B3n%20AI%202.0-6D28D9?style=for-the-badge" alt="Probar demostración en vivo de Visión AI 2.0">
  </a>
</p>

<p align="center"><b>Demo web:</b> <a href="https://maoyinggomez.github.io/ASISTENTE/">maoyinggomez.github.io/ASISTENTE</a> · No requiere instalar nada.<br>
<sub>Recomendado: Google Chrome en escritorio o Android. Al iniciar la escucha, permite el acceso al micrófono.</sub></p>

## El problema

Las interfaces centradas exclusivamente en elementos visuales pueden representar barreras para personas con discapacidad visual o baja visión. Visión AI explora una alternativa de interacción por voz que permite consultar información cotidiana y escuchar textos sin depender únicamente de la lectura en pantalla.

## La solución

Visión AI es un prototipo de tecnología asistiva que integra reconocimiento de voz (STT), síntesis de voz (TTS), interpretación de comandos y retroalimentación visual y auditiva en una interfaz desarrollada con Flutter.

Su objetivo es contribuir a la autonomía digital y servir como base para futuras soluciones inclusivas, incluyendo el acceso a información y servicios ciudadanos.

## Funcionalidades implementadas

| Funcionalidad | Descripción |
| --- | --- |
| Reconocimiento de voz (STT) | Transcripción de comandos mediante el micrófono y selección de un idioma español disponible, con preferencia por es-CO. |
| Síntesis de voz (TTS) | Respuestas audibles y lectura en voz alta de texto ingresado por el usuario. |
| Motor de comandos | Interpretación basada en reglas para consultas de hora, fecha, identidad del asistente, ayuda y lectura de textos. |
| Interfaz reactiva | Esfera animada mediante CustomPainter, sensible al estado del asistente y al nivel de sonido del micrófono. |
| Accesibilidad semántica | Etiquetas semánticas y una región activa para comunicar cambios de estado a tecnologías de asistencia compatibles. |
| Control de interacción | Activación y detención manual de la escucha y de la reproducción de voz; prevención del procesamiento duplicado de comandos. |
| Manejo de errores | Retroalimentación ante fallos de reconocimiento, reproducción y disponibilidad del micrófono. |

## Arquitectura funcional

```mermaid
flowchart TD
    U[Usuario] --> M[Entrada de voz]
    M --> S[Speech-to-Text]
    S --> N[Normalización de texto]
    N --> C[Motor de comandos basado en reglas]
    C --> R[Generación de respuesta]
    T[Texto ingresado manualmente] --> R
    R --> V[Text-to-Speech]
    V --> A[Respuesta audible]
    R --> I[Interfaz y respuesta textual]
    S --> E[Gestión de estados]
    R --> E
    V --> E
    E --> I
```

La aplicación organiza su ciclo de interacción en cuatro estados explícitos:

**Reposo → Escuchando → Procesando → Hablando → Reposo.**

El controlador de animación y el renderizado personalizado reflejan estos estados en tiempo real. El código actual centraliza la lógica y la interfaz en `lib/main.dart`; el diagrama representa componentes funcionales, no módulos independientes.

## Stack tecnológico

| Tecnología | Uso |
| --- | --- |
| Flutter / Material 3 | Interfaz y estructura multiplataforma |
| Dart | Lógica de aplicación y gestión de estados |
| speech_to_text | Reconocimiento de voz mediante servicios compatibles de la plataforma |
| flutter_tts | Síntesis de voz |
| CustomPainter / AnimationController | Visualización animada personalizada |
| Flutter Semantics | Información semántica para tecnologías de asistencia |

## Cómo ejecutar el proyecto

Requisitos: Flutter con Dart compatible con el SDK declarado en `pubspec.yaml` (Dart ^3.13.5), y un dispositivo o entorno con soporte de micrófono y síntesis de voz.

```bash
git clone https://github.com/maoyinggomez/ASISTENTE.git
cd ASISTENTE
flutter pub get
flutter devices
flutter run
```

Concede los permisos de micrófono cuando corresponda. La disponibilidad de voz, idiomas y reconocimiento depende del sistema operativo y de los servicios instalados.

El repositorio contiene configuraciones de Flutter para Android, iOS, web y escritorio; la compatibilidad funcional debe verificarse en cada plataforma.

### Prueba de interacción

Activa el botón **Hablar con Visión AI** y utiliza alguno de estos comandos:

- «Hola».
- «¿Qué hora es?».
- «¿Cuál es la fecha?».
- «¿Quién eres?».
- «Ayuda».
- «Lee el texto».

También puedes escribir un contenido en el campo de texto y pulsar **Leer texto**.

## Impacto social y potencial GovTech

Visión AI se alinea con la inclusión digital y el diseño centrado en las personas. Su enfoque por voz puede servir como punto de partida para interfaces accesibles de consulta ciudadana, orientación sobre trámites y lectura de información pública.

Estas aplicaciones GovTech son oportunidades de evolución, no integraciones actualmente disponibles.

## Hoja de ruta

- [ ] Modularizar los servicios de reconocimiento, síntesis y procesamiento de comandos.
- [ ] Incorporar lectura de documentos mediante OCR accesible.
- [ ] Explorar comprensión de lenguaje natural e integración de modelos de IA.
- [ ] Explorar fuentes oficiales de información y servicios ciudadanos.
- [ ] Validar la experiencia con usuarios con discapacidad visual y lectores de pantalla.
- [ ] Ampliar pruebas automatizadas, pruebas de accesibilidad y compatibilidad multiplataforma.

## Estado y alcance

El proyecto es un prototipo funcional de asistente por voz basado en comandos predefinidos. No incorpora actualmente modelos de IA generativa, visión por computador, OCR ni conexión con servicios gubernamentales. Tampoco se afirma cumplimiento certificado de estándares de accesibilidad ni funcionamiento sin conexión.

## English overview

**Vision AI** is a Flutter-based assistive voice assistant designed to explore digital inclusion and visual accessibility. It features speech recognition, text-to-speech, rule-based voice commands, accessible semantic labels and a responsive animated interface. Its long-term vision is to reduce digital barriers and support more inclusive interactions with public information and services.

---

**Desarrollado por [Mao Ying Gómez](https://github.com/maoyinggomez).**

Tecnología con propósito: accesibilidad, inclusión y autonomía digital.
