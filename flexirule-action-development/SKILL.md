---
name: flexirule-action-development
description: Comprehensive guide for understanding and creating the 10 native Action Types in FlexiRule Control Flow (Condition, Set Value, Sub-Rule, Loop, Switch, Wait, Stop, Entry Action, Raise Error, Notify).
---

# FlexiRule Native Action Development

FlexiRule natively supports 10 core Action Types that manage the graph's control flow, branching, state mutation, and execution lifecycle. Unlike `Process` actions, these native types are hardcoded and tightly integrated into the Engine and Visual Builder.

## Action Type Contracts

Each action type follows a contract defined in `ruleflow/core/contracts.py`:

```python
ACTION_TYPE_CONTRACT = {
    "Condition": {
        "required_fields": ["condition_json"],
        "has_next_true": True,
        "has_next_false": True,
        "terminal": False,
    },
    "Process": {
        "required_fields": ["process_name", "operation"],
        "has_next_true": True,
        "has_next_false": False,
        "terminal": False,
    },
    # ... more types
}
```

## Core native Action Types

### 1. Entry Action
- **Purpose:** The designated root node of the rule graph.
- **Behavior:** Triggered automatically when the Rule conditions (e.g., DocType events) are met.
- **Contract:** Has `next_step_if_true`. No `config` or mapping required.
- **Implementation:** `ruleflow/core/action_handlers/simple_actions.py`

### 2. Condition
- **Purpose:** Branch the flow based on a logical evaluation.
- **Behavior:** 
  - Frontend: Generates a JSON AST stored in `condition_json`.
  - Backend: The `ConditionCompiler` compiles JSON to a sandboxed Python expression in `condition_expression`.
  - Execution: Evaluated dynamically using `ConditionEvaluator` against the current `context`.
- **Contract:** Requires `condition_json`. Supports `next_step_if_true` and `next_step_if_false`.
- **Implementation:** `ruleflow/core/action_handlers/condition.py`

```python
class ConditionHandler(ActionHandler):
    action_type = "Condition"
    
    def execute(self, action, context, engine):
        if not action.condition_expression:
            if action.condition_json:
                raise ValueError("Action has condition_json but no compiled condition_expression")
            result = True
        else:
            result = engine._evaluate_python_condition(action.condition_expression, context)
        
        next_id = action.next_step_if_true if result else action.next_step_if_false
        return result, next_id
```

### 3. Switch
- **Purpose:** Directs flow down multiple possible paths based on a specific context value.
- **Behavior:** Reads `config` (expected to define the test variable and case branches). Unlike standard binary Condition nodes, Switch determines which edge to follow by matching the evaluated value against predefined cases. 
- **Contract:** Requires `config` to define routing logic.
- **Implementation:** `ruleflow/core/action_handlers/switch.py`

### 4. Loop
- **Purpose:** Iterate over a collection (e.g., a child table or a list in `vars`).
- **Behavior:** 
  - Executes a sub-graph of actions for each item in the collection.
  - The loop state (current item, index) is temporarily injected into the context.
  - Useful for array iteration or data aggregations.
- **Contract:** Requires `config` specifying the iteratee path. Supports `next_step_if_true` (loop body) and optionally a continuation step when the loop terminates.
- **Implementation:** `ruleflow/core/action_handlers/loop.py`

```python
class LoopHandler(ActionHandler):
    action_type = "Loop"
    
    def execute(self, action, context, engine):
        # Initialize loop state storage
        if "_loops" not in context["vars"]:
            context["vars"]["_loops"] = {}
        
        loop_state = context["vars"]["_loops"].get(action.action_id, {"index": 0, "initialized": False})
        config = engine._get_action_config(action)
        
        iterator_name = config.get("iterator")  # e.g., "doc.items"
        item_alias = config.get("alias", "item")
        
        items = []
        if iterator_name:
            items = engine._evaluate_python_condition(iterator_name, context)
        
        current_index = loop_state["index"]
        
        if current_index < len(items):
            # Valid iteration
            item = items[current_index]
            context["vars"][item_alias] = item
            context["vars"]["loop"] = {
                "index": current_index,
                "first": current_index == 0,
                "last": current_index == len(items) - 1,
                "length": len(items),
            }
            
            loop_state["index"] += 1
            context["vars"]["_loops"][action.action_id] = loop_state
            return True, action.next_step_if_true
        else:
            # Loop finished
            if action.action_id in context["vars"]["_loops"]:
                del context["vars"]["_loops"][action.action_id]
            return False, action.next_step_if_false
```

