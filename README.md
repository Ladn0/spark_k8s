# Task Files Usage

This repository contains task files for managing and executing tasks efficiently.

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```

2. **Set up Devbox**
   - Install [Devbox](https://www.jetpack.io/devbox/) if not already installed.
   - Initialize the Devbox environment:
     ```bash
     devbox init
     devbox install
     ```
   - Enter the Devbox shell:
     ```bash
     devbox shell
     ```

## Task File Structure

- Each task is in its own file, e.g., `Taskfile.yml`.
- Tasks define actions such as building, testing, or deploying your project.

## Running Tasks

1. **Enter the Devbox shell**
   ```bash
   devbox shell
   ```
2. **Run a task**
   ```bash
   task <task-name>
   ```
   *(Replace `<task-name>` with the task defined in your `Taskfile.yml`.)*

