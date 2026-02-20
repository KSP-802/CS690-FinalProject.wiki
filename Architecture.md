### Architecture
<img width="2850" height="1444" alt="Architecture" src="https://github.com/user-attachments/assets/5d0ab5d6-1ea8-451e-9f90-bce25ea6e3d4" />

This architecture uses a layered design to separate responsibilities:
- The Console UI handles menus and user input.
- Services implement business logic such as validation, session rules, and stats calculations.
- A repository layer manages JSON persistence so the UI and services never directly access the file.
- Data is stored locally in a JSON file to persist between runs.