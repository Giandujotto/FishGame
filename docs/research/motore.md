# Quale motore per FishGame: Godot, Unity o Unreal

Ricerca del 31 dicembre 2026. I numeri tra parentesi quadre rimandano alle fonti in fondo. **[Opinione]** segna una valutazione di chi scrive, **[Non confermato]** un'informazione senza fonte ufficiale letta.

## Sintesi

1. I fatti favoriscono **Godot 4.8**: è gratuito e senza soglie, ha scene in testo leggibile e si importa, si prova e si esporta da riga di comando.
2. **Unity 6.7 LTS** è la seconda scelta: gratis sotto 200.000 $, ottima automazione e strumenti Steam ufficiali, ma sconsiglia di scrivere a mano i file delle scene.
3. **Unreal 5.9** è il meno adatto: l'editor raccomanda 32 GB di RAM e 8 GB di memoria video, e Unreal 6 non avrà i Blueprint.
4. Il punto debole di Godot è Steam: la libreria principale, GodotSteam, dichiara una licenza "MIT No-AI" da chiarire prima di usarla con Claude Code.
5. Nessuna fonte garantisce 60 fps sulla GTX 1050 Ti: serve un piccolo prototipo con acqua e pesci prima di decidere.

## Confronto

| | Godot 4.8 | Unity 6.7 LTS | Unreal 5.9 |
|---|---|---|---|
| Uscita | 10 dicembre 2026 [1] | 9 dicembre 2026 [8] | 10 dicembre 2026 [19] |
| Costo | Zero, licenza MIT [2] | Zero sotto 200.000 $ in 12 mesi [9] | 5% oltre 1 milione di $ per prodotto [20] |
| Scene | Testo, in gran parte leggibile [3] | Testo YAML, da non modificare a mano [11] | Binarie (.uasset) [22] |
| .exe da riga di comando | Sì [4] | Sì [12] | Sì [23] |
| RAM per l'editor | 8 GB raccomandati [5] | 8 GB minimi raccomandati [14] | 32 GB raccomandati [24] |
| Spazio su disco | 2 GB con i modelli di esportazione [5] | Non dichiarato [14] | Non dichiarato [24] |
| Steam | Librerie della comunità [26][28] | Pacchetto ufficiale o Steamworks.NET [16][17] | Modulo ufficiale incluso [25] |

## 1. Costi e licenza

- **Godot:** licenza MIT. Il gioco resta di chi lo crea; basta includere l'avviso di licenza, per esempio nei titoli di coda [2].
- **Unity Personal:** gratuito finché entrate e finanziamenti restano entro 200.000 $ in 12 mesi. I termini escludono royalty e "runtime fee" per i progetti fatti con Unity 6 [9]. Oltre la soglia serve Pro, da 2.310 $ l'anno [10].
- **Unreal:** 5% dei ricavi lordi oltre il primo milione di dollari per prodotto, 3,5% se il gioco esce anche su Epic Games Store prima o insieme agli altri negozi [20].

Con tutti e tre, Steam chiede 100 $ per gioco, recuperabili dopo 1.000 $ di ricavi [30].

## 2. File di testo e riga di comando

È il criterio che separa di più i motori, perché Claude Code scrive file e lancia comandi.

**Godot.** Le scene `.tscn` sono in gran parte leggibili e si possono scrivere a mano; al salvataggio l'editor elimina commenti e valori predefiniti [3]. Da riga di comando si avvia senza finestra, si importano asset, si controlla la sintassi e si esporta l'`.exe`, dopo aver installato i modelli di esportazione [4]. Per i test serve un componente della comunità come gdUnit4, la cui tabella indica la 4.8 solo nel ramo 7.0, non ancora stabile [7].

**Unity.** Il manuale dice: "Avoid generating or editing Unity YAML files directly" [11]. Conviene quindi costruire le scene con codice C#. Esportazione [12] e test [13] sono documentati, e Unity CLI, gratuito, pilota l'editor anche tramite agenti [15]. La licenza Personal si attiva solo accedendo a Unity Hub: lo fa la persona [18].

**Unreal.** Gli asset sono binari [22]. Si lavora con C++ e Python, e la 5.9 collega Claude Code all'editor, ma il server MCP è sperimentale e parte insieme all'editor [19]. L'esportazione da riga di comando è documentata [23].

## 3. Grafica e prestazioni sul PC di riferimento

**Pesci.** Godot ha una guida ufficiale per animare migliaia di pesci con uno shader, "even on low-end hardware", ma senza misure in fps [6]. Unity offre GPU Resident Drawer, che alleggerisce la CPU con molti oggetti [31].

**Acqua.** Nessuno offre un'acqua stilizzata pronta per questo PC:

- in Godot si scrive uno shader; le texture di profondità e schermo, utili per schiuma e trasparenza, ci sono in tutti i renderer [32];
- in Unity il sistema d'acqua esiste solo in HDRP, non in URP [33], la pipeline più adatta a un PC modesto **[Opinione]**;
- in Unreal il plugin Water è sperimentale [34].

