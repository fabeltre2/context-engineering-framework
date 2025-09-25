# Context Engineering API Reference
Technical documentation for developers implementing the framework.

## Core Classes

### ContextEngine
Main class for managing the five-dimensional context model.

```python
class ContextEngine:
    def __init__(self, config_path: str):
        """Initialize with configuration file path"""
        
    def process_query(self, user_input: str, context: dict) -> dict:
        """Process user input with existing context"""
        
    def update_context(self, new_information: dict) -> bool:
        """Update the context with new information"""
    

    Configuration Schema
Detailed JSON schema for agent configuration files.
