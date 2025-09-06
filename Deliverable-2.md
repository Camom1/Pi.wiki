```mermaid

flowchart LR
  subgraph Client["User Browser"]
    B[UI (HTML/CSS/JS)]
  end

  subgraph Server["PathWise Flask App"]
    direction TB
    BL[Blueprints: auth / intake / results / api]
    TPL[Jinja2 Templates]
    SVC[Services: OpenAIService, JobProvider adapters]
    CFG[config.py / env flags]
    EXT[extensions.py (db, login)]
    MDL[models.py]
    UPL[Instance storage: uploads/]
  end

  subgraph DB["Relational DB"]
    SQL[(SQLite dev<br/>PostgreSQL/MySQL prod)]
  end

  subgraph ExternalAPIs["External Services"]
    OA[OpenAI API]
    LNK[LinkedIn Provider]
    MGN[Magneto Provider]
  end

  B -- HTTPS --> Server
  BL --> TPL
  BL --> SVC
  BL --> EXT
  EXT --> SQL
  BL --> MDL
  BL --> UPL
  SVC -- HTTPS --> OA
  SVC -- HTTPS (feature-flagged) --> LNK
  SVC -- HTTPS (feature-flagged) --> MGN

  classDef node fill:#f6f8fa,stroke:#bbb,rx:6,ry:6;
  class B,BL,TPL,SVC,CFG,EXT,MDL,UPL,SQL,OA,LNK,MGN node;

```
