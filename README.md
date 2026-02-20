\# Analisi del Dataset Sonar: PCA, Clustering e Classificazione



Questo progetto presenta un'analisi statistica completa sul dataset \*\*Sonar (Mine vs Rocks)\*\* utilizzando il linguaggio R. L'obiettivo è confrontare l'efficacia di tecniche non supervisionate (Clustering) e supervisionate (Machine Learning) nell'identificare oggetti metallici (mine) rispetto a rocce cilindriche sulla base di segnali sonar.



\## 📌 Obiettivi del Progetto

1\.  \*\*Analisi Esplorativa (EDA):\*\* Comprendere la distribuzione delle 60 frequenze sonar.

2\.  \*\*Riduzione della Dimensionalità:\*\* Applicare la \*\*PCA\*\* per visualizzare i dati e ridurre il rumore.

3\.  \*\*Apprendimento Non Supervisionato:\*\* Testare \*\*K-means\*\* e \*\*Clustering Gerarchico\*\* per verificare se i dati si raggruppano naturalmente.

4\.  \*\*Apprendimento Supervisionato:\*\* Confrontare modelli \*\*QDA\*\* e \*\*SVM (Support Vector Machine)\*\* per la classificazione accurata.



\## 🛠️ Tecnologie Utilizzate

\* \*\*Linguaggio:\*\* R

\* \*\*Librerie principali:\*\* `tidyverse`, `factoextra`, `caret`, `cluster`, `mlbench`.



\## 📊 Risultati Chiave

\* \*\*PCA:\*\* Le prime due componenti spiegano circa il 39% della varianza totale. Le frequenze centrali sono le più discriminanti.

\* \*\*Clustering:\*\* Sia K-means che l'approccio Gerarchico hanno mostrato difficoltà (Purezza ~0.53) a causa della forte sovrapposizione geometrica dei segnali nello spazio delle feature.

\* \*\*Classificazione:\*\* Il modello \*\*SVM con Kernel RBF\*\* ha ottenuto le prestazioni migliori con un'\*\*accuratezza del 93%\*\*, superando nettamente la QDA (76%).



\## 🚀 Come eseguire il codice

1\.  Clona il repository:

&nbsp;   ```bash

&nbsp;   git clone \[https://github.com/tuo-username/Sonar-Analysis-R.git](https://github.com/tuo-username/Sonar-Analysis-R.git)

&nbsp;   ```

2\.  Assicurati di avere installato R e RStudio.

3\.  Apri il file `scripts/Task\_2.Rmd`.

4\.  Esegui il "Knit" per generare il report HTML completo.



\## 📂 Contenuti

\* `Task\_2.Rmd`: Codice sorgente documentato.

\* `Sonar.csv`: Dataset utilizzato per l'analisi.

