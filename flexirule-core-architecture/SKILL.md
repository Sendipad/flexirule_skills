---
name: flexirule-core-architecture
description: Comprehensive guide for understanding and modifying the core architecture of FlexiRule. Covers execution engine, condition compiler, coordinator, and security model.
---

# FlexiRule Core Architecture

FlexiRule is an advanced, graph-based Rule Engine for Frappe v15+. It replaces scattered Python hooks with deterministic, auditable, and file-backed execution flows.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                      Rule Builder (VueFlow)                      │
│           public/js/flexirule/rule_builder/                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Rule DocType                              │
│            ruleflow/doctype/rule/rule.py                         │
│  - Trigger Events: Before Save, Validate, After Submit, etc.     │
│  - Actions: Graph-based flow definition                         │
│  - Conditions: Compiled expressions                             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    RuleCoordinator                                │
│            ruleflow/core/coordinator.py                         │
│  - Entry point for rule execution                               │
│  - Cache management (Redis + local)                            │
│  - Eligibility checking                                        │
│  - Async/Sync execution dispatch                               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      RuleEngine                                  │
│             ruleflow/core/engine.py                              │
│  - Graph execution with cycle detection                         │
│  - Timeout protection (configurable)                           │
│  - SafeFrappeAPI for sandboxed evaluation                      │
│  - Action handler dispatch via Strategy Pattern                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Action Handlers                                │
│          ruleflow/core/action_handlers/                          │
│  - ConditionHandler: Branch logic                               │
│  - LoopHandler: Iteration support                               │
│  - ProcessHandler: External process execution                   │
│  - SimpleActions: Stop, Wait, SetValue, etc.                   │
└─────────────────────────────────────────────────────────────────┘
```

## Core Philosophy

- FlexiRule MUST feel native to Frappe.
- It leverages Frappe metadata, permissions, and background job systems.
- Visual configuration is the source of truth (`condition_json` for UI, `condition_expression` for execution).
- The Engine MUST NEVER interpret JSON at runtime. All conditions must be compiled via the `ConditionCompiler`.

## Base Skill

This skill extends the global `frappe-app-development` skill. For general Frappe architecture questions, refer to that skill.

## Key Components

### 1. RuleEngine (`ruleflow/core/engine.py`)

The main execution engine with these key features:

- **Cycle Detection**: Maximum 100 visits per node, 1000 total iterations
- **Timeout Protection**: Configurable max execution time (default 30s)
- **SafeFrappeAPI**: Read-only proxy for Frappe APIs in conditions
- **Action Dispatch**: Uses Strategy Pattern via `HandlerRegistry`

Key classes:
```python
from flexirule.ruleflow.core.engine import RuleEngine, SafeFrappeAPI

# Execute a rule
engine = RuleEngine(rule_doc, execution_context={"test_mode": True})
result = engine.execute(doc)
```

### 2. RuleCoordinator (`ruleflow/core/coordinator.py`)

Entry point for rule execution:

- **Rule Map Cache**: Unified cache for doctype→event→rules mapping
- **Eligibility Check**: Validates trigger conditions before execution
- **Async Dispatch**: Queues rules for background execution

Key methods:
```python
from flexirule.ruleflow.core.coordinator import RuleCoordinator

# Execute rules for a document event
RuleCoordinator.execute_rules(doc, "validate")

# Check eligibility
is_eligible, reason = RuleCoordinator.check_eligibility(rule_doc, doc, event_name)
```

### 3. Action Handler Registry (`ruleflow/core/action_handlers/`)

Pluggable architecture for action types:

```python
from flexirule.ruleflow.core.action_handlers import HandlerRegistry, ActionHandler

# Register custom handler
class MyCustomHandler(ActionHandler):
    action_type = "My Custom Action"
    
    def execute(self, action, context, engine):
        # Custom logic
        return result, next_action_id

HandlerRegistry.register(MyCustomHandler())
```

### 4. Condition Compiler (`ruleflow/core/compiler.py`)

Converts JSON AST to safe Python expressions:

```python
from flexirule.ruleflow.core.compiler import ConditionCompiler

compiler = ConditionCompiler()
expression = compiler.compile(condition_json)
is_valid, error = compiler.validate(expression)
```

## Safety Constraints

You MUST NOT modify the following without explicit approval or extreme caution:

1. **Rule execution hooks** (`ruleflow/hooks.py`)
2. **Engine graph execution** (`_execute_graph` in `engine.py`)
3. **Condition compiler security** (`validate` method in `compiler.py`)
4. **Permission checks** (`core/permissions.py`)
5. **Process sync mechanism** (`process_sync.py`)

## Execution Evaluation

All user-provided expressions must be evaluated using `SafeFrappeAPI`. Raw `frappe` imports are forbidden in rule evaluation contexts.

```python
from flexirule.ruleflow.core.engine import SafeFrappeAPI

result = frappe.safe_eval(
    expression,
    eval_locals={
        'doc': context['doc'],
        'frappe': SafeFrappeAPI(),
        'utils': frappe.utils,
        'resolve': FieldResolver.resolve,
    }
)
```

## Trigger Events

FlexiRule supports these document events:

| Event | Description | Allowed Modifications |
|-------|-------------|---------------------|
| `Before Naming` | Before auto-naming | None |
| `Before Insert` | Before first save | All fields |
| `Before Save` | Before each save | All fields |
| `Validate` | During validation | All fields |
| `Before Submit` | Before submission | Read-only allowed |
| `After Insert` | After first save | Not recommended |
| `After Save` | After each save | Not recommended |
| `On Submit` | After submission | Limited |
| `Before Cancel` | Before cancellation | Limited |
| `On Cancel` | After cancellation | Limited |
| `On Change` | On field value change | Depends |

## Development Workflow

- Any change to DocTypes must be followed by `bench --site [site] migrate`.
- Any change to System Logic must be followed by `bench clear-cache`.

## Key Files Reference

| File | Purpose |
|------|---------|
| `ruleflow/core/engine.py` | Main execution engine |
| `ruleflow/core/coordinator.py` | Rule coordination & cache |
| `ruleflow/core/compiler.py` | Condition compilation |
| `ruleflow/core/evaluator.py` | Expression evaluation |
| `ruleflow/core/permissions.py` | Security & permissions |
| `ruleflow/core/action_handlers/__init__.py` | Handler registry |
| `ruleflow/core/contracts.py` | Action type contracts |
| `ruleflow/api.py` | Whitelisted API endpoints |
| `ruleflow/hooks.py` | Doc event integration |

## Common Patterns

### Creating a Custom Action Handler

```python
# ruleflow/core/action_handlers/my_custom.py
from flexirule.ruleflow.core.action_handlers import ActionHandler, HandlerRegistry

class MyCustomHandler(ActionHandler):
    action_type = "My Custom Action"
    
    def execute(self, action, context, engine):
        # Get configuration
        config = engine._get_action_config(action)
        
        # Access document
        doc = context.get("doc")
        
        # Access variables
        vars = context.get("vars", {})
        
        # Log execution
        engine._log("INFO", f"Executing custom action: {action.action_label}")
        
        # Return result and next action ID
        return {"status": "done"}, action.next_step_if_true
    
    def validate(self, action, context):
        errors = []
        # Add validation logic
        return errors

# Register the handler
HandlerRegistry.register(MyCustomHandler())
```

### Testing Rules

```python
from flexirule.ruleflow.api import test_rule

result = test_rule(
    rule_name="Test Rule",
    doctype="Sales Invoice",
    docname="SINV-001"
)

if result["success"]:
    print(result["execution_path"])
```
