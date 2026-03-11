---
name: flexirule-process-development
description: Comprehensive guide for building FlexiRule Processes and Operations. Covers process doctypes, operations, configuration schemas, and process adapters.
---

# FlexiRule Process Development

FlexiRule Processes are file-backed modules that contain reusable operations for the graph engine.

## Core Concepts

- **Process**: A grouping of reusable operations (DocType container).
- **Process Operation**: Atomic logic units within a Process (Child Table).
- **Config Schema**: Every operation must define a `config_schema` (JSON Schema) that generates the UI configuration dialog dynamically.

## Process Architecture

```
┌─────────────────────────────────────────┐
│           Process DocType                │
│  ruleflow/doctype/process/process.py     │
│  - Module reference                     │
│  - Operations (Child Table)             │
└─────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────┐
│        Process Operation                │
│  - func_name: Python function name      │
│  - config_schema: UI configuration      │
│  - output_schema: Return value schema   │
│  - writes_to: Document/Context/None     │
└─────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────┐
│         Process Adapter                 │
│  ruleflow/process/{name}/{name}.py      │
│  - execute(context, func, config)       │
│  - Individual operation functions       │
└─────────────────────────────────────────┘
```

## Base Skill

This skill extends the global `frappe-doctype-development` skill. For general Frappe DocType questions, refer to that skill.

## Process DocType Structure

The Process DocType (`ruleflow/doctype/process/process.json`) defines:

| Field | Type | Description |
|-------|------|-------------|
| `process_name` | Data | Unique identifier |
| `module` | Link | Module Def |
| `default_ref_doctype` | Link | Default DocType |
| `description` | Data | Description |
| `is_standard` | Select | Yes/No - if Yes, file-backed |
| `operations` | Table | Process Operation child table |

## Process Operation Structure

Each operation in `ruleflow/doctype/process_operation/process_operation.json`:

| Field | Type | Description |
|-------|------|-------------|
| `func_name` | Data | Python function name |
| `label` | Data | Display label |
| `enabled` | Check | Whether operation is available |
| `config_schema` | Code | JSON Schema for UI |
| `output_schema` | Code | JSON Schema for output |
| `writes_to` | Select | Document/Context/None |
| `writes_vars` | Code | JSON array of context vars |
| `reads_vars` | Code | JSON array of input vars |
| `visible_in_builder` | Check | Show in UI |
| `icon` | Data | Icon class |
| `color` | Data | Color hex |

## Creating a Process

### 1. Create Process DocType Record

Create a new Process document with:
- `process_name`: Unique name
- `module`: Associated module
- `is_standard`: "Yes" for file-backed

### 2. Define Operations

Add operations with:
- `func_name`: Python function name (e.g., `validate_email`)
- `label`: UI display name
- `config_schema`: JSON Schema for configuration

### 3. Create Process Adapter

Create file: `ruleflow/process/{process_name}/{process_name}.py`

```python
import frappe
from frappe import _

def execute(context, func=None, config=None):
    """
    Entry point for process execution.
    Called by Process.execute()
    """
    operations = {
        "validate_email": validate_email,
        "enrich_data": enrich_data,
    }
    
    if func and func in operations:
        return operations[func](context, config)
    
    frappe.throw(_("Operation {0} not found").format(func))

def validate_email(context, config):
    """Validate email address"""
    email = context.get("doc", {}).get("email")
    
    # Configuration from config_schema
    check_dns = config.get("check_dns", False)
    
    # Validation logic
    is_valid = "@" in email and "." in email.split("@")[1]
    
    return {
        "is_valid": is_valid,
        "email": email
    }

def enrich_data(context, config):
    """Enrich data from external source"""
    doc = context.get("doc", {})
    
    # Read from context variables
    customer_id = context.get("vars", {}).get("customer_id")
    
    # Enrichment logic
    result = {
        "customer_name": "Acme Corp",
        "total_orders": 42
    }
    
    return result
```

## Configuration Schema

Every operation must define a `config_schema` (JSON Schema) that generates the UI configuration dialog:

