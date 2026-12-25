# Trellomize

A CLI-based collaborative project and task management system inspired by Trello, built with Python. Trellomize supports role-based access control, terminal Kanban boards, hashed password authentication, activity logging, and JSON-based persistence.

## Features

- **User & Admin Authentication:**
  - User sign-up and login with input validation (regex email format, username of at least 6 characters, password of at least 8 characters) and masked password input (`getpass`).
  - Password hashing using `bcrypt`.
  - System admin CLI utility (`manager.py` via `argparse`) to create an admin account (`create-admin`) or reset all stored data (`purge-data`).
  - Admin controls to activate or deactivate user accounts.
- **Project Management:**
  - Create projects with unique IDs and view projects separately as a **Leader** or **Member**.
  - Role-based permissions: only the project leader can add or remove members, create tasks, or delete the project.
- **Kanban Task Management:**
  - Terminal Kanban board rendered with `rich` across five workflow statuses: `BACKLOG`, `TODO`, `DOING`, `DONE`, and `ARCHIVED`.
  - Tasks include unique IDs (`uuid`), automatic start and due timestamps (defaulting to 24 hours), title, description, priority levels (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`), multiple assignees, and timestamped comments.
  - Tasks can be opened using their 8-character short ID; only the project leader or assigned members can update task details.
- **Logging & Persistence:**
  - Activity, warning, and error logging to `logfile.log` via `loguru` (with 500 MB log rotation).
  - Local JSON file storage (`user.json`, `admin.json`, `projects.json`).
- **Unit Testing:**
  - `unittest` suite covering email, username, and password validation rules.

## Project Structure

```text
trellomize/
├── main.py             # Application entry point and main CLI loops (user & admin)
├── manager.py          # Admin CLI utility (create-admin, purge-data)
├── user.py             # User/Admin classes, input validation, authentication, and logging
├── projects.py         # Project management, membership controls, and user activation
├── tasks.py            # Task model, Rich Kanban board, and task detail management
├── test.py             # Unit tests for user input validation
└── requirements.txt    # Python dependencies
```

## Requirements

- **Python 3.12+** (uses PEP 701 nested f-string syntax)
- Dependencies listed in `requirements.txt` (`bcrypt`, `loguru`, `rich`)

> **Note:** Several menus call `cls` directly to clear the screen, so the terminal interface is optimized for **Windows** (it still runs on macOS/Linux with minor `cls` notices).

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ParmisMiremadi/trellomize.git
   cd trellomize
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Create a system admin (optional):**
   ```bash
   python manager.py create-admin --username <admin_user> --password <admin_pass>
   ```
   To reset all stored JSON data (`admin.json`, `user.json`, `projects.json`):
   ```bash
   python manager.py purge-data
   ```

4. **Run the application:**
   ```bash
   python main.py
   ```

5. **Run unit tests:**
   ```bash
   python -m unittest test.py
   ```

## Team & Contributions

Developed as a Python course mini-project:

- **Mahshid Rajabi Rad** ([@mah05rad](https://github.com/mah05rad)) — User & Admin authentication (`user.py`, `manager.py`), logging system (`loguru`), unit tests (`test.py`), and code review & debugging
- **Parmis Miremadi** ([@ParmisMiremadi](https://github.com/ParmisMiremadi)) — Project management (`projects.py`), Kanban task system (`tasks.py`), and main CLI interaction flow (`main.py`)
