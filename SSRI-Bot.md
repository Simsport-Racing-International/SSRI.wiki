# 📘 SSRI Bot

> Repository: [SSRI_Bot](https://github.com/SemSpenkelink/SSRI_Bot)  
> Owner: Sem

---

## 📚 Table of Contents
- [Description](#description)
- [Features](#features)
- [Functionality](#functionality)
- [How to Use](#how-to-use-discord-commands)


---

## 📝 Description

_This Wiki discribes the functionality and usage of the SSRI Discord bot._

---

## 🚀 Features

- **Discord Bot**: Provides commands for managing championships, updating entry lists, reversing grids, and more.
- **SimGrid Integration**: Fetches championship and entry list data from SimGrid.
- **ACC Server Management**: Automates server configuration updates, including grid setups and event configurations.
- **Database Integration**: Reads and writes data to a MySQL database for persistent storage.
- **Role Management**: Automatically assigns roles to Discord users based on team or championship participation.
- **JSON File Handling**: Cleans and processes JSON files for ACC server configurations and results.

---

## 🔧 Functionality

- **Discord Commands**:
  - `/set-tracker-races`: Adds races from SimGrid to the tracker.
  - `/update-teams`: Updates team roles for a championship.
  - `/reset-grid`: Applies qualifying results to the race entry list.
  - `/reverse-topx-by-cid`: Reverses the top X positions of a championship grid.
  - `/reverse-championship`: Reverses the championship standings for the grid.
  - `/update-entrylist`: Updates the SimGrid entry list to an ACC server.
  - `/leagues`: Displays all championship IDs.
  - `/delete-endu-roles`: Deletes all "Endu - " roles.

- **Flask API Endpoints**:
  - `/add_premium_role`: Adds a premium role to a Discord user.
  - `/remove_premium_role`: Removes a premium role from a Discord user.
  - `/send_premium_warning`: Sends a warning about premium membership expiration.

- **Background Tasks**:
  - Monitors ACC server status and sends updates to Discord.

- **Role Management**:
  - Assigns roles to users based on team or championship participation.

## how-to-use (discord commands)

Below is a detailed explanation of all the Discord commands provided by the bot, including their required and optional arguments.

### `/set-tracker-races`

**Description**: Adds races from SimGrid to the tracker.

- **Arguments**:
  - `cid` (required): The championship ID from SimGrid.
  - `sid` (required): The SimGrid series ID.

**Example**:
    /set-tracker-races cid=27 sid=5599

---

### `/update-teams`

**Description**: Updates team roles for a championship. This command assigns Discord roles to users based on their team participation in a championship.

- **Arguments**:
  - `cid` (required): The championship ID from SimGrid.

**Example**:
    /update-teams cid=27

---

### `/reset-grid`

**Description**: Applies qualifying results to the race entry list. This command updates the ACC server entry list based on qualifying results.

- **Arguments**:
  - `cid` (required): The championship ID from SimGrid.
  - `start` (optional, default=1): The starting position for the grid.

**Example**:
    /reset-grid cid=27 start=1

---

### `/reverse-topx-by-cid`

**Description**: Reverses the top X positions of a championship grid. This is useful for reverse-grid races.

- **Arguments**:
  - `top` (required): The number of top positions to reverse.
  - `cid` (required): The championship ID from SimGrid.
  - `start` (optional, default=1): The starting position for the grid.

**Example**:
    /reverse-topx-by-cid top=10 cid=27 start=1

---

### `/reverse-championship`

**Description**: Reverses the championship standings for the grid. This command updates the ACC server entry list based on the reversed championship standings.

- **Arguments**:
  - `cid` (required): The championship ID from SimGrid.
  - `start` (optional, default=1): The starting position for the grid.

**Example**:
    /reverse-championship cid=27 start=1

---

### `/update-entrylist`

**Description**: Updates the SimGrid entry list to an ACC server. This command syncs the SimGrid entry list with the ACC server configuration.

- **Arguments**:
  - `cid` (required): The championship ID from SimGrid.

**Example**:
    /update-entrylist cid=27

---

### `/leagues`

**Description**: Displays all championship IDs. This command lists all active championships in the database.

- **Arguments**: None.

**Example**:
    /leagues

---

### `/delete-endu-roles`

**Description**: Deletes all "Endu - " roles from the Discord server. This is useful for cleaning up roles after an endurance championship.

- **Arguments**: None.

**Example**:
    /delete-endu-roles

---
