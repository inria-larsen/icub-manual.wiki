



\documentclass{article}
\usepackage[utf8]{inputenc}\usepackage{array,multirow,makecell}
\RequirePackage{graphicx}
\RequirePackage[francais]{babel}
\RequirePackage{amsfonts,amssymb,amsmath,mathtools}
\RequirePackage[utf8]{inputenc}
\RequirePackage[T1]{fontenc}
\usepackage[export]{adjustbox}


\RequirePackage[a4paper]{geometry}
\geometry{top=2.5cm, bottom=2.5cm,right=2.5cm,left=2.5cm}


\title{How to remove the forearm}
%\author{anthony.voilque }
\date{August 2016}


\begin{document}


\begin{center}
\includegraphics[width=3cm]{figures/resibots_avatar}
\hspace{30mm}
\includegraphics[width=3cm]{figures/larsen-logo}

\vfill
{\Huge \textbf{How to remove the iCub forearm}}

\bigskip
August, 2016

\vfill
\end{center}



\subsection*{Abstract : }
This document lists the different steps to disassemble the iCub forearm V1, and how to remove it entirely and safely.


\section*{Tools required}

\begin{enumerate}
    \item Allen key ???mm.
    \item Small/Medium Phillips screwdriver
    \item Tweezers : This one is not mandatory but helps a lot to disconnect safely card plugs.
\end{enumerate}

\bigskip

\section{First step : remove the arm rigid cover}
\begin{itemize}
    \item Remove the skin screws from inside the biceps to the bottom screw through the top. It is convenient to leave the last screws, keeping the skin on the cover.
\bigskip    
    \item Once the skin is removed, 3 screws come out under the arm. They maintain electronic cards inside the arm and have to be be removed.
\bigskip    
    \item Remove the 4 screws that maintain the rigid cover. There are 2 small near the elbow (memento : the shortest one is from the inside of the arm). 2 others are bigger and located on the shoulder side.
    
\bigskip
Now, the rigid cover can be carefully removed. To remove it totally, disconnect the N7 wire (skin sensors power supply), and the black wire connected to the filter (skin sensors data).
\end{itemize}

\section{Second step : disconnect forearm wires}
\begin{itemize}
    \item Remove the white connector. It is the emergency stop circuit.
\bigskip    
    \item Disconnect the cards. There are 3 (B2, B3 and B4), each one is connected with 2 plugs. The 4-pins connectors are linked to the filters and are interchangeables. The 8-pins connectors are power supply circuit (in theory also interchangeables), the original links are L3-B2, L4-B3 and L5-B4.
\end{itemize}

\bigskip
All forearm wires should now be totally free.

\newpage
\section{Third step : disassembling the forearm}

Mechanically speaking, the forearm is only linked by 3 screws. They are located on the elbow, and you can remove them easily if you bend the arm. 

{\large{\textbf{ Be careful to hold the forearm while doing this, otherwise it may fall.}}}

\begin{figure}[h]
    \begin{center}
        \includegraphics[scale=0.2, trim= 0 100 0 50,clip]{figures/forearm_skin}
        \caption{\label{étiquette1} Disassembled forearm}
    \end{center}
\end{figure}






\section{Optional : How to remove the forearm rigid cover}


\begin{itemize}
    \item Remove the skin, leaving the last screws may be useful to hold the skin.
\bigskip    
    \item Remove the 8 screws that maintain the rigid over. Some screws are tricky because they are a bit screwed in the plastic.
\bigskip    
    \item Disconnect the N7 wire to remove totally the cover.
\end{itemize}

\begin{figure}[h]
    \begin{center}
        \includegraphics[scale=0.2, trim= 0 100 0 2,clip]{figures/forearm}
        \caption{\label{étiquette2} Disassembled forearm without the skin}
    \end{center}
\end{figure}

\end{document}
