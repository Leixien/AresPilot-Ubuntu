# AresPilot su Ubuntu: guida passo passo

Questa guida spiega come far partire AresPilot su Ubuntu partendo da zero.

> [!WARNING]
> - La versione Ubuntu è nuova e **non è ancora stata provata sul gioco vero**: può darsi
>   che qualcosa non funzioni al primo colpo. In fondo trovi cosa fare in quel caso.
> - Automatizzare Clash of Clans viola i termini di servizio di Supercell e l'account può
>   essere bannato. Lo usi a tuo rischio.

## Come funziona, in breve

Su Windows AresPilot comanda il gioco dentro Google Play Games. Su Ubuntu Google Play Games
non esiste, quindi il gioco gira su un **dispositivo Android** e AresPilot lo comanda dal PC
tramite `adb`: guarda lo schermo, riconosce i pulsanti e tocca al posto tuo.

Il dispositivo Android può essere:

- un **telefono o tablet** collegato con il cavo USB (la strada più semplice);
- **Waydroid** (Android dentro Ubuntu);
- un **emulatore Android** (Android Studio, Genymotion, ...).

## Cosa serve

- Ubuntu **24.04** o più recente.
- Un dispositivo Android con Clash of Clans installato.
- Il gioco impostato in **inglese** (*Settings → Language*): AresPilot legge i testi in inglese.

## 1. Installa AresPilot

Apri il Terminale (`Ctrl+Alt+T`) e scarica il pacchetto (136 MB):

```bash
wget https://github.com/Leixien/AresPilot-Ubuntu/releases/download/v1.2.2-ubuntu.1/arespilot_1.2.2_amd64.deb
```

