<p align="center">
  <img src=".github/assets/logo.png" alt="LocalLeaf logo" width="110">
</p>

<h1 align="center">LocalLeaf: ENET'Com report</h1>

<p align="center"><b>The ENET'Com Sfax graduation report (PFE) LaTeX template, ready to build in VS Code.</b></p>

## Credit

This report template was created by **Nizar Tenzekhti** and published on [Overleaf](https://www.overleaf.com/latex/templates/enetcom-template/kmgfwggdmvgy) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). All the credit for its design goes to its author: if you use it, keep the name in the file headers and give credit.

LocalLeaf only adds the VS Code setup around it and three small fixes, so it looks the same with current LaTeX distributions as in the original PDF:

- On the cover page, the school name no longer overlaps the line above it.
- On the cover page, the double line under the header is blue again.
- Page headers show the chapter number again ("Chapitre 1. ...").

This is a community template, not an official one. Check the current requirements with your department before you submit.

## What's inside

| File | What it does |
|---|---|
| [`main.tex`](main.tex) | Main file: the list of chapters |
| [`Commands.tex`](Commands.tex) | Your name and title, used for the PDF properties and the dedication |
| [`chapitre/00-PageDeGarde.tex`](chapitre/00-PageDeGarde.tex) | The cover page: degree, option, name, title, date and jury. Edit them directly in this file |
| [`chapitre/01-Dedication.tex`](chapitre/01-Dedication.tex), [`chapitre/02-Remerciement.tex`](chapitre/02-Remerciement.tex), [`chapitre/03-ListeDesAbr.tex`](chapitre/03-ListeDesAbr.tex) | Dedication, acknowledgements and abbreviations |
| [`chapitre/04-IntroductionGeneral.tex`](chapitre/04-IntroductionGeneral.tex), [`chapitre/05-Chapitre1.tex`](chapitre/05-Chapitre1.tex), [`chapitre/06-Chapitre2.tex`](chapitre/06-Chapitre2.tex), [`chapitre/07-ConclusionGenerale.tex`](chapitre/07-ConclusionGenerale.tex) | Introduction, chapters and conclusion. For more chapters, copy `05-Chapitre1.tex` and add it to `main.tex` |
| [`chapitre/08-Bibliographie.tex`](chapitre/08-Bibliographie.tex), [`chapitre/09-Annexes.tex`](chapitre/09-Annexes.tex) | Bibliography and appendices |
| [`chapitre/10-DosDuRapport.tex`](chapitre/10-DosDuRapport.tex) | Back cover with the abstracts in French, English and Arabic. Your name and title are written here too. The Arabic one is a picture: replace [`images/arabic.jpg`](images/arabic.jpg) with yours |
| [`enetcom-pfe-report.cls`](enetcom-pfe-report.cls) | The ENET'Com report style |
| [`.vscode/`](.vscode/), [`.latexmkrc`](.latexmkrc) | LocalLeaf build setup: build on save, SyncTeX, `latexmk` from the terminal |

## Use it

Install the tools and create a project from this template in one command:

```powershell
iex "& { $(irm https://raw.githubusercontent.com/Ghorbel37/LocalLeaf/example/setup.ps1) } -Init my-report -Enetcom"
```

```bash
curl -fsSL https://raw.githubusercontent.com/Ghorbel37/LocalLeaf/example/setup.sh | bash -s -- --init my-report --enetcom
```

You can also run the short command from the [main README](https://github.com/Ghorbel37/LocalLeaf#quick-start) and pick the ENET'Com template when it asks. Then open `main.tex` and press **Ctrl+Alt+B**. In a terminal, `latexmk` builds it. The [main README](https://github.com/Ghorbel37/LocalLeaf#readme) also covers manual installation.

## Support

If LocalLeaf helped you, a star or a mention is appreciated. And credit Nizar Tenzekhti for the template itself.

## License

The template files are by Nizar Tenzekhti, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The LocalLeaf setup files (`.vscode/`, `.latexmkrc`, `.gitignore`, setup scripts) are under the [MIT license](LICENSE).
