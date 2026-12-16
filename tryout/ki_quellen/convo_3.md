

promt:
> Kannst du mir das in tikz umwandeln als Beispiel für salbp-2
> /Users/aaronengelmann/Downloads/bhtThesis/tryout/pictures/photo.jpeg

antwort:
`1LE3-HO8K-SU6R-D14D`
```markdown
\documentclass[border=5pt]{standalone}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{tikz}
\usetikzlibrary{arrows.meta, fit, backgrounds}

\begin{document}
\begin{tikzpicture}[
    task/.style   = {circle, draw, thick, minimum size=0.9cm, inner sep=0pt, fill=white},
    prec/.style   = {-{Stealth[length=2.5mm]}, thick},
    station/.style = {draw, rounded corners=4pt, dashed, thick, inner sep=0.45cm},
    dur/.style    = {font=\footnotesize, text=blue!60!black}
  ]

  % Aufgaben (Position: Station-Spalte x, Höhe y)
  \node[task, label={[dur]above left:$5\,$s}] (A) at (0, 1.2)  {A};
  \node[task, label={[dur]below left:$4\,$s}] (C) at (0,-1.2)  {C};
  \node[task, label={[dur]above:$3\,$s}]      (B) at (4, 1.2)  {B};
  \node[task, label={[dur]above right:$6\,$s}](D) at (4,-0.3)  {D};
  \node[task, label={[dur]below right:$2\,$s}](E) at (8,-1.2)  {E};
  \node[task, label={[dur]above right:$4\,$s}](F) at (8, 1.2)  {F};

  % Vorrangbeziehungen
  \draw[prec] (A) -- (B);
  \draw[prec] (A) -- (C);
  \draw[prec] (B) -- (D);
  \draw[prec] (C) -- (D);
  \draw[prec] (C) -- (E);
  \draw[prec] (D) -- (F);
  \draw[prec] (E) -- (F);

  % Stationen
  \begin{pgfonlayer}{background}
    \node[station, fill=blue!6,   fit=(A)(C)] (S1) {};
    \node[station, fill=orange!8, fit=(B)(D)] (S2) {};
    \node[station, fill=green!8,  fit=(E)(F)] (S3) {};
  \end{pgfonlayer}

  % Beschriftung der Stationen
  \foreach \i/\x/\t in {1/0/9, 2/4/9, 3/8/6} {
    \node at (\x, 2.9)  {\textbf{Station \i}};
    \node at (\x,-2.7)  {$t(S_{\i}) = \t\,$s};
  }

  % Taktzeit
  \node[align=center] at (4,-3.8)
    {Taktzeit $c = 10\,$s \quad mit $c \geq \max_k t(S_k)$};
\end{tikzpicture}
\end{document}
```
