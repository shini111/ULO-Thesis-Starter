# Setting up on Windows

What you need to compile this template on your own computer. Install everything once, then every build is one shortcut.

## 1. Install the tools

1. **MiKTeX** (the LaTeX distribution): https://miktex.org/download
   During or after installing, open the MiKTeX Console and set *Install missing packages on the fly* to **Always**, so the first build can fetch what it needs.
2. **Strawberry Perl**: https://strawberryperl.com
   `latexmk`, which builds the template, runs on Perl.
3. **Python** (https://www.python.org/downloads, tick *Add python.exe to PATH*) and then, in a terminal:
   ```
   pip install pygments
   ```
   The template uses `minted` for code listings, and `minted` needs Pygments.
4. **VS Code** (https://code.visualstudio.com) with the **LaTeX Workshop** extension.

Restart the computer after installing, so the new programs are on the PATH.

## 2. Build the PDF

1. Open this folder in VS Code (File > Open Folder).
2. Open `ULOMain.tex`.
3. Build with **Ctrl+Alt+B** (or the green play button in the LaTeX Workshop panel). The folder already tells LaTeX Workshop to use `latexmk` with the settings in `.latexmkrc` (LuaLaTeX, `--shell-escape`, Biber).
4. The PDF is `ULOMain.pdf`, in this folder. Temporary build files go to the hidden `.aux` folder.

The first build takes several minutes, because MiKTeX downloads packages and builds the font cache. Later builds are much faster.

## 3. Make it yours

1. **`Metadata/Metadata.tex`**: your name, student number, supervisor(s), title, subtitle and thesis type. The thesis type must match the name of your curricular unit (Project, Dissertation or Internship).
2. **`ULOMain.tex`**: `language=english` or `language=portuguese`, and `docstage=working` while writing (`final` for the version you deliver).
3. **`Chapters/`**: one file per chapter, already set up (Introduction, State of the Art, Methodology, Design and Implementation, Results and Discussion, Conclusion). Rename, add or remove chapters, and update the `\include` lines in `ULOMain.tex` to match.
4. **`Bibliography/Bibliography.bib`**: your references (export them from Zotero, for example, with Better BibTeX).
5. **`Matter/06-Acronyms.tex`** and **`Matter/05-Glossary.tex`**: your acronyms and terms.

The template's own user guide and LaTeX tutorial are in `Chapters/Guide/`. To read them in the PDF, uncomment the three lines under *Template guide* in `ULOMain.tex`.

## If the build fails

- **"latexmk" or "perl" not found**: Strawberry Perl is not installed or not on the PATH. Restart VS Code (or the computer) after installing.
- **minted / Pygments errors**: run `pip install pygments` and check that `python` works in a new terminal.
- **A package is missing**: open the MiKTeX Console, check for updates, and make sure missing packages are installed automatically.
- **It worked before and now fails**: delete the `.aux` folder and build again.
- **"Nothing to do" but the PDF is old, or "gave an error in previous invocation"**: an earlier build failed or was stopped half-way. Delete the `.aux` folder and build again.
- **Building from the terminal always works the same way**: open a terminal in this folder and run `latexmk ULOMain.tex`.
- The folder's `.vscode/settings.json` already handles three VS Code quirks: it forces the latexmk recipe, it turns off automatic builds on save (build with Ctrl+Alt+B), and it removes the `--max-print-line` option, which MiKTeX rejects. Keep that file.
