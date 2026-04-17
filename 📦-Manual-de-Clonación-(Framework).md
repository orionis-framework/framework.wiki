# 📦 Manual de Clonación (Framework)

Sigue estos pasos para configurar correctamente el entorno del framework:

## 1. Crear el fork
Realiza un **fork** del repositorio en tu cuenta de Git.

## 2. Clonar el proyecto
Clona el repositorio desde tu propio fork:

```bash
git clone <TU_REPOSITORIO>
cd <NOMBRE_DEL_PROYECTO>
````

## 3. Instalar Python

Asegúrate de tener instalado:
* **Python 3.14 o superior**
* Agregar Python al `PATH` durante la instalación

Ruta esperada:

```
C:\Python\Python314
```

## 4. Instalar `uv`

Orionis **no utiliza `pip`**, utiliza `uv`.

1. Abrir **PowerShell como administrador**
2. Seguir las instrucciones oficiales:

👉 [https://docs.astral.sh/uv/getting-started/installation/](https://docs.astral.sh/uv/getting-started/installation/)

## 5. Crear entorno virtual

Dentro del proyecto, ejecutar:

```bash
uv venv
```

Esto creará el entorno virtual en:

```
.venv
```

## 6. Activar el entorno virtual ⚠️

**Importante:** Debes activar el entorno virtual antes de continuar.

El comando para activarlo se muestra al ejecutar el paso anterior.

## 7. Instalar dependencias

```bash
uv sync
```

## 8. Ejecutar el proyecto

Puedes probar la instalación con:

```bash
python -B reactor list
```

## ✅ Notas finales

Asegúrense de tener todo listo para la próxima reunión.