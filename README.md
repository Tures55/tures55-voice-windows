# Tures55 Voice for Windows — several text-to-speech engines in one interface

**Più motori di sintesi vocale (CosyVoice, Drama 3, OmniVoice, VoxCPM2, Higgs, Qwen3, NeuTTS Mini…) in una sola interfaccia, senza modificare i motori.**
**Several text-to-speech engines (CosyVoice, Drama 3, OmniVoice, VoxCPM2, Higgs, Qwen3, NeuTTS Mini…) in one interface, without changing the engines.**

Il programma installato si chiama **Tures55 Voice**. È gratuito; il codice sorgente completo lo riceve chi fa una donazione, per uso personale.
The installed program is called **Tures55 Voice**. It is free; donors receive the complete source code, for personal use.

[![Download totali / Total downloads](https://img.shields.io/github/downloads/Tures55/tures55-voice-windows/Tures55-Voice-Setup.exe?label=download%20totali&displayAssetName=false&style=for-the-badge&color=brightgreen)](https://github.com/Tures55/tures55-voice-windows/releases/latest) [![Download ultima versione / Latest version downloads](https://img.shields.io/github/downloads/Tures55/tures55-voice-windows/latest/Tures55-Voice-Setup.exe?label=ultima%20versione&displayAssetName=false&style=for-the-badge&color=brightgreen)](https://github.com/Tures55/tures55-voice-windows/releases/latest)

### ⭐ [Ti piace? Metti una stella / Like it? Star this project](https://github.com/Tures55/tures55-voice-windows)

Basta un clic sulla stella ⭐ in alto a destra di questa pagina: aiuta altre persone a trovarlo. / One click on the ⭐ at the top right of this page helps others find it.

## ⬇️ Scarica / Download

### **[⬇️ Scarica Tures55 Voice per Windows / Download for Windows](https://github.com/Tures55/tures55-voice-windows/releases/latest/download/Tures55-Voice-Setup.exe)**

Il clic scarica subito `Tures55-Voice-Setup.exe`, sempre l'ultima versione: aprilo e segui i passi. Il programma installato poi si aggiorna da solo.
One click downloads `Tures55-Voice-Setup.exe`, always the latest version: open it and follow the steps. The installed program then updates itself.

### **[🍎 Scarica Tures55 Voice per Mac / Download for Mac](https://github.com/Tures55/tures55-voice-windows/releases/latest/download/Tures55-Voice-Mac.dmg)**

Solo Mac con chip Apple (M1, M2, M3, M4). Apri il `.dmg` e trascina Tures55 Voice in Applicazioni. Il programma non ha la firma a pagamento di Apple: **la prima volta** fai clic col tasto destro su Tures55 Voice → **Apri** → **Apri**. Sul Mac per ora ci sono i motori Reverb e OmniVoice, sulla scheda video del chip, e NeuTTS Mini, sul processore; l'aggiornamento non è automatico: il programma avvisa e apre la pagina della nuova versione.
Apple chip Macs only (M1, M2, M3, M4). Open the `.dmg` and drag Tures55 Voice to Applications. The program is not signed with a paid Apple certificate: **the first time** right-click Tures55 Voice → **Open** → **Open**. On the Mac the Reverb and OmniVoice engines, on the chip's graphics, and NeuTTS Mini, on the processor, are available for now; updates are not automatic: the program tells you and opens the new version's page.

<sub>Tutte le versioni / All versions: [Releases](https://github.com/Tures55/tures55-voice-windows/releases) · Novità in arrivo / Coming next: [NOVITA_IN_ARRIVO.md](NOVITA_IN_ARRIVO.md)</sub>

## 🎬 Video guida / Video guide

[![Guarda la guida in video / Watch the video guide](https://img.youtube.com/vi/s2FTqN07yHs/maxresdefault.jpg)](https://youtu.be/s2FTqN07yHs)

**[▶️ Italiano](https://youtu.be/s2FTqN07yHs)** · **[▶️ English](https://youtu.be/Y8jzV_W330g)** · [Español](https://youtu.be/DV9BYiMNJAo) · [Français](https://youtu.be/ICYUCa6As_8) · [Deutsch](https://youtu.be/--x-l6GH6To) · [Português](https://youtu.be/I7Hc1YSOu4k)

Dall'installazione alla prima voce generata, in poco più di 4 minuti. / From installation to the first generated voice, in just over 4 minutes.

🌐 **Sito / Website:** [tures55.github.io/voice](https://tures55.github.io/voice/) ([English](https://tures55.github.io/voice/en/))

### Cosa serve / What you need

- Windows 10 o Windows 11 con una scheda video NVIDIA, oppure un Mac con chip Apple (M1 o più nuovo) con almeno 8 GB di memoria. Il motore NeuTTS Mini non usa la scheda video: lavora col solo processore. / Windows 10 or 11 with an NVIDIA graphics card, or an Apple chip Mac (M1 or newer) with at least 8 GB of memory. The NeuTTS Mini engine does not use the graphics card: it runs on the processor only.
- Lo spazio su disco per i motori di sintesi vocale (occupano parecchi gigabyte). / Disk space for the speech engines (several gigabytes).
- Una connessione a internet al primo avvio: il programma scarica da solo Python e i motori che scegli, nella cartella che scegli tu (anche su un altro disco). / An internet connection on first start: the program downloads Python and the engines you choose by itself, into the folder you choose (even on another drive).

---

## 🇮🇹 Italiano

Tures55 Voice scarica e accende da solo i motori di sintesi vocale che scegli e li fa usare tutti dalla stessa finestra, senza dover preparare le tele di ComfyUI. Alcuni motori hanno una licenza propria (per esempio solo uso non commerciale): il programma la mostra prima di scaricarli.

- **Tre pannelli**: **Voce** (la voce di riferimento, velocità e formanti), **Motore** (uno o più motori, il primo è il predefinito), **Testo** (Karaoke a blocchi: si genera per blocchi, ognuno col suo motore e il suo seme).
- **Parole illuminate**: dopo ogni Genera il testo si allinea con l'audio, così si sente quale parola sta parlando.
- **Audio generati**: forma d'onda vera, ascolto da un punto, ritagli, voce e strumentale separati, esportazione in FLAC, WAV e MP3.
- **Velocità e formanti** sulla voce di riferimento e sulla voce generata, con anteprima e preset.
- **Musica** (dalla 0.4.0): canzoni con ACE Music e YuE2-RS, anche a tratti (ogni parte è un blocco e si rifà da sola), nodo Piano Roll per lo spartito e nodo **Effetti** (sussurro, riverbero con stanze vere, eco, mastering).
- **Monta il video in OpenReel** (dalla 0.6.0, solo Windows): «Apri in OpenReel» porta la voce in un programma gratuito per montare i video, una frase per pezzo col suo testo. Correggi il testo o rifai una frase là, e la correzione torna in Voice; poi esporti il video coi sottotitoli. Si scarica da solo la prima volta (circa 300 MB).
- **Doppiaggio con REAPER** (dalla 0.4.0): «Apri in REAPER» porta video, voce e sottotitoli; ogni frase si rifà direttamente da REAPER, anche un pezzo solo, e la voce nuova torna da sola al suo posto. Dal nodo video si esporta l'mp4 finito.
  > ⚠️ **Il doppiaggio dei video non funziona ancora su un PC nuovo**, né con REAPER né con OpenReel: servono componenti che l'installatore non scarica ancora (modello Whisper grande, libreria `transformers`, separatore della voce). La sola voce, senza video da doppiare, funziona per intero.
- **Contatore delle frasi** (dalla 0.4.1): a ogni passaggio verso REAPER e DaVinci Resolve il programma controlla che ogni frase sia arrivata e si senta; se ne manca una dice numero, minuto e testo.
- **Tagli 10A / 10B** (dalla 0.5.0): tagli una frase in REAPER e sposti il secondo pezzo; Voice, il video e DaVinci Resolve tengono lo stesso spazio, e si può rifare solo la voce di 10B.
- **REAPER e DaVinci Resolve con qualsiasi voce** (dalla 0.5.0), anche senza video: testi, pause e voci corrette in REAPER tornano nel progetto, come i sottotitoli corretti in Resolve.
- **NeuTTS Mini** (dalla 0.5.1): il motore più leggero, circa 0,3 GB da scaricare, senza scheda video. Copia una voce di riferimento o usa una delle 20 voci pronte, due italiane.
- **Salvataggi più sicuri** (dalla 0.5.2): progetti, doppiaggi e scambi con REAPER e Resolve non restano a metà, uno scaricamento interrotto riparte da dove era arrivato e il programma chiede conferma prima di chiudersi durante un lavoro.
- **REAPER già pronto per il doppiaggio**: le [Personalizzazioni REAPER](https://github.com/Tures55/tures55-reaper-personalizzazioni) mettono con un doppio clic griglie di pulsanti, strumenti per le pause del parlato, tema, estensioni e il pulsante T55 V con i tasti di Voice.
- Il programma **non parte con Windows** e alla chiusura libera la scheda video.
- Anche **per Mac** con chip Apple (M1-M4), con i motori Reverb, OmniVoice e NeuTTS Mini.
- Interfaccia in italiano e inglese; menu Aiuto con «Segnala un problema» e gli aggiornamenti.

![La voce in OpenReel, una frase per pezzo / The voice in OpenReel, one clip per sentence](presentazione/0.6.0/sola_voce.jpg)

OpenReel Video è di [Augustus Otu](https://github.com/Augani/openreel-video) e dei suoi collaboratori (licenza MIT). Quella che si scarica da qui è una versione modificata per Tures55 Voice, non fatta né controllata da loro: per i problemi scrivi [qui](https://github.com/Tures55/tures55-voice-windows/issues).

### Conteggio anonimo dei computer
Una volta al giorno il programma scarica un file di pochi byte da GitHub: serve solo a contare quanti computer lo usano. Non manda nomi, codici o contenuti. Come per ogni scaricamento, GitHub vede l'indirizzo Internet; noi vediamo solo il totale. Si spegne dal menu ☰ → Aiuto, togliendo la spunta a «Conteggio anonimo dei computer».

### Licenza
Gratuita per uso personale. Puoi condividere l'installatore originale, gratis e senza modificarlo, indicando questa pagina ufficiale: https://github.com/Tures55/tures55-voice-windows

Se ti è utile puoi sostenerlo: https://buymeacoffee.com/tures1955

---

## 🇬🇧 English

Tures55 Voice downloads and starts the text-to-speech engines you choose and lets you use all of them from one window, without preparing ComfyUI workflows. Some engines have their own license (for example non-commercial use only): the program shows it before downloading them.

- **Three panels**: **Voice** (reference voice, speed and formants), **Engine** (one or more engines, the first is the default), **Text** (block-wise karaoke: generated block by block, each block with its own engine and seed).
- **Highlighted words**: after each Generate the text is aligned with the audio, so you can see which word is being spoken.
- **Generated audio**: real waveform, listen from any point, trimming, voice and instrumental separated, export to FLAC, WAV and MP3.
- **Speed and formants** on the reference voice and on the generated voice, with preview and presets.
- **Music** (since 0.4.0): songs with ACE Music and YuE2-RS, also part by part (each part is a block and can be redone on its own), a Piano Roll node for the score and an **Effects** node (whisper, reverb with real rooms, echo, mastering).
- **Edit the video in OpenReel** (since 0.6.0, Windows only): "Apri in OpenReel" (Open in OpenReel) brings the voice into a free video editor, one clip per sentence with its text. Correct the text or redo a sentence there, and the correction goes back to Voice; then export the video with subtitles. It downloads by itself the first time (about 300 MB).
- **Dubbing with REAPER** (since 0.4.0): "Open in REAPER" brings video, voice and subtitles; each sentence can be redone straight from REAPER, even a single piece, and the new voice goes back into place by itself. The video node exports the finished mp4.
  > ⚠️ **Video dubbing does not work yet on a new PC**, with REAPER or with OpenReel: it needs components the installer does not download yet (large Whisper model, `transformers` library, voice separator). Voice only, without a video to dub, works completely.
- **Sentence counter** (since 0.4.1): at every step to REAPER and DaVinci Resolve the program checks that each sentence arrived and can be heard; if one is missing it tells you its number, minute and text.
- **10A / 10B cuts** (since 0.5.0): cut a sentence in REAPER and move the second piece; Voice, the video and DaVinci Resolve keep the same gap, and you can redo only 10B's voice.
- **REAPER and DaVinci Resolve with any voice project** (since 0.5.0), even without a video: texts, pauses and voices corrected in REAPER return to the project, and so do subtitles corrected in Resolve.
- **NeuTTS Mini** (since 0.5.1): the lightest engine, about 0.3 GB to download, no graphics card. It clones a reference voice or uses one of 20 ready-made voices, two of them Italian.
- **Safer saving** (since 0.5.2): projects, dubbings and exchanges with REAPER and Resolve are never left half-written, an interrupted download resumes from where it was, and the program asks before closing during a job.
- **REAPER ready for dubbing**: the [REAPER Customisations](https://github.com/Tures55/tures55-reaper-personalizzazioni) add, with a double click, button grids, speech-pause tools, theme, extensions and the T55 V button with Voice's shortcuts.
- The program **does not start with Windows** and frees the graphics card when it closes.
- Also **for Mac** with Apple chip (M1-M4), with the Reverb, OmniVoice and NeuTTS Mini engines.
- Italian and English interface; Help menu with "Report a problem" and the updates.

OpenReel Video is by [Augustus Otu](https://github.com/Augani/openreel-video) and contributors (MIT licence). The one downloaded from here is a version modified for Tures55 Voice, neither made nor checked by them: please report problems [here](https://github.com/Tures55/tures55-voice-windows/issues).

### Anonymous computer count
Once a day the program downloads a tiny file from GitHub, only to count how many computers use it. It sends no names, identifiers or content. As with any download, GitHub sees the Internet address; we only see the total. To turn it off, open menu ☰ → Help and untick "Anonymous computer count".

### License
Free for personal use. You may share the original installer, free of charge and unmodified, linking to this official page: https://github.com/Tures55/tures55-voice-windows

If you find it useful you can support it: https://buymeacoffee.com/tures1955
