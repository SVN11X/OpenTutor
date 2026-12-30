[Lee esta página en español](README.md)

# OpenTutor Guardian

A Windows program that asks you review questions while you use your computer.

It is a modified copy, a *fork*, of [OpenTutor](https://github.com/zijinz456/OpenTutor). This copy keeps only the desktop program. The web application and its API, the door for other programs, were removed.

![The review window, with question 1 of 5 in Spanish, four choices and the Next button.](docs/gallery/08-quiz-insistent.png)

## The idea in one minute

You are studying for the Google Cloud Professional Data Engineer exam. You plan to review, but hours go by and you do not.

1. **▶️ Start.** You start a study session. Before that nothing happens.
2. **⏱️ Work.** The program counts only the time you are using the computer.
3. **❓ Answer.** Every 10 to 25 minutes a quiz of 5 questions opens.
4. **🔁 Review.** The ones you fail come back sooner.

The quiz window stays on top and comes back if you close it. You can always leave from the icon next to the clock, with **Emergencia** (emergency) or **Salir** (exit).

## Words you will find

| Word | What it means |
| --- | --- |
| Study session | The period in which the program may ask you. |
| Question bank | The folder the questions come from. |
| Installer | The file that leaves the program ready on your computer. |
| Terminal | The window where you give orders with text. |

## Quick start

1. Download `OpenTutorGuardian-Setup-0.5.0.exe` from the [published version](https://github.com/SVN11X/OpenTutor/releases/latest) and open it.
2. The installer is not signed. If Windows stops it, choose **More info** and then **Run anyway**.
3. Open the panel from the icon next to the clock and press **Iniciar estudio (60 min)** (start studying). The panel is in Spanish.

Without a bank of your own it uses 10 backup questions. For more, download [GCP_Data_Engineer_Fieldnotes](https://github.com/SVN11X/GCP_Data_Engineer_Fieldnotes) and choose its folder in **Ajustes** (settings).

To use the code you need [Python](https://www.python.org/downloads/) 3.11 or later. Type this in a terminal, from the folder of the project:

```powershell
.\scripts\run-dev.ps1
```

First the tests run and then the panel opens.

## One step further: what happens inside

![You use your computer, after a while a quiz of 5 questions opens and the result is saved on your computer.](docs/images/how-it-works.en.svg)

You use your computer, after a while a quiz of 5 questions opens and the result is saved on your computer. It does not watch your screen, your keys or your audio.

![If you fail, the question comes back in 10 minutes. If you get it right, it comes back in 1 hour and each time later, up to 7 days.](docs/images/review.en.svg)

If you fail, the question comes back in 10 minutes. If you get it right, it comes back in 1 hour and each time later, up to 7 days.

## Go deeper

| If you want to | Read |
| --- | --- |
| See everything it does and what is missing | [Reference](docs/reference.md) |
| Use it step by step | [Usage guide](docs/usage.md) |
| See every screen | [Gallery](docs/gallery/README.md) |
| Know what data it keeps | [Privacy](docs/privacy.md) |
| Understand the code | [How it works](docs/how-it-works.md) |

## Contributing

Read the [contributing guide](CONTRIBUTING.md) before you propose a change.

## License

It uses the [MIT](LICENSE) license, which allows using and changing it. The file keeps the notice of the original author of OpenTutor and that of the modifications.
