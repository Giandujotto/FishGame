# Modelli 3D, suoni e musica: strade possibili

Ricerca del 31 dicembre 2026. I numeri tra parentesi quadre rimandano alle fonti. **(stima)** indica una valutazione di Claude, non un dato pubblicato. Non è un parere legale.

## Sintesi

1. Nessuna raccolta gratuita esaminata copre le 18 specie della specifica: ne risultano 3 per nome e 2 simili, quasi tutte tropicali.
2. La base gratuita migliore è Quaternius: oltre 50 modelli tra pesci animati e accessori, licenza CC0, vendita permessa [1][2].
3. Per le specie mediterranee la strada più adatta è Blender guidato da script: poche forme base, parametri per ogni specie, esportazione in glTF.
4. Il nuoto non richiede scheletri: Godot documenta un vertex shader adatto a migliaia di pesci [3].
5. I servizi AI costano poco, ma rendono difficile uno stile unico e vanno dichiarati su Steam. La dichiarazione può riguardare anche i modelli creati da script scritti da Claude [4].

## Confronto

| | 1. Codice nel motore | 2. Blender con script | 3. Raccolte | 4. Servizi AI |
|---|---|---|---|---|
| **Vendita** | Sì, nessun modello di terzi | Sì, le opere sono di chi le crea [5] | CC0 sì; altre caso per caso | Dipende da piano e territorio |
| **Tempo per specie (stima)** | 30-90 min | 30-60 min, dopo 1-3 giorni di base | 10-20 min se la specie c'è | 30-90 min con pulizia |
| **Costo** | 0 | 0 | 0, o circa 8-15 € a pacchetto [21][22] | 0-19 € al mese [32] |
| **Stile coerente (stima)** | Alto | Alto | Alto solo in una raccolta | Basso o medio |
| **Nuoto** | Shader | Shader, scheletro o shape key | Spesso già animato | Shader |
| **Autonomia di Claude (stima)** | Alta, controllo visivo scomodo | Alta | Media: una persona sceglie e scarica | Bassa: account e scelta umani |

I tempi comprendono il controllo umano. Scrivere uno script richiede a Claude pochi minuti: pesano i giri di correzione.

## 1. Codice nel motore

Godot costruisce mesh da script [6], con colori per vertice e normali [7]: basta per un low-poly senza texture. È la strada della specifica attuale ed è adatta a vasche, moli e arredi geometrici. Per i pesci è più scomoda: mancano gli strumenti di Blender e il codice resta legato al motore.

## 2. Blender con script Python

Blender funziona senza interfaccia con `--background` ed esegue script [8]. Esporta in glTF animazioni con scheletro e shape key [9]; Godot raccomanda glTF [10]. La GPL non tocca le opere create [5], ma gli script pubblicati che usano l'API Python di Blender devono essere GPL [11]: conta se il repository è pubblico.

**Metodo (valutazione).** Una funzione "pesce" riceve profilo, spessore, pinne, coda e colori. Orata, occhiata, dentice e castagnola condividono la forma, come acciuga e sardina. Cavalluccio, San Pietro e pesce scorpione richiedono forme proprie. Claude può guardare i render e correggerli, ma la riconoscibilità va giudicata da una persona.

**Barche.** In prima persona ci si cammina sopra: servono scala, ponti e collisioni corretti. Conviene comporle con moduli comuni. Stima: 0,5-1 giorno per il gommone, 1-3 per gozzo e peschereccio, 1-2 settimane per ogni nave grande.

## 3. Raccolte

| Raccolta | Contenuto verificato | Licenza |
|---|---|---|
| **Quaternius** | Cute Fish, 52 modelli con canne ed esche [1]; Animated Fish, 7 specie [12]; Ships, 6 navi [13]; House Interior, 123 modelli [14] | CC0 |
| **Kenney** | Watercraft Kit, oltre 40 barche e navi [15]; Furniture Kit, 140 file [16] | CC0 |
| **Poly Pizza** | Pesci, barche, coralli, vasche di autori diversi [17][18][19] | CC0 o CC BY |
| **Sketchfab** | Catalogo misto, non esaminato per specie | Varianti CC [27], Standard, Editorial [28] |
| **itch.io** | Pacchetti piccoli, specie spesso non elencate [20] | Decisa dall'autore |
| **Fab** | Pacchetti da 12-25 pesci, specie non elencate [21][22] | Standard o CC BY [29] |

