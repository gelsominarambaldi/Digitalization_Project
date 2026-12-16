#Digitalization_Project
Progetto di modellazione semantica, integrazione Linked Open Data e interrogazione SPARQL sviluppato con Protégé, Ontotext Refine e Ontotext GraphDB.

📋 Descrizione del Progetto

L'ontologia modella l'architettura dell'edificio nucleare (strutture di contenimento, edifici funzionali e barriere di sicurezza) e la componentistica interna (nocciolo/core, circuito primario e circuito secondario) applicata a tre reattori reali appartenenti a tecnologie differenti:

PWR (Pressurized Water Reactor) — Vogtle Unit 3 (USA, Gen III+): spettro termico, acqua leggera pressurizzata (155 bar), generatori di vapore separati e doppio contenimento con sistemi passivi.

ABWR (Advanced Boiling Water Reactor) — Kashiwazaki-Kariwa NPP, Unità 6/7 (Giappone, Gen III): spettro termico, ebollizione diretta nel nocciolo (71,7 bar), ciclo diretto senza generatori di vapore separati con pompe interne di ricircolo (RIP) e contenimento in cemento armato RCCV (drywell/wetwell).

LFR (Lead-cooled Fast Reactor) — ALFRED (Gen IV): spettro rapido (senza moderatore), refrigerante a piombo liquido a pressione quasi atmosferica, configurazione pool-type e circuito secondario a vapore.

🏗️ Struttura dell'Ontologia

IRI ontologia: https://raw.githubusercontent.com/gelsominarambaldi/Digitalization_Project/refs/heads/main/nuclear_ontology.ttl

Diagramma Miro: https://miro.com/app/board/uXjVEEr1TII=/?share_link_id=724320214507

Prefisso: nuci:

Classi Principali (TBox)

nuci:Reattore nucleare (PWR, BWR, LFR, reattore termico, reattore veloce)

nuci:Edificio del reattore (Struttura di contenimento, Sala turbine, Edificio ausiliario)

nuci:Circuito di raffreddamento (Circuito primario, Circuito secondario)

nuci:ElementoCircuito (ElementoCircuitoPrimario, ElementoCircuitoSecondario, ComponentePrincipale)

nuci:Spettro di neutroni (Spettro termico, Spettro veloce)

nuci:Moderatore, nuci:Refrigerante, nuci:Tipo di carburante, nuci:ReactorGeneration

Assiomi di Inferenza OWL

Classe Equivalente su FastReactor: NuclearReactor and (hasSpectrum value FastSpectrum) — permette al ragionatore di classificare automaticamente i reattori veloci.

Disgiunzione: ThermalSpectrum e FastSpectrum sono dichiarate disgiunte (owl:disjointWith).

📁Struttura del repository

├── README.md # Documentazione del progetto ├── progetto_3_reattori_edificio.ttl # File principale dell'ontologia (TBox + ABox in formato Turtle) ├── data/ # Dataset tabellari (Excel / CSV) per il mapping RDF └── query/ # Query SPARQL di validazione e query federate Wikidata

🚀Vieni a Utilizzare l'Ontologia

Visualizzazione e Ragionamento in Protetto
Aprire Protégé e caricare il file .ttl (File -> Apri...).

Verificare la gerarchia delle classi (Classes), le proprietà (Object Properties / Data Properties) e gli individui (Individuals).

Avviare il ragionatore tramite Reasoning -> Start Reasoner (es. HermiT o Pellet) per verificare la consistenza dell'ontologia e le inferenze automatiche.

Caricamento e interrogazione in Ontotext GraphDB
Avviare GraphDB Workbench e creare un nuovo repository (Setup -> Repositories -> Create new repository) impostando il Ruleset su OWL2-RL o OWL-Horst.

Importare il file .ttl tramite Import -> RDF -> Upload RDF files.

Esplorare la rete di relazioni in Explore -> Visual Graph ed eseguire le query nella sezione SPARQL (incluse le query federate verso https://query.wikidata.org/sparql tramite owl:sameAs).

🤝 Flusso di Lavoro GitHub (Team)

Per evitare conflitti di merge sui file .ttl:

main: contiene solo le versioni stabili e revisionate dal gruppo.

Branch personali: ogni membro lavora e carica le proprie modifiche sul proprio branch dedicato (Add file -> Upload files -> Commit change oppure git push origin nome-branch) prima di aprire una Pull Request verso main.

📚 Fonti Dati Utilizzate

Sistema informativo sui reattori di potenza (PRIS) dell'IAEA: https://pris-stats.iaea.org/

Associazione Mondiale Nucleare (WNA): https://world-nuclear.org/nuclear-reactor-database/summary

Schede tecniche di reattori di IV generazione e in fase di design sul database ARIS (Advanced Reactors Information System) https://aris.iaea.org/TechnicalData/

Wikidata (per riconciliazione Linked Open Data tramite owl:sameAs): https://www.wikidata.org/wiki/Wikidata:Main_Page

ISO 12749-5:2018(en)
Nuclear energy, nuclear technologies, and radiological protection — Vocabulary — Part 5: Nuclear reactors: https://www.iso.org/obp/ui#iso:std:iso:12749:-5:ed-1:v1:en:sec:3.9.12

NRC (Nuclear Regulatory Commission) glossary: https://www.nrc.gov/education-regulatory-research/glossary
