# 🎮 Guida Completa: Creare un Gioco con Godot + AI (MCP)

Questa guida ti spiega passo dopo passo come installare e usare **godot-mcp** per sviluppare un gioco completo in Godot usando un assistente AI come Claude, Cursor o Cline. Potrai creare scene, scrivere script, debuggare il gioco a runtime e molto altro — tutto tramite linguaggio naturale.

---

## 📋 Indice

1. [Requisiti](#1-requisiti)
2. [Installazione](#2-installazione)
3. [Configurazione AI](#3-configurazione-ai)
4. [Come funziona](#4-come-funziona)
5. [I 50 Tool Attivi](#5-i-50-tool-attivi)
6. [Flusso di sviluppo completo](#6-flusso-di-sviluppo-completo)
7. [Esempi di prompt per creare un gioco](#7-esempi-di-prompt-per-creare-un-gioco)
8. [Aggiungere strumenti opzionali](#8-aggiungere-strumenti-opzionali)
9. [Troubleshooting](#9-troubleshooting)

---

## 1. Requisiti

Prima di iniziare, assicurati di avere installato:

| Requisito | Versione | Link |
|-----------|----------|------|
| **Godot Engine** | 4.x (consigliato 4.4+) | [godotengine.org](https://godotengine.org/download) |
| **Node.js** | >= 18.0.0 | [nodejs.org](https://nodejs.org/) |
| **Git** | Qualsiasi versione recente | [git-scm.com](https://git-scm.com/) |
| **AI Assistant** | Claude Code, Cline, Cursor, o Antigravity | — |

---

## 2. Installazione

### Clona e compila il server MCP

```bash
git clone https://github.com/tugcantopaloglu/godot-mcp.git
cd godot-mcp
npm install
npm run build
```

Dopo la build, nella cartella `build/` troverai:
- `index.js` — il server MCP principale
- `scripts/mcp_interaction_server.gd` — lo script GDScript da copiare nel tuo progetto Godot

---

## 3. Configurazione AI

Scegli il tuo AI assistant e aggiungilo come server MCP.

### Claude Code / Antigravity

Modifica il file di configurazione MCP (di solito `~/.claude/config.json` o accessibile dalle impostazioni):

```json
{
  "mcpServers": {
    "godot": {
      "command": "node",
      "args": ["C:/percorso/assoluto/godot-mcp/build/index.js"],
      "env": {
        "GODOT_PATH": "C:/Program Files/Godot/Godot.exe"
      }
    }
  }
}
```

> **Windows:** usa backslash `\\` o slash `/` nel percorso.  
> **macOS:** tipicamente `/Applications/Godot.app/Contents/MacOS/Godot`  
> **Linux:** tipicamente `/usr/bin/godot` o `/snap/bin/godot`

### Cline (VS Code)

Apri il file `cline_mcp_settings.json` (accessibile dalla sidebar di Cline) e aggiungi:

```json
{
  "mcpServers": {
    "godot": {
      "command": "node",
      "args": ["C:/percorso/assoluto/godot-mcp/build/index.js"],
      "disabled": false,
      "env": {
        "GODOT_PATH": "C:/Program Files/Godot/Godot.exe"
      }
    }
  }
}
```

### Cursor

Crea il file `.cursor/mcp.json` nella radice del tuo progetto:

```json
{
  "mcpServers": {
    "godot": {
      "command": "node",
      "args": ["C:/percorso/assoluto/godot-mcp/build/index.js"]
    }
  }
}
```

---

## 4. Come funziona

Il server MCP funziona tramite **due canali di comunicazione**:

### 🗂️ Canale Headless (senza gioco in esecuzione)
Per operazioni su file di scena e configurazioni:
- Legge e modifica file `.tscn` (scene)
- Crea/modifica script GDScript
- Gestisce le impostazioni del progetto (`project.godot`)
- Crea cartelle e file

Godot viene eseguito in background in modalità `--headless` per applicare le modifiche alle scene.

### 🎮 Canale TCP (con gioco in esecuzione)
Per interagire con il gioco **mentre è in esecuzione**:
- Esegue codice GDScript arbitrario (`game_eval`)
- Legge/scrive proprietà di qualsiasi nodo
- Istanzia scene, rimuove nodi, cambia scena
- Cattura screenshot, simula input, monitora le performance

#### Abilitare il canale runtime

Copia `build/scripts/mcp_interaction_server.gd` nella cartella del tuo progetto Godot (es. `res://scripts/`), poi:

1. Apri Godot → **Project → Project Settings → Autoload**
2. Clicca il pulsante `+` e seleziona il file
3. Imposta il nome come `McpInteractionServer`
4. Abilita **Enable** e conferma

Il server si metterà in ascolto su `127.0.0.1:9090` ogni volta che avvii il gioco.

---

## 5. I 50 Tool Attivi

Questa versione del fork limita i tool a **50 essenziali** per rispettare i limiti degli AI assistant (max 100, consigliati 50). Tutti i tool più importanti per lo sviluppo quotidiano sono inclusi.

### 📁 Gestione Progetto (7)
| Tool | Cosa fa |
|------|---------|
| `launch_editor` | Apre l'editor Godot per un progetto |
| `run_project` | Avvia il progetto e cattura l'output |
| `stop_project` | Ferma il progetto in esecuzione |
| `get_debug_output` | Ottieni output di debug e errori |
| `get_godot_version` | Versione di Godot installata |
| `list_projects` | Trova progetti Godot in una directory |
| `get_project_info` | Metadata del progetto |

### 🎭 Gestione Scene (6)
| Tool | Cosa fa |
|------|---------|
| `create_scene` | Crea una nuova scena con nodo radice |
| `add_node` | Aggiunge un nodo a una scena esistente |
| `save_scene` | Salva una scena (con path opzionale) |
| `read_scene` | Legge l'albero della scena come JSON |
| `modify_scene_node` | Modifica proprietà di nodi nella scena |
| `remove_scene_node` | Rimuove un nodo dalla scena |

### 📝 File e Script (6)
| Tool | Cosa fa |
|------|---------|
| `read_file` | Legge un file di testo dal progetto |
| `write_file` | Crea o sovrascrive un file di testo |
| `delete_file` | Elimina un file dal progetto |
| `create_directory` | Crea una cartella nel progetto |
| `rename_file` | Rinomina o sposta un file |
| `create_script` | Crea un file GDScript da template |

### ⚙️ Impostazioni Progetto (3)
| Tool | Cosa fa |
|------|---------|
| `read_project_settings` | Legge project.godot come JSON |
| `modify_project_settings` | Modifica un'impostazione del progetto |
| `list_project_files` | Elenca i file del progetto con filtri |

### 🔗 Script e Risorse (2)
| Tool | Cosa fa |
|------|---------|
| `attach_script` | Collega un GDScript a un nodo nella scena |
| *(no create_resource)* | *Usa `write_file` per .tres manuali* |

### ⚡ Esecuzione Runtime (1)
| Tool | Cosa fa |
|------|---------|
| `game_eval` | Esegue GDScript nel gioco con return value |

### 🔍 Ispezione Runtime (3)
| Tool | Cosa fa |
|------|---------|
| `game_get_scene_tree` | Struttura dell'albero di scena |
| `game_get_ui` | Elementi UI visibili |
| `game_get_node_info` | Info dettagliate su un nodo |

### 🧩 Manipolazione Nodi Runtime (8)
| Tool | Cosa fa |
|------|---------|
| `game_get_property` | Legge una proprietà di un nodo |
| `game_set_property` | Imposta una proprietà su un nodo |
| `game_call_method` | Chiama un metodo su un nodo |
| `game_instantiate_scene` | Aggiunge una scena all'albero |
| `game_remove_node` | Rimuove un nodo dall'albero |
| `game_change_scene` | Cambia scena corrente |
| `game_reparent_node` | Sposta un nodo sotto un altro padre |
| `game_spawn_node` | Crea qualsiasi nodo a runtime |

### 📡 Segnali Runtime (3)
| Tool | Cosa fa |
|------|---------|
| `game_connect_signal` | Connette un segnale a un metodo |
| `game_disconnect_signal` | Disconnette una connessione segnale |
| `game_emit_signal` | Emette un segnale con argomenti |

### 🎮 Controllo e Debug (5)
| Tool | Cosa fa |
|------|---------|
| `game_pause` | Pausa/riprende il gioco |
| `game_performance` | FPS, memoria, draw call |
| `game_wait` | Attende N frame |
| `game_get_errors` | Errori e warning dal gioco |
| `game_get_logs` | Output dei print() dal gioco |

### 📸 Input e Screenshot (4)
| Tool | Cosa fa |
|------|---------|
| `game_screenshot` | Screenshot del gioco (PNG base64) |
| `game_click` | Click a una posizione |
| `game_key_press` | Invia un tasto o action |
| `game_mouse_move` | Muove il mouse |

### 📷 Telecamera (2)
| Tool | Cosa fa |
|------|---------|
| `game_get_camera` | Posizione e rotazione della camera attiva |
| `game_set_camera` | Muove/ruota la camera |

### 🔎 Query Runtime (1)
| Tool | Cosa fa |
|------|---------|
| `game_find_nodes_by_class` | Trova tutti i nodi di una specifica classe |

---

## 6. Flusso di sviluppo completo

Ecco come usare godot-mcp per costruire un gioco dall'inizio alla fine:

### Fase 1 — Setup del Progetto

```
"Crea un nuovo progetto Godot in C:/Giochi/MioGioco"
"Crea la struttura cartelle: scenes/, scripts/, assets/, ui/"
"Imposta la scena principale su res://scenes/main.tscn"
```

### Fase 2 — Creazione delle Scene

```
"Crea una scena chiamata player.tscn con radice CharacterBody2D"
"Aggiungi un CollisionShape2D e un Sprite2D al nodo Player"
"Crea una scena world.tscn con radice Node2D come scena principale"
```

### Fase 3 — Scrittura degli Script

```
"Crea il file scripts/player.gd con la logica di movimento WASD"
"Collega player.gd al nodo Player nella scena player.tscn"
"Crea scripts/game_manager.gd che gestisce vite e punteggio"
```

### Fase 4 — Test Runtime

```
"Avvia il progetto"
"Fai uno screenshot per vedere com'è"
"Leggi la posizione del Player: get_property /root/World/Player position"
"Esegui: return $Player.velocity per vedere la velocità"
```

### Fase 5 — Debug e Fix

```
"Mostrami gli ultimi errori dal gioco"
"Mostrami i print() dell'ultimo secondo"
"Pausa il gioco e leggi tutte le proprietà del nodo Enemy"
```

### Fase 6 — UI e HUD

```
"Crea una scena hud.tscn con CanvasLayer → VBoxContainer → Label"
"Aggiorna il testo della label con il punteggio corrente"
"Leggi tutti gli elementi UI visibili nella schermata"
```

### Fase 7 — Ottimizzazione

```
"Controlla le performance: FPS e draw calls"
"Aspetta 60 frame e controlla di nuovo le performance"
"Trova tutti i nodi di tipo MeshInstance3D nel mondo"
```

---

## 7. Esempi di prompt per creare un gioco

Ecco prompt specifici e utili da usare direttamente con il tuo AI assistant:

### Progetto
```
"Elenca tutti i file .tscn del mio progetto"
"Leggi le impostazioni di progetto e dimmi la risoluzione dello schermo"
"Cambia la risoluzione del viewport a 1920x1080"
```

### Scene e Nodi
```
"Leggi la struttura della scena player.tscn e mostrami tutti i nodi"
"Modifica il parametro speed nel nodo Player di player.tscn a 250"
"Rimuovi il nodo DebugLabel dalla scena HUD"
"Sposta il nodo UI come figlio di CanvasLayer"
```

### Script
```
"Crea uno script per il nemico che si muove verso il player"
"Leggi il contenuto di scripts/player.gd"
"Aggiorna player.gd: aggiungi il salto con la barra spazio"
"Crea uno script autoload GameManager.gd con variabili globali"
```

### Runtime - Debug
```
"Esegui questo codice nel gioco: return get_tree().get_nodes_in_group('enemies').size()"
"Leggi la proprietà health del nodo /root/Game/Player"
"Imposta la proprietà health del Player a 100"
"Chiama il metodo jump() sul nodo Player"
```

### Runtime - Segnali
```
"Connetti il segnale 'died' del nodo Enemy al metodo 'on_enemy_died' del GameManager"
"Emetti il segnale 'player_won' sul GameManager"
```

### Runtime - Scena
```
"Istanzia la scena res://scenes/enemy.tscn come figlio di /root/World"
"Rimuovi il nodo /root/World/Enemy2"
"Cambia scena a res://scenes/game_over.tscn"
```

### Input e Visuale
```
"Fai uno screenshot e mostrami com'è il gioco ora"
"Premi il tasto W per simulare il movimento"
"Clicca alla posizione (400, 300) per testare un bottone UI"
"Sposta la camera alla posizione (0, 5, -10) e puntala verso l'origine"
```

---

## 8. Aggiungere strumenti opzionali

Questo fork usa una whitelist di 50 tool. Se hai bisogno di un tool specifico non incluso (es. `game_raycast`, `game_audio_play`, `game_tilemap`), puoi aggiungerlo facilmente:

1. Apri `src/index.ts`
2. Trova l'array `ALLOWED_TOOLS` all'inizio del file
3. Aggiungi il nome del tool che ti serve
4. Ricompila con `npm run build`

Esempio:
```typescript
const ALLOWED_TOOLS: string[] = [
  // ... tool esistenti ...
  'game_raycast',      // ← aggiunto
  'game_audio_play',   // ← aggiunto
];
```

La lista completa dei 149 tool disponibili è nel [README originale](README.md).

---

## 9. Troubleshooting

### ❌ "Not connected to game interaction server"
Il gioco non è in esecuzione, oppure l'autoload `McpInteractionServer` non è stato configurato.
- Avvia il progetto con `run_project` prima di usare i tool `game_*`
- Verifica che `mcp_interaction_server.gd` sia nella lista degli Autoload in Godot

### ❌ "Could not find Godot executable"
Il percorso di Godot non è stato trovato automaticamente.
- Imposta `GODOT_PATH` nell'ambiente:
  ```json
  "env": { "GODOT_PATH": "C:/Program Files/Godot/Godot.exe" }
  ```

### ❌ Tool non riconosciuto
Il tool richiesto non è nella whitelist dei 50 tool attivi.
- Controlla la lista nella sezione [5. I 50 Tool Attivi](#5-i-50-tool-attivi)
- Se necessario, aggiungilo alla whitelist come descritto nella sezione [8](#8-aggiungere-strumenti-opzionali)

### ❌ "Tool X is not in the ALLOWED_TOOLS list"
Errore esplicito che indica che il tool richiesto è disabilitato.
- Segui le istruzioni nella sezione [8](#8-aggiungere-strumenti-opzionali) per abilitarlo

### 🐛 Debug avanzato
Abilita il logging aggiungendo `"DEBUG": "true"` alla sezione `env` della configurazione MCP. L'output di debug apparirà nella console del server MCP.

---

## 📚 Risorse Aggiuntive

- [Godot Engine Documentation](https://docs.godotengine.org/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Progetto originale godot-mcp](https://github.com/Coding-Solo/godot-mcp)
- [Fork 149 tool](https://github.com/tugcantopaloglu/godot-mcp)

---

*Guida redatta da [Paolo] — fork personale con whitelist a 50 tool per compatibilità AI assistant.*
