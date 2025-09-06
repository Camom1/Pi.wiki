# 
<img width="1442" height="1000" alt="deployment drawio" src="https://github.com/user-attachments/assets/2178a8ba-9c01-4f62-bdc5-54df8d76939c" />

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