**Requisiti.** Il PC supera i requisiti raccomandati di Godot, pensati però per progetti semplici [5], e il minimo di Unity [14]. È sotto quelli raccomandati per l'editor di Unreal, dove Lumen richiede almeno una RTX serie 2000 e andrebbe spento [24].

**Scheda video.** Il PC di riferimento ha una GTX 1050 Ti da 4 GB, misurata con nvidia-smi. I driver ottimizzati per i giochi sono finiti nell'ottobre 2025; quelli di sicurezza arrivano fino all'ottobre 2028 [36].

**[Opinione]** Un low-poly con poche luci sembra alla portata di Godot e Unity su questa scheda, ma va misurato.

## 4. Steam e Steam Deck

**Cloud.** Steam Auto-Cloud funziona "without writing code" con qualsiasi motore [29]. La libreria serve quindi soprattutto per gli obiettivi.

**Godot.**

- **GodotSteam** è mantenuta: la 4.24 dell'8 novembre 2026 supporta Godot 4.8 [26]. Il 12 dicembre il progetto ha lasciato GitHub per Codeberg [27]. Il readme indica una licenza **"MIT No-AI"** e vieta contributi scritti con modelli linguistici [37]; il Godot Asset Store riporta invece "MIT" [38].
- **Foundation for Steamworks**, con licenza Apache 2.0, offre obiettivi e statistiche. L'ultima versione, di ottobre 2026, è segnata come instabile dall'autore [28].

**Unity.** La 6.7 ha un profilo Steam e un pacchetto opzionale per gli obiettivi [16]. In alternativa c'è Steamworks.NET, della comunità [17].

**Unreal.** Il modulo Steam incluso copre obiettivi e cloud [25].

**Steam Deck.** I giochi Windows girano tramite Proton, e la maggior parte funziona subito [39]. Godot esporta anche per Linux [40]. La verifica Deck richiede comandi completi da controller [41], che SPEC.md non prevede ancora.

## 5. Facilità, documentazione e rischi

- **Godot:** guida ufficiale al primo gioco 3D [42]. **[Opinione]** È il più semplice da imparare, ma ha meno materiale 3D pronto.
- **Unity:** il percorso gratuito Unity Essentials dura circa due settimane e non richiede esperienza [43]. Unity 7 è previsto per l'inizio del 2027; la 6.7 riceve correzioni per due anni [8].
- **Unreal:** ha una serie introduttiva ufficiale [44], ma Unreal 6 non includerà i Blueprint, sostituiti dal linguaggio Verse [21].

**IA e Steam.** Valve chiede di dichiarare i contenuti generati con l'IA che arrivano ai giocatori, come immagini, suoni e testi. Non nomina il codice [45].

## Quando la scelta cambierebbe

- **Verso Unity:** se la licenza di GodotSteam vieta progetti fatti con l'IA e l'alternativa non funziona, se il prototipo raggiunge i 60 fps solo lì, o se contano di più asset pronti e corsi.
- **Verso Unreal:** solo con una grafica realistica e un PC da almeno 32 GB di RAM e 8 GB di memoria video.
- **Resta Godot:** se contano soprattutto l'autonomia di Claude Code, il costo zero e un editor leggero.

## Rischi e punti non verificati

1. **Licenza di GodotSteam.** Testo non letto: Codeberg mostra un controllo anti-bot. Non si sa se limiti anche i giochi scritti con l'IA. Va aperta da una persona nel browser.
2. **60 fps sulla GTX 1050 Ti.** Nessuna misura trovata per i tre motori.
3. **Memoria video del PC.** Verificata dopo la ricerca: 4 GB.
4. **Spazio su disco di Unity e Unreal.** Nessun dato ufficiale; per Unreal alcuni utenti parlano di oltre 100 GB. **[Non confermato]**
5. **Licenza di Unreal e Unreal 6.** Il sito di Epic ha rifiutato la lettura diretta: i dati vengono dagli estratti di ricerca.
6. **Formato .uasset.** Le fonti sul formato binario sono vecchie; nessuna pagina della 5.9 lo conferma o lo smentisce.
7. **Driver NVIDIA.** Date riportate dalla stampa, non da NVIDIA.
8. **gdUnit4 con Godot 4.8.** Da provare.
9. **Versioni recenti.** Tutte e tre sono uscite a dicembre 2026: possibili difetti non ancora noti.

## Fonti

Consultate il 31 dicembre 2026. Con (R) sono segnate quelle lette solo come estratto nei risultati di ricerca.

**Godot**

- [1] Download per Windows: https://godotengine.org/download/windows/
- [2] Licenza: https://godotengine.org/license/
- [3] Formato TSCN: https://docs.godotengine.org/en/stable/engine_details/file_formats/tscn.html
- [4] Riga di comando: https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html
- [5] Requisiti di sistema: https://docs.godotengine.org/en/stable/about/system_requirements.html
- [6] Animare migliaia di pesci: https://docs.godotengine.org/en/stable/tutorials/performance/vertex_animation/animating_thousands_of_fish.html
- [7] gdUnit4 (R): https://github.com/godot-gdunit-labs/gdUnit4
- [32] Confronto tra renderer: https://docs.godotengine.org/en/stable/tutorials/rendering/renderers.html
- [40] Supporto console e Steam Deck, pagina della 4.4 (R): https://docs.godotengine.org/en/4.4/tutorials/platform/consoles.html
- [42] Primo gioco 3D: https://docs.godotengine.org/en/stable/getting_started/first_3d_game/index.html

