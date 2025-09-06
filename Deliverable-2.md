```mermaid

graph LR
  subgraph Client [User Browser]
    B["UI (HTML • CSS • JS)"]
  end

  subgraph Server [PathWise Flask App]
    direction TB
    BL["Blueprints: auth / intake / results / api"]
    TPL["Jinja2 Templates"]
    SVC["Services: OpenAIService, JobProvider adapters"]
    CFG["config.py / env flags"]
    EXT["extensions.py (db, login)"]
    MDL["models.py"]
    UPL["Instance storage: uploads/"]
  end

  subgraph DB [Relational DB]
    SQL["SQLite (dev)\nPostgreSQL/MySQL (prod)"]
  end

  subgraph ExternalAPIs [External Services]
    OA["OpenAI API"]
    LNK["LinkedIn Provider"]
    MGN["Magneto Provider"]
  end

  B --> Server
  BL --> TPL
  BL --> SVC
  BL --> EXT
  EXT --> SQL
  BL --> MDL
  BL --> UPL
  SVC --> OA
  SVC -. feature-flagged .-> LNK
  SVC -. feature-flagged .-> MGN


```
