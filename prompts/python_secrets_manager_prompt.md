---
name: python_secrets_manager_prompt
description: Python secrets manager module implementation
---

# Python Secrets Manager Module

**Implementation:**

```python
import os
from typing import Optional

class SecretsManager:
    def __init__(self, secrets_file='.env'):
        self.secrets = {}
        self._load_secrets(secrets_file)
    
    def _load_secrets(self, secrets_file):
        if os.path.exists(secrets_file):
            with open(secrets_file, 'r') as f:
                for line in f:
                    line = line.strip()
                    if line and not line.startswith('#'):
                        key, value = line.split('=', 1)
                        self.secrets[key.strip()] = value.strip()
    
    def get_secret(self, key: str) -> Optional[str]:
        return self.secrets.get(key) or os.getenv(key)
    
    def set_secret(self, key: str, value: str):
        self.secrets[key] = value
```

**Configuration (.env):**
```
DB_PASSWORD=your_password
API_KEY=your_api_key
```

**Dependencies (requirements.txt):**
No external dependencies required (uses standard library)
