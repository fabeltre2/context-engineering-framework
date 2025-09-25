# JSON Schema Validation Instructions

## Using the Schema for Validation

### With VS Code:
1. Install the "JSON Schema Validator" extension
2. The schema will automatically validate your JSON files
3. Get autocomplete and error highlighting

### With Command Line:
```bash
# Install ajv-cli
npm install -g ajv-cli

# Validate a configuration file
ajv validate -s context-engineering-schema.json -d your-agent-config.json



### With Python:
```python
import jsonschema
import json

# Load schema and config
with open('context-engineering-schema.json') as f:
    schema = json.load(f)

with open('your-agent-config.json') as f:
    config = json.load(f)

# Validate
jsonschema.validate(instance=config, schema=schema)
```

## Required Fields
- `version`: Must follow semantic versioning (e.g., "1.0.0")
- `metadata`: Basic agent information
- `identity_context`: Agent personality and capabilities
- `situational_context`: Usage context
- `operational_context`: Performance guidelines

## Optional Enhancements
The schema supports additional validation for:
- Date formats
- Enum values
- Array constraints
- Number ranges
```