```json
{
    "fieldname": "check_dns",
    "fieldtype": "Check",
    "label": "Check DNS Records",
    "default": 0
}
```

Example with dependencies:
```json
[
    {
        "fieldname": "validation_type",
        "fieldtype": "Select",
        "label": "Validation Type",
        "options": "Email\nPhone\nURL",
        "reqd": 1
    },
    {
        "fieldname": "check_dns",
        "fieldtype": "Check",
        "label": "Check DNS Records",
        "depends_on": "eval:doc.validation_type=='Email'"
    }
]
```

## Output Schema

Define what the operation returns:

```json
{
    "type": "object",
    "properties": {
        "is_valid": {
            "type": "boolean",
            "description": "Whether validation passed"
        },
        "email": {
            "type": "string",
            "description": "The validated email"
        },
        "errors": {
            "type": "array",
            "items": {"type": "string"},
            "description": "Validation errors if any"
        }
    },
    "required": ["is_valid"]
}
```

## Writing to Context vs Document

### Writes_to: "Context"

Operation result is stored in context variables:

```python
def my_operation(context, config):
    result = {"calculated_value": 42}
    # Automatically stored in context['vars'][return_variable]
    return result
```

Requires `return_variable` on the action.

### Writes_to: "Document"

Operation modifies the document directly:

```python
def update_document(context, config):
    doc = context.get("doc")
    doc.set("status", "Processed")
    doc.set("processed_by", "FlexiRule")
    return {"success": True}
```

### Writes_to: "None"

Operation has no side effects:

```python
def send_notification(context, config):
    frappe.sendmail(...)
    return {"sent": True}
```

## Base Skill

This skill extends the global `frappe-doctype-development` skill. For general Frappe DocType questions, refer to that skill.

## Creating a Process Adapter

1. Create a logical folder in `ruleflow/process/{name}/` (or in your custom app if extending).
2. Add `__init__.py` housing the Python adapter functions.
3. Every Python function mapped as an operation MUST return a dictionary conforming to its `output_schema`.

## Configuration Schema (Important)

Every configuration field MUST be representable as a valid Frappe DocField. UI-only properties are strictly forbidden.

Example field in a `config_schema`:
```json
{
    "fieldname": "my_field",
    "fieldtype": "Data",
    "label": "My Field",
    "reqd": 1,
    "depends_on": "eval:doc.other_field=='value'"
}
```

## Error Handling

When writing operations, use the custom exceptions provided by FlexiRule to ensure the graph engine handles states correctly:
- `RuleEngineError` - Base exception
- `ConfigurationValidationError` - Schema validation failures

```python
from flexirule.ruleflow.core.exceptions import RuleEngineError

def risky_operation(context, config):
    if some_condition:
        raise RuleEngineError("Operation failed: {0}".format(details))
    
    return {"result": "success"}
```

## Syncing Changes

Processes and their schemas are synched from code into the database during migration.
After changing a Process definition or its schema mapping, ALWAYS run:
```bash
bench --site [site] migrate
```

## Available Processes in FlexiRule

FlexiRule includes several built-in processes:

| Process | Description |
|---------|-------------|
| `Deduplication` | Find and merge duplicate records |
| `Enrichment` | Data enrichment from external sources |
| ` MDM` | Master Data Management |
| `Normalization` | Data standardization |
| `Notification` | Send notifications |
| `Validation` | Data validation rules |

## Process Development Best Practices

1. **Always validate input**: Check required config fields
2. **Return consistent structure**: Match your output_schema
3. **Use SafeFrappeAPI**: For read operations in conditions
4. **Handle errors gracefully**: Return error info in result
5. **Document your operations**: Clear label and description

## JavaScript Adapter

For client-side logic, create a matching JS file:

`ruleflow/process/{name}/{name}.js`

```javascript
flexirule.processes['MyProcess'] = {
    validate_email: function(context, config) {
        // Client-side validation logic
        return {
            is_valid: true,
            email: context.doc.email
        };
    }
};
```
