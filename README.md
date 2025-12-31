# User Configuration Manager

A simple Python application that demonstrates CRUD (Create, Read, Update, Delete) operations for managing user configuration settings.

## Overview

This project implements a user configuration management system that allows you to:

- **Create** new settings
- **Read/View** all existing settings
- **Update** existing settings
- **Delete** settings

The application uses a Python dictionary to store configuration settings as key-value pairs, with automatic normalization of keys and values to lowercase for consistency.

## How It Works

### Data Structure

Settings are stored in a dictionary where:

- **Keys** represent setting names (e.g., "theme", "notifications", "volume")
- **Values** represent setting values (e.g., "dark", "enabled", "high")

### CRUD Operations

#### 1. **CREATE** - `add_setting(settings, setting_pair)`

Adds a new configuration setting to the dictionary.

**Parameters:**

- `settings`: The dictionary containing all settings
- `setting_pair`: A tuple containing (key, value) pair

**Features:**

- Automatically converts keys and values to lowercase
- Prevents duplicate keys (returns error message if key already exists)
- Returns success message upon successful addition

**Example:**

```python
settings = {}
result = add_setting(settings, ("Theme", "Dark"))
# Result: "Setting 'theme' added with value 'dark' successfully!"
```

#### 2. **READ** - `view_settings(settings)`

Displays all current configuration settings in a formatted view.

**Parameters:**

- `settings`: The dictionary containing all settings

**Features:**

- Shows all settings in a readable format
- Capitalizes keys for display (for better readability)
- Returns a message if no settings exist

**Example:**

```python
settings = {"theme": "dark", "notifications": "enabled"}
result = view_settings(settings)
# Output:
# Current User Settings:
# Theme: dark
# Notifications: enabled
```

#### 3. **UPDATE** - `update_setting(settings, setting_pair)`

Modifies the value of an existing configuration setting.

**Parameters:**

- `settings`: The dictionary containing all settings
- `setting_pair`: A tuple containing (key, value) pair

**Features:**

- Automatically converts keys and values to lowercase
- Validates that the setting exists before updating
- Returns error message if setting doesn't exist
- Returns success message upon successful update

**Example:**

```python
settings = {"theme": "dark"}
result = update_setting(settings, ("Theme", "Light"))
# Result: "Setting 'theme' updated to 'light' successfully!"
```

#### 4. **DELETE** - `delete_setting(settings, key)`

Removes a configuration setting from the dictionary.

**Parameters:**

- `settings`: The dictionary containing all settings
- `key`: The name of the setting to delete

**Features:**

- Automatically converts key to lowercase
- Validates that the setting exists before deletion
- Returns error message if setting doesn't exist
- Returns success message upon successful deletion

**Example:**

```python
settings = {"theme": "dark", "notifications": "enabled"}
result = delete_setting(settings, "Theme")
# Result: "Setting 'theme' deleted successfully!"
```

## Usage Example

```python
# Initialize settings dictionary
settings = {}

# CREATE - Add settings
add_setting(settings, ("Theme", "Dark"))
add_setting(settings, ("Notifications", "Enabled"))
add_setting(settings, ("Volume", "High"))

# READ - View all settings
print(view_settings(settings))
# Output:
# Current User Settings:
# Theme: dark
# Notifications: enabled
# Volume: high

# UPDATE - Modify a setting
update_setting(settings, ("Theme", "Light"))
print(view_settings(settings))
# Output:
# Current User Settings:
# Theme: light
# Notifications: enabled
# Volume: high

# DELETE - Remove a setting
delete_setting(settings, "Notifications")
print(view_settings(settings))
# Output:
# Current User Settings:
# Theme: light
# Volume: high
```

## Key Features

1. **Case Insensitive**: All keys and values are automatically converted to lowercase for consistency
2. **Error Handling**: Functions validate operations and return informative error messages
3. **Duplicate Prevention**: Prevents adding duplicate keys
4. **Existence Validation**: Update and delete operations check if settings exist before performing actions
5. **Clean Display**: View function formats settings in a user-friendly way

## Testing

The project includes test data in the code:

```python
test_settings = {
    "theme": "dark",
    "notifications": "enabled",
    "volume": "high"
}
```

You can use this dictionary to test all CRUD operations.

## CRUD Summary

| Operation  | Function           | Description                               |
| ---------- | ------------------ | ----------------------------------------- |
| **C**reate | `add_setting()`    | Adds a new setting to the dictionary      |
| **R**ead   | `view_settings()`  | Displays all settings in a formatted view |
| **U**pdate | `update_setting()` | Modifies the value of an existing setting |
| **D**elete | `delete_setting()` | Removes a setting from the dictionary     |

## Future Enhancements

Potential improvements could include:

- Persistent storage (saving to JSON file or database)
- User interface (CLI menu or GUI)
- Setting validation (type checking, value constraints)
- Import/Export functionality
- Setting categories or groups