### 5. Set Value
- **Purpose:** Mutates the state of the current document or context variables dynamically.
- **Behavior:** Parses the `value_template` as a Jinja/Expression string and assigns the result to the `target_field`.
- **Validation:** Check `contract.js` validation to ensure `check_target_field_editable` enforces read-only constraints on Frappe documents.
- **Implementation:** `ruleflow/core/action_handlers/simple_actions.py`

```python
class SetValueHandler(ActionHandler):
    action_type = "Set Value"
    
    def execute(self, action, context, engine):
        target_field = getattr(action, "target_field", None)
        value_template = getattr(action, "value_template", "") or ""
        
        # Render Jinja template with SafeFrappeAPI
        template_context = {
            "doc": context.get("doc"),
            "vars": context.get("vars", {}),
            "frappe": SafeFrappeAPI(),
            "utils": frappe.utils,
        }
        rendered_value = frappe.render_template(value_template, template_context)
        
        # Set the value on the document
        doc = context.get("doc")
        if doc and hasattr(doc, "set"):
            doc.set(target_field, rendered_value)
        
        return rendered_value, getattr(action, "next_step_if_true", None)
```

### 6. Sub-Rule
- **Purpose:** Reusability. Executes another active Rule as a synchronous child process.
- **Behavior:** 
  - Graph pauses, passes the current `context` (or mapped inputs) to the specific `rule`.
  - On completion, the child rule can return a payload to be merged back into the parent's `vars`.
- **Contract:** Requires `rule` (target rule name). 
- **Implementation:** `ruleflow/core/action_handlers/sub_rule.py`

### 7. Wait
- **Purpose:** Pauses execution.
- **Behavior:** Introduces a delay (e.g., sleep) or yields the thread, pushing continuation to a background job or waiting for an external callback event before proceeding to the next node.

### 8. Notify
- **Purpose:** User communication.
- **Behavior:** Triggers a system notification, Email, or Frappe Toast message.
- **Contract:** Requires `notification_template` (Jinja format) and `notification_type` to dictate the behavior.

### 9. Raise Error
- **Purpose:** Abnormal termination. 
- **Behavior:** Halts execution immediately, rolling back any database transaction, and throws a Frappe `ValidationError` containing the parsed `error_template`.
- **Contract:** Requires `error_template`. Terminal node (no next steps).

### 10. Stop
- **Purpose:** Normal termination.
- **Behavior:** Ends the rule execution cleanly without throwing an error. Used to exit early from branches where no further action is required.
- **Contract:** Terminal node (no next steps).

## Action Handler Registration

All handlers are registered in `ruleflow/core/action_handlers/__init__.py`:

```python
from flexirule.ruleflow.core.action_handlers import (
    condition,
    loop,
    process,
    simple_actions,
    sub_rule,
    switch,
)

# Handlers are automatically registered when imported
# via HandlerRegistry.register() calls in each module
```

## Creating a Custom Action Handler

To create a new action type:

1. Create a new file in `ruleflow/core/action_handlers/`
2. Implement the `ActionHandler` abstract class
3. Register the handler

```python
# ruleflow/core/action_handlers/my_action.py
from flexirule.ruleflow.core.action_handlers import ActionHandler, HandlerRegistry

class MyActionHandler(ActionHandler):
    action_type = "My Custom Action"
    
    def execute(self, action, context, engine):
        """Execute the action"""
        config = engine._get_action_config(action)
        
        # Your logic here
        result = {"status": "completed"}
        
        # Return (result, next_action_id)
        return result, action.next_step_if_true
    
    def validate(self, action, context):
        """Optional validation"""
        errors = []
        if not action.some_required_field:
            errors.append("Required field is missing")
        return errors

# Register the handler
HandlerRegistry.register(MyActionHandler())
```

## Best Practices

1. **Never parse JSON at runtime:** Condition and Loop nodes must have their logic compiled pre-execution for security and performance.
2. **Context Mutability:** Native actions (like `Set Value` or `Loop`) manipulate the shared `context.vars` dictionary. The Visual Builder tracks these state transformations to validate downstream mappings.
3. **Frontend Validation:** Whenever you modify how a Native Action behaves, update `ACTION_TYPE_CONTRACT` in `public/js/flexirule/core/contracts.js` so that the UI correctly enforces required fields and node connectivity constraints.
4. **Use SafeFrappeAPI:** When accessing Frappe data in actions, always use the safe API to prevent write operations in read-only contexts.

## File Reference

| File | Action Type |
|------|-------------|
| `action_handlers/condition.py` | Condition |
| `action_handlers/loop.py` | Loop |
| `action_handlers/process.py` | Process |
| `action_handlers/simple_actions.py` | Stop, Wait, Set Value, Raise Error, Notify |
| `action_handlers/sub_rule.py` | Sub-Rule |
| `action_handlers/switch.py` | Switch |
| `contracts.py` | All (contracts) |
