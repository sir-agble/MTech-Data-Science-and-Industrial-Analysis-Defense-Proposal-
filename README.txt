ATU FAS-MAS Beamer Template v4
================================

Main files
----------
1. ATU_FAS_MAS_Beamer_Template.tex
2. beamerthemeATUFASMAS.sty
3. assets/ folder

How to compile
--------------
Compile the .tex file at least twice so that:
- the Outline updates correctly from \section{...};
- the slide counter displays correctly on content slides, e.g. 2/18;
- the section progress bars calculate properly.

Example terminal command:
pdflatex ATU_FAS_MAS_Beamer_Template.tex
pdflatex ATU_FAS_MAS_Beamer_Template.tex

Outline and section divider slides
----------------------------------
Use normal Beamer section commands before major parts:

\section{Introduction}
\begin{frame}{Background}
...
\end{frame}

Each \section{...} automatically:
- appears in the Outline slide;
- creates a section-title divider slide;
- shows a slim progress bar.


In-text citations without a .bib file
-------------------------------------
This template uses natbib with manually typed references:

\usepackage[authoryear,round]{natbib}

Use:
\citep{creswell2018}  -> (Creswell and Creswell, 2018)
\citet{creswell2018}  -> Creswell and Creswell (2018)

References are written directly inside the References frame using:

\begin{thebibliography}{99}
\bibitem[Creswell and Creswell(2018)]{creswell2018}
Creswell, J. W. and Creswell, J. D. (2018).
\textit{Research Design: Qualitative, Quantitative, and Mixed Methods Approaches}.
Sage.
\end{thebibliography}

When adding a source with three or more authors, use:

\bibitem[Mensah et al.(2024)]{mensah2024}
Mensah, A., Boateng, K., Owusu, P. and Asare, J. (2024).
\textit{Title of the Article}.
Journal Name, 10(2), 100--115.

Then cite it with:
\citep{mensah2024} or \citet{mensah2024}

Metadata fields
---------------
Edit the presenter/student/supervisor details near the top of the .tex file:

\title{...}
\setATUPresenter{...}
\setATUPresenterRole{...}
\setATUSupervisor{...}
\setATUCourse{...}
\setATUDate{...}
\setATUFooterName{...}


