# Physics-Based and Data-Driven Modelling for Nuclear Fuel Performance

Tesi di dottorato di Giovanni Nicodemo, Politecnico di Milano. Titolo e indice provvisori.

- [Introduzione](PhdThesis/Chapters/01_introduction.tex)
- [Documento principale](PhdThesis/main.tex) e [dati per il frontespizio](PhdThesis/metadata.tex)
- [Capitoli](PhdThesis/Chapters) e [bibliografia](PhdThesis/bibliography_phd.bib)

## Compilazione

Dalla radice del repository, con Tectonic, eseguire

```powershell
Set-Location PhdThesis
tectonic main.tex
```

Con TeX Live e latexmk si può usare `latexmk -pdf main.tex` nella stessa directory. Il risultato è `PhdThesis/main.pdf`, escluso da Git. Il workflow manuale genera un artefatto di compilazione senza creare release.

## Scrittura

In `main.tex` il comando `\outlinetrue` mostra le domande e le note di lavoro dei capitoli ancora da sviluppare. Il capitolo 1 è una prima bozza in inglese e resta visibile in entrambe le modalità. Con `\outlinefalse` rimangono i titoli e il testo scritto fuori da `\plan{...}` e `\chapterfocus{...}`. Le note restano nei sorgenti. Per un abstract di capitolo definitivo usare `\chapabstract{...}`.

Gli elementi preliminari sono in `FrontMatter`. Le appendici sono predisposte in `Appendices/index.tex`. Per usare un’immagine di apertura, salvarla in `Pictures` e inserire `\chapterimage{nome.pdf}` subito prima del capitolo. Verificare programma, loghi, anno, ciclo, supervisori e dati delle pubblicazioni in preparazione prima della versione finale.

## Provenienza grafica

Il progetto riprende la struttura della [tesi di Stefano Riva](https://github.com/Steriva/phd-thesis) dalla copia [GiovanniNicodemo99/phd-thesis](https://github.com/GiovanniNicodemo99/phd-thesis/tree/f6062ab). Il modello di origine cita [The Legrand Orange Book](https://www.latextemplates.com/template/the-legrand-orange-book) di Mathias Legrand e Vel. I loghi del Politecnico provengono dal modello e sono stati convertiti in PDF. Lo stile BibTeX conserva l’intestazione originale. Le pagine di apertura, il frontespizio, l’indice e la gestione delle parti sono stati adattati per il nuovo progetto.

Il README di origine indica CC BY 4.0 per i sorgenti, mentre il file [LICENSE](LICENSE) riporta CC BY-NC-ND 4.0. Il file originale resta invariato. Chiarire la licenza del materiale riutilizzato prima di pubblicare il progetto. La licenza dei nuovi testi resta da definire.
