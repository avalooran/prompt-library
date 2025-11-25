---
name: python_file_manager_prompt
description: Python file manager module implementation
---

# Python File Manager Module

**Implementation:**

```python
import os
from pathlib import Path
from typing import Optional

class FileManager:
    def __init__(self, base_path: str = '.'):
        self.base_path = Path(base_path)
    
    def read_file(self, file_path: str) -> Optional[str]:
        try:
            full_path = self.base_path / file_path
            with open(full_path, 'r') as f:
                return f.read()
        except Exception as e:
            print(f"Error reading file: {e}")
            return None
    
    def write_file(self, file_path: str, content: str) -> bool:
        try:
            full_path = self.base_path / file_path
            full_path.parent.mkdir(parents=True, exist_ok=True)
            with open(full_path, 'w') as f:
                f.write(content)
            return True
        except Exception as e:
            print(f"Error writing file: {e}")
            return False
    
    def delete_file(self, file_path: str) -> bool:
        try:
            full_path = self.base_path / file_path
            if full_path.exists():
                full_path.unlink()
                return True
            return False
        except Exception as e:
            print(f"Error deleting file: {e}")
            return False
```

**Configuration (config.py):**
```python
FILE_BASE_PATH = './data'
```

**Dependencies (requirements.txt):**
No external dependencies required (uses standard library)