**Unity**

- [8] Annuncio di Unity 6.7 LTS: https://unity.com/blog/unity-6.7-lts-is-now-available
- [9] Termini del software: https://unity.com/legal/editor-terms-of-service/software
- [10] Prezzi: https://unity.com/products/pricing-updates
- [11] UnityYAML: https://docs.unity.com/en-us/engine/6000.7/manual/working-with-scenes/text-scene-format/unity-yaml
- [12] Riga di comando dell'editor: https://docs.unity.com/en-us/engine/6000.7/manual/unity-editor/command-line-arguments/editor
- [13] Test da riga di comando: https://docs.unity.com/en-us/engine/6000.7/manual/programming-environment/test-framework-introduction/reference-command-line
- [14] Requisiti di sistema: https://docs.unity.com/en-us/engine/6000.7/manual/get-started/install-and-upgrade/getting-started-installing-unity/system-requirements
- [15] Unity CLI: https://docs.unity.com/en-us/unity-cli/replace-mcp-server-unity-cli
- [16] Profilo Steam: https://docs.unity.com/en-us/engine/6000.7/manual/platform-specific/steam
- [17] Steamworks.NET: https://github.com/rlabrecque/Steamworks.NET/releases
- [18] Attivazione della licenza, pagina della 6.6 (R): https://docs.unity.com/en-us/engine/6000.6/manual/get-started/install-and-upgrade/licenses-and-activation/managing-your-unity-license
- [31] GPU Resident Drawer, pagina della 6.6 (R): https://docs.unity.com/en-us/engine/6000.6/manual/analysis/graphics-performance-profiling/in-urp/reduce-draw-calls-urp/reduce-rendering-work-on-cpu/gpu-resident-drawer
- [33] Confronto tra pipeline (R): https://docs.unity3d.com/6000.5/Documentation/Manual/render-pipelines-feature-comparison.html
- [43] Unity Essentials (R): https://learn.unity.com/pathway/unity-essentials

**Unreal**

- [19] Annuncio di Unreal 5.9: https://forums.unrealengine.com/t/unreal-engine-5-9-released/2880274
- [20] Licenza (R): https://www.unrealengine.com/license e https://www.unrealengine.com/news/whats-changing-in-the-unreal-engine-eula-with-5-9
- [21] Blueprint e Unreal 6 (R): https://www.unrealengine.com/news/an-update-on-blueprints-and-the-path-to-ue6
- [22] Confronto di asset (R): https://www.unrealengine.com/en-US/blog/diffing-unreal-assets e discussione sul formato testuale: https://forums.unrealengine.com/t/saving-assets-as-text/3927
- [23] Creazione dei pacchetti: https://dev.epicgames.com/documentation/unreal-engine/build-operations-cooking-packaging-deploying-and-running-projects-in-unreal-engine
- [24] Requisiti hardware: https://dev.epicgames.com/documentation/en-us/unreal-engine/hardware-and-software-specifications-for-unreal-engine
- [25] Modulo Steam: https://dev.epicgames.com/documentation/unreal-engine/online-subsystem-steam-interface-in-unreal-engine
- [34] Plugin Water: https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/Water
- [44] Prima ora in Unreal (R): https://dev.epicgames.com/documentation/unreal-engine/first-hour-in-unreal-engine

**Steam e librerie per Godot**

- [26] Versioni di GodotSteam: https://codeberg.org/godotsteam/godotsteam/releases
- [27] Avviso di archiviazione su GitHub: https://github.com/GodotSteam/GodotSteam
- [28] Foundation for Steamworks: https://store.godotengine.org/asset/heathen-engineering/foundation-for-steamworks/
- [29] Steam Cloud: https://partner.steamgames.com/doc/features/cloud
- [30] Quota Steam Direct: https://partner.steamgames.com/doc/gettingstarted/appfee
- [37] Readme di GodotSteam: https://codeberg.org/godotsteam/godotsteam
- [38] GodotSteam sul Godot Asset Store: https://store.godotengine.org/asset/godotsteam/godotsteam-gdextension/
- [39] Proton: https://partner.steamgames.com/doc/steamdeck/proton
- [41] Raccomandazioni per Steam Deck: https://partner.steamgames.com/doc/steamdeck/recommendations
- [45] Questionario sui contenuti: https://partner.steamgames.com/doc/gettingstarted/contentsurvey

**Hardware**

- [36] Fine dei driver per la serie GTX 10, stampa (R): https://www.techpowerup.com/339479/nvidia-to-end-geforce-regular-driver-support-for-maxwell-volta-and-pascal-gpus-in-q4
