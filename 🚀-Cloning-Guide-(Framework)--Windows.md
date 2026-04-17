Follow these steps to properly set up the framework environment:

## 1. Create a fork
Create a **fork** of the repository in your Git account.

## 2. Clone the project
Clone the repository from your fork:

```bash
git clone <YOUR_REPOSITORY>
cd <PROJECT_NAME>
````

## 3. Install Python

Make sure you have installed:

* **Python 3.14 or higher**
* Add Python to the `PATH` during installation

Expected path:

```
C:\Python\Python314
```

## 4. Install `uv`

Orionis **does not use `pip`**, it uses `uv`.

1. Open **PowerShell as Administrator**
2. Follow the official instructions:

👉 [https://docs.astral.sh/uv/getting-started/installation/](https://docs.astral.sh/uv/getting-started/installation/)

## 5. Create virtual environment

Inside the project, run:

```bash
uv venv
```

This will create the virtual environment in:

```
.venv
```

## 6. Activate the virtual environment ⚠️

**Important:** You must activate the virtual environment before continuing.

The command to activate it is shown after running the previous step.

## 7. Install dependencies

```bash
uv sync
```

## 8. Run the project

You can verify the setup with:

```bash
python -B reactor list
```

## ✅ Final notes

Make sure everything is ready for the next meeting.