#Digitalization_Project
Ontologia dell'Edificio Nucleare e Confronto tra Reattori (PWR, BWR, ALFRED)

Progetto di modellazione semantica, integrazione Linked Open Data e interrogazione SPARQL sviluppato con Protégé, Ontotext Refine e Ontotext GraphDB.

📋 Descrizione del Progetto

L'ontologia modella l'architettura dell'edificio nucleare (strutture di contenimento, edifici funzionali e barriere di sicurezza) e la componentistica interna (nocciolo/core, circuito primario e circuito secondario) applicata a tre reattori reali appartenenti a tecnologie differenti:

PWR (Pressurized Water Reactor) — Vogtle Unit 3 (USA, Gen III+): spettro termico, acqua leggera pressurizzata (155 bar), generatori di vapore separati e doppio contenimento con sistemi passivi.

ABWR (Advanced Boiling Water Reactor) — Kashiwazaki-Kariwa NPP, Unità 6/7 (Giappone, Gen III): spettro termico, ebollizione diretta nel nocciolo (71,7 bar), ciclo diretto senza generatori di vapore separati con pompe interne di ricircolo (RIP) e contenimento in cemento armato RCCV (drywell/wetwell).

LFR (Lead-cooled Fast Reactor) — ALFRED (Gen IV): spettro rapido (senza moderatore), refrigerante a piombo liquido a pressione quasi atmosferica, configurazione pool-type e circuito secondario a vapore.

🏗️ Struttura dell'Ontologia

Ontology IRI: http://www.semanticweb.org/nuclear-ontology#

Prefisso: nuci:

Classi Principali (TBox)

nuci:NuclearReactor (PWR, BWR, LFR, ThermalReactor, FastReactor)

nuci:ReactorBuilding (ContainmentStructure, TurbineHall, AuxiliaryBuilding)

nuci:CoolingCircuit (PrimaryCircuit, SecondaryCircuit)

nuci:CircuitElement (PrimaryCircuitElement, SecondaryCircuitElement, CoreComponent)

nuci:NeutronSpectrum (ThermalSpectrum, FastSpectrum)

nuci:Moderator, nuci:Coolant, nuci:FuelType, nuci:ReactorGeneration

Assiomi di Inferenza OWL

Classe Equivalente su FastReactor: NuclearReactor and (hasSpectrum value FastSpectrum) — permette al reasoner di classificare automaticamente i reattori veloci.

Disgiunzione: ThermalSpectrum e FastSpectrum sono dichiarate disgiunte (owl:disjointWith).

📁 Struttura della Repository

├── README.md                          # Documentazione del progetto
├── progetto_3_reattori_edificio.ttl   # File principale dell'ontologia (TBox + ABox in formato Turtle)
├── data/                              # Dataset tabellari (Excel / CSV) per il mapping RDF
└── queries/                           # Query SPARQL di validazione e query federate Wikidata


🚀 Come Utilizzare l'Ontologia

1. Visualizzazione e Ragionamento in Protégé

Aprire Protégé e caricare il file .ttl (File -> Open...).

Verificare la gerarchia delle classi (Classes), le proprietà (Object Properties / Data Properties) e gli individui (Individuals).

Avviare il reasoner tramite Reasoning -> Start Reasoner (es. HermiT o Pellet) per verificare la consistenza dell'ontologia e le inferenze automatiche.

2. Caricamento e Interrogazione in Ontotext GraphDB

Avviare GraphDB Workbench e creare un nuovo repository (Setup -> Repositories -> Create new repository) impostando il Ruleset su OWL2-RL o OWL-Horst.

Importare il file .ttl tramite Import -> RDF -> Upload RDF files.

Esplorare la rete di relazioni in Explore -> Visual Graph ed eseguire le query nella sezione SPARQL (incluse le query federate verso https://query.wikidata.org/sparql tramite owl:sameAs).

🤝 Flusso di Lavoro GitHub (Team)

Per evitare conflitti di merge sui file .ttl:

main: contiene solo le versioni stabili e revisionate dal gruppo.

Branch personali: ogni membro lavora e carica le proprie modifiche sul proprio branch dedicato (Add file -> Upload files -> Commit changes oppure git push origin nome-branch) prima di aprire una Pull Request verso main.

📚 Fonti Dati Utilizzate

IAEA PRIS (Power Reactor Information System)

World Nuclear Association (WNA)

Wikidata (per riconciliazione Linked Open Data tramite owl:sameAs)
