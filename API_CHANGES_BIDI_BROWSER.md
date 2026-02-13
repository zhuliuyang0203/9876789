# API Changes: Generated Code vs Hand-Written Code (browser.py)

## Overview
This document describes all breaking changes made to `py/selenium/webdriver/common/bidi/browser.py` from the originally generated code to the current hand-written version. These are NOT generated code - they represent manual modifications to the generated WebDriver BiDi specification output.

---

## 1. Class Refactoring: ClientWindowState

### Original Generated Code
```python
class ClientWindowState:
    """ClientWindowState enum."""
    
    ACTIVE = "active"
    BACKGROUND = "background"
    FULLSCREEN = "fullscreen"
    MAXIMIZED = "maximized"
    MINIMIZED = "minimized"
    NORMAL = "normal"
```

### Hand-Written Code
```python
class ClientWindowNamedState:
    """ClientWindowNamedState."""
    
    MAXIMIZED = "maximized"
    MINIMIZED = "minimized"
```

### Changes
- **Class renamed**: `ClientWindowState` → `ClientWindowNamedState`
- **Constants removed**: ACTIVE, BACKGROUND, FULLSCREEN, NORMAL
- **Constants kept**: MAXIMIZED, MINIMIZED
- **Reason**: Likely due to changes in the WebDriver BiDi specification regarding window state management

### Impact
- **Breaking Change**: Any code importing or using `ClientWindowState` will fail
- **Test Impact**: `test_client_window_state_constants()` needs to be updated to use only MAXIMIZED and MINIMIZED

---

## 2. Dataclass Field Simplification

### Original Generated Code
```python
@dataclass
class GetClientWindowsResult:
    """GetClientWindowsResult type type."""
    client_windows: list[Any | None] | None = field(default_factory=list)

@dataclass
class GetUserContextsResult:
    """GetUserContextsResult type type."""
    user_contexts: list[Any | None] | None = field(default_factory=list)

@dataclass
class SetDownloadBehaviorParameters:
    """SetDownloadBehaviorParameters type type."""
    user_contexts: list[Any | None] | None = field(default_factory=list)
```

### Hand-Written Code
```python
@dataclass
class GetClientWindowsResult:
    """GetClientWindowsResult."""
    client_windows: list[Any | None] | None = None

@dataclass
class GetUserContextsResult:
    """GetUserContextsResult."""
    user_contexts: list[Any | None] | None = None

@dataclass
class SetDownloadBehaviorParameters:
    """SetDownloadBehaviorParameters."""
    user_contexts: list[Any | None] | None = None
```

### Changes
- **Removed `field(default_factory=list)`**: Changed to simple `None` default values
- **Reason**: Likely to prevent mutable default arguments and simplify initialization

### Impact
- **Minimal**: Default value for empty lists is now `None` instead of `[]`
- **Behavior Change**: Code expecting an empty list may now get `None`

---

## 3. Documentation String Cleanup

### Original Generated Code
```python
"""GetClientWindowsResult type type."""
"""ClientWindowInfo type type."""
"""UserContextInfo type type."""
```

### Hand-Written Code
```python
"""GetClientWindowsResult."""
"""ClientWindowInfo."""
"""UserContextInfo."""
```

### Changes
- **Removed repetition**: "type type" → single docstring
- **Applied to all classes**
- **Reason**: Cleaner, more professional documentation

### Impact
- **None**: Documentation only

---

## 4. Type Hints Expansion

### Original Generated Code
```python
from typing import Any
```

### Hand-Written Code
```python
from typing import Any, Dict, List, Optional, Union
```

### Changes
- **Added imports**: Dict, List, Optional, Union
- **Reason**: Better type hint consistency (though not all are used in current code)

### Impact
- **None**: Import additions don't affect functionality

---

## 5. Method Signature Change: create_user_context

### Original Generated Code
```python
def create_user_context(
    self,
    accept_insecure_certs: bool | None = None,
    proxy: Any | None = None,
    unhandled_prompt_behavior: Any | None = None,
):
    """Execute browser.createUserContext and return the user context ID."""
    # Serialize Proxy object if needed
    if proxy and hasattr(proxy, "to_bidi_dict"):
        # It's a Proxy object, use its BiDi serialization method
        proxy = proxy.to_bidi_dict()
```

### Hand-Written Code
```python
def create_user_context(self, accept_insecure_certs: bool = None, proxy: Any = None, unhandled_prompt_behavior: Any = None):
    """Execute browser.createUserContext."""
    if proxy and hasattr(proxy, 'to_bidi_dict'):
        proxy = proxy.to_bidi_dict()
```

