---
name: python_project_template_prompt
description: Base Python project template for custom framework onboarding
---

# Python Project Template

**Structure:**
- Python 3.9+
- Standard Python project layout
- requirements.txt for dependencies
- Configuration via config.py or environment variables
- Sample main application entry point

**Essential Files:**
- requirements.txt
- config.py or .env for configuration
- main.py (application entry point)
- One service module
- Project compiles and runs with selected modules only

**Directory Layout:**
```
project_name/
├── requirements.txt
├── config.py
├── main.py
├── modules/
│   ├── __init__.py
│   ├── logger.py (if selected)
│   ├── secrets_manager.py (if selected)
│   └── file_manager.py (if selected)
└── README.md
```

**Usage:**
Use this template as the foundation for new Python custom framework projects.
