---
name: python_logger_prompt
description: Python logger module implementation
---

# Python Logger Module

**Implementation:**

```python
import logging
import sys
from datetime import datetime

class CustomLogger:
    def __init__(self, name='app', level=logging.INFO):
        self.logger = logging.getLogger(name)
        self.logger.setLevel(level)
        
        handler = logging.StreamHandler(sys.stdout)
        formatter = logging.Formatter(
            '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
        )
        handler.setFormatter(formatter)
        self.logger.addHandler(handler)
    
    def info(self, message):
        self.logger.info(message)
    
    def error(self, message):
        self.logger.error(message)
    
    def debug(self, message):
        self.logger.debug(message)
    
    def warning(self, message):
        self.logger.warning(message)
```

**Configuration (config.py):**
```python
LOG_LEVEL = 'INFO'
LOG_NAME = 'custom_app'
```

**Dependencies (requirements.txt):**
No external dependencies required (uses standard library)
