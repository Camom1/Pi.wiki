# 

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

## 


```mermaid

graph TB
  subgraph Pipf [PathWise Application]
    direction TB

    CMP_auth["auth (Blueprint)\n- register/login/logout\n- session mgmt"]
    CMP_intake["intake (Blueprint)\n- survey flow (multi-step)\n- resume upload (PDF->JSON)\n- pdfminer.six parsing"]
    CMP_results["results (Blueprint)\n- roadmap view\n- job matches UI"]
    CMP_api["api (Blueprint)\n- /api/surveys\n- /api/resumes\n- /api/roadmaps\n- /api/jobs"]

    CMP_services["services\n- OpenAIService (roadmap)\n- JobProvider (LinkedIn/Magneto)\n- Stub providers"]
    CMP_models["models.py\n- User, Profile/Survey, Resume\n- Roadmap, JobMatch, etc."]
    CMP_ext["extensions.py\n- db (SQLAlchemy)\n- login_manager"]
    CMP_cfg["config.py / .env\n- DATABASE_URL\n- OPENAI_API_KEY\n- ENABLE_LINKEDIN/MAGNETO"]
    CMP_tpl["templates (Jinja2)"]
  end

  CMP_auth --> CMP_ext
  CMP_auth --> CMP_models

  CMP_intake --> CMP_models
  CMP_intake --> CMP_ext
  CMP_intake --> CMP_services

  CMP_results --> CMP_models
  CMP_results --> CMP_ext
  CMP_results --> CMP_tpl

  CMP_api --> CMP_models
  CMP_api --> CMP_services
  CMP_api --> CMP_ext

  CMP_services --> CMP_cfg
  CMP_services --> CMP_ext
  CMP_services --> CMP_models

  CMP_ext --> DB["Relational DB"]

```

