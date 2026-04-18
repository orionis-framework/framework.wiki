Si deseas utilizar **breakpoints** dentro del proyecto, debes crear el archivo:

```
.vscode/launch.json
```

## 📄 Configuración básica

Agrega la siguiente configuración:

```json
{
    "version": "1.0.0",
    "configurations": [
        {
            "name": "Debug Orionis Entry Point",
            "type": "debugpy",
            "request": "launch",
            "python": "${workspaceFolder}/.venv/Scripts/python.exe",
            "program": "${workspaceFolder}/reactor",
            "pythonArgs": ["-B"],
            "args": ["serve"],
            "cwd": "${workspaceFolder}",
            "console": "integratedTerminal",
            "justMyCode": false,
            "env": {
                "PATH": "${workspaceFolder}/.venv/Scripts;${env:PATH}",
                "VIRTUAL_ENV": "${workspaceFolder}/.venv"
            }
        }
    ]
}
```

## ⚙️ Personalización

* **`args`**: Define el comando que deseas ejecutar.

  ```json
  "args": ["serve"]
  ```

  * Si estás probando un **comando de consola**, reemplaza `"serve"` por el comando correspondiente.
  * Si estás ejecutando el **servidor web**, esta configuración ya es funcional por defecto.

## ⚠️ Notas importantes

* Asegúrate de que la ruta de Python apunte correctamente a tu entorno virtual:

  ```
  .venv/Scripts/python.exe
  ```

* Puedes agregar múltiples configuraciones dentro del array `"configurations"` según tus necesidades (por ejemplo, distintos comandos o entornos).

[launch.json](https://github.com/user-attachments/files/26839999/launch.json)