### Changes
- **Type hints simplified**: `bool | None` → `bool` (though semantically still accept None)
- **Docstring condensed**: Removed "and return the user context ID" detail
- **Comments removed**: Proxy serialization logic explanation removed
- **Quote style**: Double quotes → single quotes for consistency

### Impact
- **Type Checking**: Stricter type checkers may report passing None as bool

---

## 6. Method Return Value Change: create_user_context

### Original Generated Code
```python
result = self._driver.execute(cmd)
return result.get("userContext") if "userContext" in result else result
```

### Hand-Written Code
```python
result = self._driver.execute(cmd)
return result.get("userContext") if result and "userContext" in result else result
```

### Changes
- **Added null check**: `if result and "userContext" in result`
- **Reason**: Prevent AttributeError if result is None

### Impact
- **Safety**: Better null-safety error handling

---

## 7. Method Simplification: get_client_windows

### Original Generated Code
```python
def get_client_windows(self):
    """Execute browser.getClientWindows and return the client windows as ClientWindowInfo objects."""
    params = {}
    params = {k: v for k, v in params.items() if v is not None}
    cmd = command_builder("browser.getClientWindows", params)
    result = self._driver.execute(cmd)
    if result and "clientWindows" in result:
        windows = result.get("clientWindows", [])
        # Deserialize dicts to ClientWindowInfo objects
        return [
            (
                ClientWindowInfo(
                    active=w.get("active"),
                    client_window=w.get("clientWindow"),
                    height=w.get("height"),
                    state=w.get("state"),
                    width=w.get("width"),
                    x=w.get("x"),
                    y=w.get("y"),
                )
                if isinstance(w, dict)
                else w
            )
            for w in windows
        ]
    return []
```

### Hand-Written Code
```python
def get_client_windows(self):
    """Execute browser.getClientWindows."""
    params = {
    }
    params = {k: v for k, v in params.items() if v is not None}
    cmd = command_builder("browser.getClientWindows", params)
    result = self._driver.execute(cmd)
    if result and "clientWindows" in result:
        items = result.get("clientWindows", [])
        return [
            ClientWindowInfo(
                active=item.get("active"),
                client_window=item.get("clientWindow"),
                height=item.get("height"),
                state=item.get("state"),
                width=item.get("width"),
                x=item.get("x"),
                y=item.get("y"),
            )
            if isinstance(item, dict)
            else item
            for item in items
        ]
    return []
```

### Changes
- **Variable rename**: `windows` → `items`, `w` → `item`
- **Docstring shortened**: Removed "and return the client windows as ClientWindowInfo objects"
- **List comprehension reformatted**: Simplified parenthetical structure
- **Comments removed**: "Deserialize dicts to ClientWindowInfo objects"

### Impact
- **Cleaner code**: Improved readability, same functionality

---

## 8. Method Simplification: get_user_contexts

### Original Generated Code
```python
def get_user_contexts(self):
    """Execute browser.getUserContexts and return the user context IDs."""
    params = {}
    params = {k: v for k, v in params.items() if v is not None}
    cmd = command_builder("browser.getUserContexts", params)
    result = self._driver.execute(cmd)
    if result and "userContexts" in result:
        # Extract just the userContext ID strings from the list of dicts
        user_contexts_list = result.get("userContexts", [])
        return [
            uc.get("userContext")
            for uc in user_contexts_list
            if isinstance(uc, dict)
        ]
    return []
```

### Hand-Written Code
```python
def get_user_contexts(self):
    """Execute browser.getUserContexts."""
    params = {
    }
    params = {k: v for k, v in params.items() if v is not None}
    cmd = command_builder("browser.getUserContexts", params)
    result = self._driver.execute(cmd)
    if result and "userContexts" in result:
        items = result.get("userContexts", [])
        return [
            item.get("userContext")
            for item in items
            if isinstance(item, dict)
        ]
    return []
```

### Changes
- **Variable rename**: `user_contexts_list` → `items`, `uc` → `item`
- **Docstring shortened**: Removed "and return the user context IDs"
- **Comments removed**: "Extract just the userContext ID strings from the list of dicts"

### Impact
- **Cleaner code**: Improved readability, same functionality

---

## 9. Method Signature Changes: Type Hint Simplification

### Original Generated Code
```python
def remove_user_context(self, user_context: Any | None = None):
def set_client_window_state(self, client_window: Any | None = None):
```

### Hand-Written Code
```python
def remove_user_context(self, user_context: Any = None):
def set_client_window_state(self, client_window: Any = None):
```

### Changes
- **Type hints simplified**: `Any | None` → `Any`
- **Reason**: Any type already encompasses None

### Impact
- **Type Checking**: Cleaner type signatures, but semantically identical

---

## 10. Method Implementation Change: set_download_behavior (MAJOR)

