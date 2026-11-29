# Rinascita

Dashboard per seguire una trasformazione fisica: peso, composizione corporea,
abitudini quotidiane e traguardi. Una pagina sola, nessuna dipendenza, i dati restano su un
server tuo.

Nasce da un foglio di calcolo e legge direttamente gli export `.xls` delle
bilance impedenziometriche (testata con INSMART Health).

---

## Cosa fa

Il menu sta a sinistra; sul telefono diventa una barra in alto.

**Dashboard** — in cima gli avvisi delle rilevazioni da rifare (pesata,
misure, foto: la cadenza si sceglie nelle Impostazioni). Poi peso attuale,
chili persi, BMI, distanza dall'obiettivo; un riepilogo con una riga per ogni
sezione che la apre al tocco; le tre pose dell'ultima sessione di foto, con il
confronto rapido con la prima. **Qualità del dimagrimento**: quanta parte del
peso perso è grasso e quanta massa magra. **Corpo**: rapporto vita/altezza con
le fasce di rischio, vita/fianchi, grasso stimato dalle misure accanto a
quello della bilancia. **Ritmo**: la variazione della media settimanale delle
ultime 8 settimane, la settimana migliore e il calo settimanale che serve per
arrivare all'obiettivo in tempo. **Abitudini**: le ultime 5 settimane giorno
per giorno, i conteggi degli ultimi 30 giorni e le streak. Poi il
grafico del peso con la traiettoria verso l'obiettivo e media mobile, grafico
della composizione corporea con 14 metriche selezionabili, statistiche
(media settimanale, ritmo giornaliero, data stimata di arrivo, anticipo o
ritardo sulla traiettoria).

**Registro** — storico completo con la variazione di ogni metrica rispetto
alla rilevazione precedente, dettaglio giorno per giorno, inserimento manuale
e riepilogo settimanale.

**Misure** — circonferenze del corpo in centimetri: collo, spalle, petto,
vita, fianchi, bicipite, coscia e polpaccio. Tabella con una colonna per
misurazione, come sul foglio di calcolo: sotto ogni valore la variazione
sulla precedente, in fondo la somma di tutte le misure e, nell'ultima colonna,
il totale dalla prima. In cima i centimetri persi in totale, la vita e il
rapporto vita/altezza e vita/fianchi. La percentuale di grasso viene stimata
anche dalle misure (formula della US Navy, da collo, vita e altezza; per le
donne anche i fianchi, il sesso si imposta nelle Impostazioni) e messa sullo
stesso grafico di quella della bilancia. Poi il grafico di una misura alla
volta e il confronto tra due date qualsiasi. Le prime misurazioni arrivano dal file `Misure.xlsx`
e vengono caricate da sole la prima volta che apri l'app aggiornata.

**Calendario** — un mese alla volta, segni i giorni con dieta, allenamento,
10.000 passi, sgarro e riposo. In cima quattro streak: una per abitudine e
una complessiva. Uno sgarro isolato non spezza la streak della dieta, due di
fila sì; stessa regola per il riposo sull'allenamento. La complessiva conta
i giorni con almeno 2 tra dieta, allenamento e passi.

Le **fasi** dividono il percorso in periodi (definizione, mantenimento…),
ognuno con date, colore, note e i suoi obiettivi: peso o grasso a fine fase,
chili da perdere, una misura del corpo entro tot centimetri, un'abitudine per
almeno N giorni a settimana, un massimo di sgarri, oppure un obiettivo libero
da spuntare a mano. Gli obiettivi si verificano da soli con le pesate, le
misure e il calendario che cadono dentro la fase (in corso, in linea,
raggiunto, mancato); i giorni della fase hanno una striscia del suo colore nel
calendario, e la fase in corso compare nel riepilogo della dashboard e nel
report mensile. In fondo, l'**effetto
delle abitudini sul peso**: per ogni abitudine il calo medio delle settimane
in cui l'hai rispettata contro quello delle altre.

