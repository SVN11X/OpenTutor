[Read this page in English](README.en.md)

# OpenTutor Guardian

Un programa para Windows que te hace preguntas de repaso mientras usas tu computador.

Es una copia modificada, en inglés un *fork*, de [OpenTutor](https://github.com/zijinz456/OpenTutor). Esta copia conserva solo el programa de escritorio. La aplicación web y su API, la puerta para otros programas, se quitaron.

![La ventana de repaso, con la pregunta 1 de 5 en español, cuatro alternativas y el botón Siguiente.](docs/gallery/08-quiz-insistent.png)

## La idea en un minuto

Estudias para el examen Professional Data Engineer de Google Cloud. Te propones repasar, pero pasan las horas y no lo haces.

1. **▶️ Empieza.** Tú inicias una sesión de estudio. Antes de eso no pasa nada.
2. **⏱️ Trabaja.** El programa cuenta solo el tiempo en que usas el computador.
3. **❓ Responde.** Cada 10 a 25 minutos se abre un examen de 5 preguntas.
4. **🔁 Repasa.** Las que fallas vuelven antes.

La ventana del examen queda encima y vuelve si la cierras. Siempre puedes salir desde el icono junto al reloj, con **Emergencia** o **Salir**.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| Sesión de estudio | El período en que el programa puede preguntarte. |
| Banco de preguntas | La carpeta de donde salen las preguntas. |
| Instalador | El archivo que deja el programa listo en tu equipo. |
| Terminal | La ventana donde se dan órdenes con texto. |

## Inicio rápido

1. Baja `OpenTutorGuardian-Setup-0.5.0.exe` de la [versión publicada](https://github.com/SVN11X/OpenTutor/releases/latest) y ábrelo.
2. El instalador no está firmado. Si Windows lo detiene, elige **More info** y luego **Run anyway**.
3. Abre el panel desde el icono junto al reloj y pulsa **Iniciar estudio (60 min)**.

Sin un banco propio usa 10 preguntas de respaldo. Para tener más, descarga [GCP_Data_Engineer_Fieldnotes](https://github.com/SVN11X/GCP_Data_Engineer_Fieldnotes) y elige su carpeta en **Ajustes**.

Para usar el código necesitas [Python](https://www.python.org/downloads/) 3.11 o superior. Escribe esto en una terminal, desde la carpeta del proyecto:

```powershell
.\scripts\run-dev.ps1
```

Primero corren las pruebas y después se abre el panel.

## Un paso más: qué pasa por dentro

![Usas tu computador, después de un rato se abre un examen de 5 preguntas y el resultado queda guardado en tu equipo.](docs/images/how-it-works.es.svg)

Usas tu computador, después de un rato se abre un examen de 5 preguntas y el resultado queda guardado en tu equipo. No mira tu pantalla, tus teclas ni tu audio.

![Si fallas, la pregunta vuelve en 10 minutos. Si aciertas, vuelve en 1 hora y cada vez más tarde, hasta 7 días.](docs/images/review.es.svg)

Si fallas, la pregunta vuelve en 10 minutos. Si aciertas, vuelve en 1 hora y cada vez más tarde, hasta 7 días.

## Para profundizar

Estos documentos están en inglés.

| Si quieres | Lee |
| --- | --- |
| Ver todo lo que hace y lo que falta | [Referencia](docs/reference.md) |
| Usarlo paso a paso | [Guía de uso](docs/usage.md) |
| Ver todas las pantallas | [Galería](docs/gallery/README.md) |
| Saber qué datos guarda | [Privacidad](docs/privacy.md) |
| Entender el código | [Cómo funciona](docs/how-it-works.md) |

## Contribuir

Lee la [guía para contribuir](CONTRIBUTING.md) antes de proponer un cambio.

## Licencia

Usa la licencia [MIT](LICENSE), que permite usarlo y modificarlo. El archivo conserva el aviso del autor original de OpenTutor y el de las modificaciones.