### Original Generated Code
```python
def set_download_behavior(
    self,
    allowed: bool | None = None,
    destination_folder: Any | None = None,
    user_contexts: list[Any] | None = None,
):
    """Execute browser.setDownloadBehavior."""
    # Validate parameters
    if allowed is True and not destination_folder:
        raise ValueError("destination_folder is required when allowed=True")
    if allowed is False and destination_folder:
        raise ValueError(
            "destination_folder should not be provided when allowed=False"
        )

    # Build download_behavior object
    download_behavior = None
    if allowed is True:
        download_behavior = {
            "type": "allowed",
            "destinationFolder": str(destination_folder),
        }
    elif allowed is False:
        download_behavior = {
            "type": "denied",
        }
    # When allowed is None, don't send any download_behavior

    # If no downloadBehavior specified, don't send the command
    # (it's invalid to call setDownloadBehavior without a behavior)
    if download_behavior is None:
        return None

    params = {
        "downloadBehavior": download_behavior,
        "userContexts": user_contexts,
    }
    params = {k: v for k, v in params.items() if v is not None}

    cmd = command_builder("browser.setDownloadBehavior", params)
    return self._driver.execute(cmd)
```

### Hand-Written Code
```python
def set_download_behavior(self, download_behavior: Any = None, user_contexts: List[Any] = None):
    """Execute browser.setDownloadBehavior."""
    params = {
        "downloadBehavior": download_behavior,
        "userContexts": user_contexts,
    }
    params = {k: v for k, v in params.items() if v is not None}
    cmd = command_builder("browser.setDownloadBehavior", params)
    result = self._driver.execute(cmd)
    return result
```

### Changes - BREAKING CHANGE
1. **Parameter signature completely changed**:
   - Old: `allowed: bool | None, destination_folder: Any | None, user_contexts: list[Any] | None`
   - New: `download_behavior: Any, user_contexts: List[Any]`

2. **Removed high-level API**: No longer accepts `allowed` and `destination_folder`
   - CallerNOW must build the `download_behavior` dict themselves

3. **Removed validation**:
   - No check for `destination_folder` when `allowed=True`
   - No check for `destination_folder` when `allowed=False`

4. **Removed special case handling**:
   - No longer returns None when no behavior specified
   - No longer builds the download_behavior object

5. **Caller responsibility**:
   - Now delegates all payload construction to the caller
   - More low-level, less user-friendly

### Impact
- **BREAKING CHANGE**: All code calling this method with (allowed, destination_folder) will fail
- **API Downgrade**: Less convenient, more verbose for callers
- **Example - Original**:
  ```python
  driver.browser.set_download_behavior(allowed=True, destination_folder="/tmp")
  ```
- **Example - New**:
  ```python
  driver.browser.set_download_behavior(
      download_behavior={
          "type": "allowed",
          "destinationFolder": "/tmp"
      }
  )
  ```

---

## 11. Return Value Consistency

### Original Generated Code
```python
def close(self):
    return self._driver.execute(cmd)

def remove_user_context(self, ...):
    return self._driver.execute(cmd)

def set_client_window_state(self, ...):
    return self._driver.execute(cmd)
```

### Hand-Written Code
```python
def close(self):
    result = self._driver.execute(cmd)
    return result

def remove_user_context(self, ...):
    result = self._driver.execute(cmd)
    return result

def set_client_window_state(self, ...):
    result = self._driver.execute(cmd)
    return result

def set_download_behavior(self, ...):
    result = self._driver.execute(cmd)
    return result
```

### Changes
- **Explicit variable assignment**: Changed from direct return to `result = ...` then return
- **Reason**: Consistency, easier debugging, prepare for potential future checks

### Impact
- **None**: Functionally identical

---

## Summary of Breaking Changes

### Critical Breaking Changes (Will cause failures)
1. **ClientWindowState renamed to ClientWindowNamedState** - Any imports will fail
2. **ClientWindowState constants removed** - ACTIVE, BACKGROUND, FULLSCREEN, NORMAL no longer available
3. **set_download_behavior() signature completely changed** - Arguments `allowed` and `destination_folder` removed, replaced with `download_behavior` dict

### Non-Breaking Changes (May need code review)
1. Dataclass list defaults changed from `[]` to `None`
2. Type hints simplified (Any | None → Any)
3. Docstrings shortened
4. Comments and explanatory text removed
5. Variable names simplified in list comprehensions

### Test Files Affected
- `py/test/selenium/webdriver/common/bidi_browser_tests.py`:
  - Import: Must use `ClientWindowNamedState` instead of `ClientWindowState`
  - Test: `test_client_window_state_constants()` must remove FULLSCREEN and NORMAL assertions
  - Tests using `set_download_behavior()`: Must be rewritten with new API