**Le 18 specie** nei modelli Quaternius elencati [2][17]:

- **Per nome:** pagliaccio, chirurgo, sgombro.
- **Simili, da controllare:** scorpione ("Lionfish") e Napoleone ("Humphead").
- **Cavalluccio:** su Poly Pizza, di un altro autore, con licenza CC BY 3.0 [23].
- **Non trovate:** le altre 12, cioè quasi tutta Baia e Costa, più damigella blu e pesce angelo.
- **Utili più avanti:** "Swordfish", "Tuna", "Sunfish", "Shark".

**Barche.** Su Poly Pizza ci sono scialuppe, barche a remi, rimorchiatori e navi da crociera, ma nessun modello indicato come gommone o peschereccio [18][24]. Sono probabilmente più adatte allo sfondo che a camminarci sopra.

**Licenze.**

- **CC0:** uso commerciale e modifica liberi; esclusi marchi e brevetti [25].
- **CC BY:** vendita permessa citando autore, licenza e modifiche; vietate misure tecniche che limitino i diritti [26], da valutare se si usa un DRM.
- **Sketchfab:** NC ed Editorial escludono l'uso commerciale, ND le modifiche [27][28].
- **Fab Standard:** uso commerciale permesso, ridistribuzione dei file da soli vietata [29]. Niente sorgenti in un repository pubblico.
- **Quaternius:** alcuni kit usano la licenza QAL invece di CC0 [30]: va controllato ogni pacchetto.

**AI nascosta.** Un pacchetto Fab da 25 pesci a 8,48 € è indicato come "Generated with AI: Yes" [21]: va controllato prima di comprare.

## 4. Servizi AI

| Servizio | Condizioni |
|---|---|
| **Meshy** | Gratis: 100 crediti al mese, CC BY 4.0. Pro: 19 € al mese, 1.000 crediti, licenza privata [31][32] |
| **Tripo** | A pagamento l'uso commerciale è permesso; sul piano gratuito le sue pagine si contraddicono [33] |
| **Hunyuan3D 2.1** | Licenza non valida in Unione Europea, Regno Unito e Corea del Sud, risultati compresi [34] |
| **TRELLIS.2** | Licenza MIT; richiede Linux e una scheda NVIDIA con almeno 24 GB [35] |

Con Meshy un modello con texture e opzione low-poly costa 40-45 crediti [31]: circa 22-25 tentativi al mese con Pro. Gli autori di TRELLIS.2 segnalano possibili piccoli buchi e difetti di topologia [36]. Nessun servizio è stato provato.

**Steam.** Va dichiarato il contenuto fruito dai giocatori e creato con l'aiuto di strumenti AI; i guadagni di efficienza non sono l'oggetto della sezione [4]. Per i modelli prodotti da script di Claude la pagina non è esplicita: la scelta prudente è dichiararli. Secondo la stampa, gran parte della dichiarazione compare nella pagina del negozio [37].

**Diritti.** Per l'ufficio copyright degli Stati Uniti i soli prompt non rendono l'utente autore del risultato [38]: impedire ad altri di copiare quei modelli può essere difficile.

## Nuoto

L'esempio di Godot combina spostamento laterale, rotazione, onda lungo la spina e torsione, senza ossa; con MultiMesh ogni pesce ha fase e velocità proprie [3]. Lo stesso shader può servire quasi tutte le specie, se orientamento e scala sono uguali. Il cavalluccio richiede una variante. Lo scheletro conviene solo per pesci visti da vicino.

## Suoni e musica

