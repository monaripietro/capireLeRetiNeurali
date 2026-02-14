# capireLeRetiNeurali
Simulatore interattivo Single-Page di un neurone artificiale. Visualizza in tempo reale il decision boundary modificando pesi e bias. Include modalità Base/Pro, scenari logici (AND, OR, XOR) e teoria integrata. Strumento didattico ideale per introdurre le Reti Neurali.

# **🧠 Laboratorio Neurale Interattivo**

Un simulatore web **single-page** progettato per demistificare il funzionamento di un singolo neurone artificiale (Percettrone). Attraverso un'interfaccia visiva e interattiva, permette di capire come l'intelligenza artificiale "impara" a prendere decisioni semplici.

## **1\. A Cosa Serve e Come Usarlo**

Questo strumento serve a rendere **visibili** concetti matematici spesso astratti. Invece di guardare formule, puoi *giocare* con i parametri e vedere immediatamente il risultato grafico.

### **🎮 Guida all'Uso**

1. **Scegli uno Scenario**: Seleziona una porta logica (es. **AND**, **OR**, **XOR**). I pallini sul grafico rappresentano i dati:  
   * 🟢 **Verde**: Risultato desiderato "SÌ" (1).  
   * 🔴 **Rosso**: Risultato desiderato "NO" (0).  
2. **Modalità BASE**:  
   * Usa gli slider per modificare l'**Importanza** (Pesi) e la **Soglia** (Bias).  
   * L'obiettivo è spostare la linea per separare i pallini verdi da quelli rossi.  
   * Premi **"Mostra Soluzione"** per vedere un'animazione che risolve il problema automaticamente.  
3. **Modalità PRO** (interruttore in alto a destra):  
   * Qui vedi i termini tecnici reali: Pesi ($w$), Bias ($b$), Loss (Errore).  
   * Premi **"Addestra (1 Step)"** per vedere il neurone imparare passo dopo passo usando un vero algoritmo di apprendimento (Regola Delta).  
4. **Tab Teoria**: Una sezione dedicata con schemi interattivi per approfondire la matematica e i limiti del neurone (come il paradosso dello XOR).

## **2\. Sotto il Cofano: Come è Costruito 🛠️**

Questa sezione è dedicata a chi sta imparando a programmare. L'intero progetto è contenuto in **un singolo file HTML**. Non serve installare nulla: basta aprirlo nel browser\!

### **🏗️ Le Tecnologie**

* **HTML5**: Lo scheletro della pagina.  
* **Tailwind CSS (via CDN)**: Un framework che permette di dare stile (colori, spazi, layout) scrivendo le classi direttamente nell'HTML, senza un file CSS separato.  
* **Vanilla JavaScript**: Il "motore" logico. Nessun framework complesso (come React o Vue), solo puro JS per la massima comprensione.

### **⚙️ Come Funziona il Codice**

Il cuore del simulatore si basa su tre concetti chiave gestiti via JavaScript:

#### **A. Lo Stato (state)**

C'è un oggetto chiamato state che memorizza i dati correnti: quanto valgono i pesi ($w\_1, w\_2$), il bias ($b$) e quale scenario stiamo guardando. È la "memoria" dell'app.

#### **B. Il Disegno (Canvas API)**

Il quadrato colorato non è un'immagine statica. È un elemento \<canvas\> HTML5 dipinto pixel per pixel in tempo reale.

* Il codice cicla attraverso i pixel del canvas.  
* Per ogni pixel, applica la formula del neurone: $Input \\times Peso \+ Bias$.  
* Se il risultato è positivo, colora il pixel di **verde**; se negativo, di **rosso**.  
* Questo crea la "heatmap" che vedi sullo sfondo.

#### **C. L'Apprendimento (La Magia)**

Quando premi "Addestra", il codice esegue un ciclo matematico reale:

1. **Previsione**: Il neurone prova a indovinare l'output per i dati attuali.  
2. **Calcolo Errore**: Confronta la previsione con la realtà ($Errore \= Target \- Previsione$).  
3. **Correzione**: Aggiorna leggermente i pesi nella direzione opposta all'errore.  
   JavaScript  
   // Esempio semplificato dal codice  
   nuovo\_peso \= vecchio\_peso \+ (errore \* input \* velocità\_apprendimento)

   È così che la linea si "sposta" da sola verso la soluzione\!

### **🚀 Per iniziare a modificare**

1. Scarica il file .html.  
2. Apri il file con un editor di testo (come VS Code o Notepad++).  
3. Cerca la funzione draw() per cambiare i colori, o gates per aggiungere nuovi scenari logici\!