In alternativa scaricalo dal browser, dalla pagina
[Releases](https://github.com/Leixien/AresPilot-Ubuntu/releases), e apri il Terminale nella
cartella dove l'hai salvato.

Poi installalo:

```bash
sudo apt update
```

```bash
sudo apt install ./arespilot_1.2.2_amd64.deb
```

Il secondo comando installa anche i programmi di cui AresPilot ha bisogno (`adb` per parlare
con il dispositivo e `tesseract-ocr` per leggere i numeri sullo schermo).

Preferisci partire dal codice sorgente? Vai in fondo, a
[Alternativa: avvio dai sorgenti](#alternativa-avvio-dai-sorgenti).

## 2. Collega il dispositivo Android

### Telefono o tablet (USB)

1. Sul telefono apri *Impostazioni → Informazioni sul telefono* e tocca **7 volte** su
   *Numero build*: compare il messaggio "Ora sei uno sviluppatore".
2. Vai in *Impostazioni → Sistema → Opzioni sviluppatore* e attiva **Debug USB**.
   Nella stessa pagina conviene attivare anche **Rimani attivo** (lo schermo non si spegne
   mentre è in carica).
3. Collega il telefono al PC con il cavo.
4. Sul telefono compare la domanda "Consentire debug USB?": spunta *Consenti sempre* e
   conferma.

### Waydroid

Avvia la sessione di Waydroid. AresPilot si collega da solo; se non lo trova:

```bash
adb connect 192.168.240.112:5555
```

### Emulatore

Avvialo: viene visto automaticamente.

### Controlla che il PC veda il dispositivo

```bash
adb devices
```

Deve comparire una riga che finisce con `device`, per esempio:

```
List of devices attached
R58M12345AB     device
```

- Se c'è scritto `unauthorized`: guarda lo schermo del telefono e accetta la richiesta.
- Se la lista è vuota: cambia cavo o porta USB e controlla che il Debug USB sia attivo.

## 3. Avvia AresPilot

Sul dispositivo apri **Clash of Clans** e lascialo in primo piano. Poi apri **AresPilot**
dal menu delle applicazioni di Ubuntu, oppure dal Terminale:

```bash
arespilot
```

Al primo avvio accetta l'avviso iniziale.

## 4. Controlla il dispositivo dentro AresPilot

1. Apri la pagina **Settings** e scorri fino a **Game device**.
2. Seleziona il tuo dispositivo nella lista e premi **Test**.
3. Deve comparire una misura in orizzontale 16:9 (o 16:10) e la scritta `Device OK to use.`

Se invece dice che la forma non è supportata (succede con quasi tutti i telefoni, che sono
più allungati):

1. premi **Set device to 16:9**;
2. chiudi **del tutto** Clash of Clans sul telefono e riaprilo;
3. premi di nuovo **Test**.

Il telefono mostrerà il gioco con due bande nere: è normale e deve restare così mentre il
bot gioca. Quando hai finito premi **Restore device resolution** per tornare allo schermo
normale.

Con Waydroid la misura si imposta invece così, prima di avviare la sessione:

```bash
waydroid prop set persist.waydroid.width 1920
```

```bash
waydroid prop set persist.waydroid.height 1080
```

## 5. Prepara l'esercito nel gioco

| Scelta nella pagina Run | Esercito da portare |
|---|---|
| Home Village · **Valkyries** | Valchirie, salvate come ricetta in cima a *Saved Recipes* |
| Home Village · **Sneaky Goblins** | Goblin furtivi |
| Home Village · **Super Minions** | Super sgherri |
| Home Village · **Edrags** | 12 Draghi elettrici |
| **Builder Base** | Cuccioli di drago in ogni accampamento + Battle Machine o Flying Machine |

## 6. Fai partire il bot

Nella pagina **Run**:

1. scegli il **villaggio** e la **strategia** che corrispondono al tuo esercito;
2. scegli la durata (per la prima prova lascia 5 minuti);
3. premi **Start**.

La pagina **Logs** mostra cosa sta facendo. **Stop** ferma tutto e mostra il riepilogo.
Mentre il bot lavora non toccare lo schermo del dispositivo.

## Le volte successive

Collega il dispositivo, apri il gioco e avvia **AresPilot** dal menu delle applicazioni.

Per aggiornare, scarica il nuovo `.deb` dalla pagina
[Releases](https://github.com/Leixien/AresPilot-Ubuntu/releases) e installalo come al punto 1.
Per disinstallarlo:

```bash
sudo apt remove arespilot
```

## Se qualcosa non va

| Cosa vedi | Cosa fare |
|---|---|
| "No Android device found" | Ripeti il controllo `adb devices` del punto 2. |
| `Test` dice che lo schermo è in verticale | Il gioco non è in primo piano: aprilo e riprova. |
| Il log è pieno di `... .png not found` | Controlla che il gioco sia in inglese e che `Test` dica 16:9. Se è tutto giusto, è il limite noto qui sotto. |
| Il bot non fa lo zoom indietro sul villaggio | Limite noto qui sotto. |
| Il telefono è rimasto con le bande nere | Premi **Restore device resolution**, oppure usa il comando qui sotto. |
| "Tesseract not found" | Esegui `sudo apt install tesseract-ocr`. |

Per rimettere a posto lo schermo del telefono a mano:

```bash
adb shell wm size reset
```

### Limiti noti e come segnalare un problema

Le immagini che il bot usa per riconoscere i pulsanti sono state catturate su Windows, e lo
zoom usa la rotella del mouse: non è ancora stato verificato che su Android si comportino
allo stesso modo. Se il bot non riconosce lo schermo o non fa lo zoom, invia a chi ti ha
passato il programma:

- il file di log: `~/.local/share/AresPilot/arespilot.log`
- uno screenshot del gioco, preso dal PC con il gioco aperto. Il comando qui sotto lo salva
  nel file `schermata.png` della cartella in cui ti trovi. Nello screenshot si vede il nome
  dell'account.

```bash
adb exec-out screencap -p > schermata.png
```

## Alternativa: avvio dai sorgenti

Serve solo se non vuoi usare il pacchetto `.deb`, per esempio per modificare il codice.
Sostituisce i punti 1 e 3; il resto della guida è uguale.

```bash
sudo apt install git adb tesseract-ocr python3-venv libxcb-cursor0
```

```bash
git clone https://github.com/Leixien/AresPilot-Ubuntu.git
```

```bash
cd AresPilot-Ubuntu
```

```bash
python3 -m venv .venv
```

```bash
.venv/bin/pip install -r requirements.txt
```

Per avviarlo, dalla cartella `AresPilot-Ubuntu`:

```bash
.venv/bin/python main.py
```

Per aggiornarlo esegui `git pull` e poi di nuovo il comando `pip install` qui sopra.