**Allenamento** — scheda e logbook. In cima il prossimo giorno della scheda,
con i suoi esercizi e il tasto per iniziare; sotto la settimana in corso, il
volume, i record. Ogni giorno ha un suo colore, lo stesso in scheda, logbook e
calendario della settimana. La scheda è divisa in giorni (la prima
arriva dal file `Scheda.xlsx`): per ogni esercizio gruppo muscolare, serie,
ripetizioni, recupero e note, oppure i km per il cardio. Da **Modifica scheda**
aggiungi, togli, riordini o sostituisci gli esercizi e crei, rinomini o sposti i
giorni; i carichi restano legati al nome dell'esercizio, quindi tornando a uno
già fatto ritrovi il suo storico. **Dal catalogo** pesca tra circa 870 esercizi
con due foto ciascuno (posizione iniziale e finale), filtrati per muscolo,
attrezzo e tipo, con muscoli coinvolti e istruzioni; il nome nella scheda lo
scegli tu. Con ⇄ un esercizio si sostituisce con uno del catalogo, oppure gli si
collegano solo le foto. Le miniature compaiono nella scheda e durante
l'allenamento, e toccandole si apre la scheda dell'esercizio. Il catalogo è
[free-exercise-db](https://github.com/yuhonas/free-exercise-db), di pubblico
dominio, con nomi e istruzioni in inglese: file e foto vengono letti da GitHub
solo quando servono, quindi senza rete restano soltanto le foto. **Inizia allenamento** apre la sessione del
giorno con i carichi dell'ultima volta già suggeriti: spunti ✓ una serie per
confermarla (parte il timer di recupero), oppure scrivi kg e ripetizioni. La
sessione in corso si salva da sola, si può chiudere l'app e riprenderla; al
salvataggio il giorno viene segnato come allenamento nel calendario. Il
logbook elenca le sessioni settimana per settimana, con volume, serie, durata e
record battuti; ognuna si modifica o si ripete. **Progressi** mostra per ogni esercizio il 1RM stimato
(formula di Epley) e il carico massimo nel tempo, le ripetizioni per gli
esercizi a corpo libero, distanza e passo per il cardio. L'ultimo allenamento e
il prossimo giorno della scheda compaiono nel riepilogo della dashboard, il
mese di allenamento nel report.

**Report mensile** — dal menu o dal riepilogo: una pagina chiara con peso,
grafico del mese, composizione, misure, abitudini, allenamento, traguardi
raggiunti e foto prima/ora, pronta da stampare o salvare in PDF.

**Foto** — per ogni sessione tre pose: frontale, laterale e retro. Confronto
tra due sessioni a scelta, affiancate, con un cursore che scorre dal prima al
dopo o sovrapposte in trasparenza, su una posa o su tutte e tre insieme, con la variazione di peso, grasso e
muscoli tra le due date (presa dalla pesata più vicina, entro 3 giorni).
La sequenza di una singola posa mostra tutta la trasformazione in ordine; a
tutto schermo si sfoglia con le frecce o con lo swipe. Con **Allinea** ogni
foto si zooma e si sposta (trascinando, con la rotella o con il pizzico)
tenendo in trasparenza un'altra foto della stessa posa come riferimento, così
le proporzioni combaciano; l'inquadratura vale in tutte le viste e
l'originale resta intatto. **Allinea automaticamente** riconosce spalle,
bacino, ginocchia e caviglie nelle due foto e calcola zoom e spostamento da
solo: il riconoscitore ([MediaPipe Pose](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker),
circa 10 MB) viene scaricato da Internet solo al primo utilizzo e gira nel
browser, le foto non vengono inviate a nessuno. Insieme al catalogo degli
esercizi, è l'unica funzione che ha bisogno della rete. Le foto vengono
ridimensionate (lato lungo 1600 px) e ripulite dai dati EXIF, GPS compreso,
già nel browser prima dell'invio. Serve il server: aprendo `index.html` a mano
la sezione resta disattivata.

**Traguardi** — costruiti automaticamente dal peso di partenza: i `-5 kg`,
`-10 kg`…, le soglie BMI (obesità, sovrappeso, normopeso) calcolate
sull'altezza, e le soglie tonde (sotto i 100, sotto i 90…). Più i traguardi
della vita: le soglie del rapporto vita/altezza (0,60, 0,55, 0,50) e le
decine tonde di centimetri.

**Import dalla bilancia** — carichi l'export `.xls` e scegli quali singole
pesate importare. Il parser BIFF8 è scritto in JavaScript puro: nessuna
libreria, funziona anche offline.

---

## Metriche lette dalla bilancia

Peso, BMI, grasso corporeo, massa grassa, massa muscolare, acqua corporea,
grasso viscerale, grasso sottocutaneo, muscolo scheletrico, proteine,
massa magra, massa ossea, metabolismo basale, rapporto muscolare,
età del corpo, tipo di corpo.

---

## Installazione su Proxmox (container LXC)

### 1. Crea il container — sul nodo Proxmox

Prima guarda cosa hai a disposizione: il nome dello storage cambia da
installazione a installazione (`local-lvm` con LVM-thin, `local-zfs` su ZFS,
`local` se usi una directory).

```bash
# storage che possono ospitare il disco di un container
pvesm status --content rootdir

# template gia' scaricati
pveam list local | grep debian
```

Se il template Debian 12 non c'e':

```bash
pveam update
pveam available --section system | grep debian-12
pveam download local debian-12-standard_12.12-1_amd64.tar.zst
```

Poi crea il container, sostituendo `STORAGE` e il nome del template con i tuoi:

```bash
STORAGE=local-lvm

pct create 120 local:vztmpl/debian-12-standard_12.12-1_amd64.tar.zst \
  --hostname rinascita \
  --cores 1 --memory 512 --swap 512 \
  --rootfs ${STORAGE}:4 \
  --net0 name=eth0,bridge=vmbr0,ip=dhcp \
  --unprivileged 1 \
  --onboot 1

pct start 120
```

Sostituisci `120` con un ID libero. Se preferisci lasciar scegliere il primo
storage adatto: `STORAGE=$(pvesm status --content rootdir | awk 'NR==2{print $1}')`.

### 2. Installa l'app — dentro il container

```bash
pct enter 120

apt-get update && apt-get install -y git
git clone https://github.com/anticristiancpu/rinascita /opt/rinascita-src
bash /opt/rinascita-src/deploy/install.sh
```

Lo script installa Python 3 se manca, crea l'utente di sistema `rinascita`,
copia l'app in `/opt/rinascita`, prepara `/var/lib/rinascita` per i dati e
avvia il servizio systemd.

Alla fine ti stampa l'indirizzo, del tipo `http://192.168.1.42:8765`.

### 3. Aggiornamenti

```bash
cd /opt/rinascita-src && git pull && bash deploy/install.sh
```

Rieseguire l'installer è sicuro: aggiorna i file e riavvia il servizio,
**non tocca mai i dati**.

---

## Dove finiscono i dati

| Cosa | Dove |
|---|---|
| Rilevazioni e parametri | `/var/lib/rinascita/dati.json` |
| Copie giornaliere | `/var/lib/rinascita/backup/` (ultime 30) |
| Foto | `/var/lib/rinascita/foto/` (in `dati.json` restano solo i nomi dei file) |

Ogni modifica viene scritta subito, in modo atomico (file temporaneo + rename),
così un'interruzione non può corrompere lo storico. Prima della prima scrittura
di ogni giornata viene messa da parte una copia.

Il browser tiene comunque una copia locale come rete di sicurezza, ma **il file
sul server è la fonte di verità**: all'avvio l'app legge da lì.

### Backup

`dati.json` è un JSON leggibile: copialo e sei a posto.

```bash
# dal tuo PC
scp root@192.168.1.42:/var/lib/rinascita/dati.json ~/rinascita-backup.json
```

Le foto non sono dentro `dati.json` e non finiscono nei backup giornalieri:
copia anche la cartella `foto/`.

```bash
scp -r root@192.168.1.42:/var/lib/rinascita/foto ~/rinascita-foto
```

Dall'app, in Impostazioni, ci sono anche **Esporta JSON** e **Esporta CSV**.

---

## Comandi utili

```bash
systemctl status rinascita     # stato
journalctl -u rinascita -f     # log in tempo reale
systemctl restart rinascita    # riavvio
```

---

## Configurazione

Si imposta tutto da variabili d'ambiente, nel file
`/etc/systemd/system/rinascita.service`:

| Variabile | Default | A cosa serve |
|---|---|---|
| `RINASCITA_HOST` | `127.0.0.1` | Indirizzo di ascolto (`0.0.0.0` per la LAN) |
| `RINASCITA_PORT` | `8765` | Porta |
| `RINASCITA_DATA` | cartella dell'app | Dove tenere `dati.json` e i backup |
| `RINASCITA_BACKUP` | `30` | Copie giornaliere da conservare (`0` disattiva) |
| `RINASCITA_BROWSER` | automatico | `1` apre il browser all'avvio, `0` mai |

Dopo una modifica: `systemctl daemon-reload && systemctl restart rinascita`.

---

## Uso in locale, senza server

Su Windows, doppio clic su `Avvia.bat`. Su Linux o macOS:

```bash
python3 server.py
```

Ascolta solo su `127.0.0.1` e apre il browser da solo. I dati finiscono in
`dati.json` accanto all'app.

Aprendo `index.html` con un doppio clic l'app funziona lo stesso, ma i dati
restano nel browser e non vengono scritti su file: l'indicatore in alto a
destra te lo dice.

---

## Sicurezza

**L'app non ha autenticazione.** Chiunque raggiunga la porta può leggere e
modificare i dati, foto comprese. Va bene su una LAN domestica; non esporla su Internet così
com'è. Se ti serve, mettici davanti un reverse proxy con autenticazione
(Caddy, nginx, Authelia) o raggiungila via VPN o Tailscale.

Il servizio systemd gira come utente non privilegiato, con `ProtectSystem=strict`,
e può scrivere soltanto nella cartella dei dati.

---

## Struttura

```
index.html            l'applicazione (HTML, CSS e JS in un file solo)
xls.js                lettore .xls BIFF8/OLE2 in JavaScript puro
server.py             server e persistenza (solo libreria standard)
Avvia.bat             avvio con doppio clic su Windows
deploy/install.sh     installazione come servizio systemd
deploy/rinascita.service
```

Nessun build, nessun `npm install`, nessun database.