| Fonte | Licenza | Rispetta "solo CC0" |
|---|---|---|
| **Kenney, Interface Sounds** | CC0, 100 file [39] | Sì |
| **Freesound** | CC0, BY o BY-NC per suono; BY-NC non va usata in un gioco venduto [40] | Sì, filtrando |
| **Sonniss GDC** | Uso nei giochi senza attribuzione; vietato ridistribuire i suoni [41] | No |
| **Incompetech** | Musica CC BY 4.0 con crediti, o licenza a pagamento [42] | No |
| **Pixabay** | Uso senza attribuzione; vietato distribuire i file da soli [43] | No |

## Combinazione che i fatti favoriscono

1. **Pesci:** Blender con script per uno stile unico. Quaternius serve per il prototipo, come metro di qualità e per le specie già riuscite, uniformando i colori.
2. **Nuoto:** un vertex shader comune.
3. **Barche:** moduli in Blender con script, dal gommone alla nave enorme.
4. **Acquario:** vasche da codice, arredi CC0 di una sola famiglia.
5. **Servizi AI:** fuori dal percorso principale.
6. **Registro:** origine, autore, licenza e uso di AI per ogni asset.

**Prima prova:** orata, sardina e cavalluccio in Blender, accanto al pagliaccio di Quaternius. Se una persona li riconosce senza etichetta, il metodo regge. Stima: 1-2 giorni; per 18 specie 2-4 settimane a tempo parziale. Usare raccolte richiede di cambiare la specifica, che oggi esclude gli asset esterni.

## Cose non verificate

- **Aspetto:** nessun modello è stato scaricato o aperto; somiglianza, triangoli e animazioni sono da controllare.
- **Cute Fish:** alcuni modelli sono senza nome o chiamati solo "Fish" e potrebbero coprire altre specie.
- **Kenney e Blender:** i siti hanno rifiutato la lettura diretta. Ho usato estratti di ricerca delle pagine ufficiali e la pagina itch.io di Kenney; manca l'elenco delle sue barche.
- **Steam:** l'annuncio di Valve sulla visibilità della dichiarazione non era leggibile, e il caso degli script scritti da AI resta aperto.
- **Tripo e QAL:** termini di Tripo letti solo in estratti; testo della QAL non trovato.
- **Altri motori:** shader e importazione verificati solo per Godot.
- **Tempi e prezzi:** i tempi sono stime; i prezzi sono del 31 dicembre 2026, con sconti in corso.

## Fonti

1. Quaternius, Animated Cute Fish Pack: https://quaternius.com/packs/cutefish.html
2. GDevelop, 3D Cute Fish di Quaternius (elenco dei nomi): https://gdevelop.io/en-gb/asset-store/free/3d-cute-fish-3d-cute-fish
3. Godot, Animating thousands of fish: https://docs.godotengine.org/en/stable/tutorials/performance/vertex_animation/animating_thousands_of_fish.html
4. Steamworks, Content Survey: https://partner.steamgames.com/doc/gettingstarted/contentsurvey
5. Blender, FAQ (estratto di ricerca): https://www.blender.org/support/faq/
6. Godot, Procedural geometry: https://docs.godotengine.org/en/stable/tutorials/3d/procedural_geometry/index.html
7. Godot, SurfaceTool: https://docs.godotengine.org/en/stable/tutorials/3d/procedural_geometry/surfacetool.html
8. Blender, Command Line Arguments (estratto di ricerca): https://docs.blender.org/manual/en/4.3/advanced/command_line/arguments.html
9. Blender, glTF 2.0, manuale 3.2 (estratto di ricerca): https://docs.blender.org/manual/en/3.2/addons/import_export/scene_gltf2.html
10. Godot, formati 3D: https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/available_formats.html
11. Blender, About Free Software and the GPL (estratto di ricerca): https://docs.blender.org/manual/en/4.3/getting_started/about/license.html
12. Quaternius, Animated Fish Pack: https://quaternius.com/packs/animatedfish.html
13. Quaternius, Ships Pack: https://quaternius.com/packs/ships.html
14. Quaternius, Ultimate House Interior Pack: https://quaternius.com/packs/ultimatehomeinterior.html
15. Kenney, Watercraft Kit: https://kenney-assets.itch.io/watercraft-kit
16. Kenney, Furniture Kit (estratto di ricerca): https://kenney.nl/assets/furniture-kit
17. Poly Pizza, pesci: https://poly.pizza/search/quaternius%20fish e https://poly.pizza/search/angelfish. Licenza CC0 letta sulle schede: https://poly.pizza/m/769fHo3eEB (pagliaccio), https://poly.pizza/m/D36zsP5ESu (chirurgo), https://poly.pizza/m/uassUTYYae (sgombro), https://poly.pizza/m/czsz9Baw86 (Lionfish), https://poly.pizza/m/iawvpwugzX (Humphead)
18. Poly Pizza, barche: https://poly.pizza/search/boat e https://poly.pizza/search/fishing%20boat
19. Poly Pizza, acquario: https://poly.pizza/search/aquarium
20. Esempi su itch.io: https://lowpolyboy.itch.io/lowpoly-fish-pack-02 e https://elvismd.itch.io/lowpoly-fish-pack
21. Fab, pacchetto da 25 pesci: https://www.fab.com/listings/6a2da83c-de98-44f8-a7db-12bfb130d56b
22. Fab, Stylized Fish Pack, 12 pesci a 14,14 €: https://www.fab.com/listings/7f8f0b5e-f81b-4af1-b99f-160e227eb2ce
23. Poly Pizza, Seahorse: https://poly.pizza/m/fkK7TgvkSVG
24. Poly Pizza, navi da crociera: https://poly.pizza/search/cruise%20ship. Scheda CC0 di Quaternius: https://poly.pizza/m/yq9EKmEmfC
25. Creative Commons, CC0 1.0: https://creativecommons.org/publicdomain/zero/1.0/deed.en
26. Creative Commons, CC BY 4.0: https://creativecommons.org/licenses/by/4.0/deed.en
27. Sketchfab, licenze Creative Commons: https://sketchfab.com/blogs/community/an-introduction-to-creative-commons-licenses
28. Sketchfab, licenze Standard ed Editorial: https://sketchfab.com/licenses
29. Fab, EULA: https://www.fab.com/eula
30. Quaternius, FAQ: https://quaternius.com/faq.html
31. Meshy, crediti e licenze: https://docs.meshy.ai/en/webapp/pricing
32. Meshy, prezzi: https://www.meshy.ai/pricing
33. Tripo, termini e uso commerciale (estratti di ricerca): https://www.tripo3d.ai/terms e https://www.tripo3d.ai/help/privacy-policy/how-to-use-tripo-models-commercially
34. Tencent, licenza Hunyuan3D 2.1: https://huggingface.co/tencent/Hunyuan3D-2.1/raw/main/LICENSE
35. Microsoft, TRELLIS.2: https://github.com/microsoft/TRELLIS.2
36. Microsoft, scheda del modello TRELLIS.2: https://huggingface.co/microsoft/TRELLIS.2-4B
37. GamingOnLinux, regole di Valve sull'AI, gennaio 2024 (fonte secondaria, estratto di ricerca): https://www.gamingonlinux.com/2024/01/valve-announces-new-rules-for-games-with-ai-content-on-steam/
38. U.S. Copyright Office, rapporto su AI e copyright, parte 2 (estratto di ricerca): https://www.copyright.gov/newsnet/2025/1060.html
39. Kenney, Interface Sounds (estratto di ricerca): https://kenney.nl/assets/interface-sounds
40. Freesound, FAQ: https://freesound.org/help/faq/
41. Sonniss, licenza GDC 2.0 del 27 agosto 2026: https://sonniss.com/gdc-bundle-license/
42. Incompetech, FAQ: https://incompetech.com/music/royalty-free/faq.html
43. Pixabay, riepilogo della licenza: https://pixabay.com/service/license-summary/
