# Conexión segura a MySQL desde Python y Jupyter Notebook

Prueba de concepto y guía rápida para conectar **Python / Jupyter Notebook** con una base de datos **MySQL** utilizando `pymysql`, proteger las credenciales mediante variables de entorno (`python-dotenv`) y volcar tablas o vistas directamente a **DataFrames de Pandas** para realizar análisis exploratorios rápidos en VS CODE.

Una variable de entorno te ayudan a separar información sensible de tu código, Este es un valor que una aplicación utiliza sin necesidad de escribirlo directamente en el código. Generalmente contraseñas, API KEYS, etc.

> **Nota:** El foco de este repositorio es la configuración segura de la conexión y el flujo de trabajo con Variables de Entorno. Si querés ver el esquema de la Base de Datos de ejemplo, podés consultar [el diagrama de la base de datos aquí](./barberia_db_diagram.png).

---

## 1. Requisitos previos

* **Python 3** instalado en el sistema.
* **MySQL Server** instalado localmente con la base de datos de prueba cargada.

### Encender el servicio de MySQL
En distribuciones Linux (como Linux Mint o Ubuntu), el servicio de MySQL puede estar detenido por defecto. Antes de ejecutar el notebook, asegurate de iniciarlo desde la terminal para evitar errores de conexión rechazada:

```bash
sudo systemctl start mysql
```

---

## 2. Instalación y configuración del entorno

### Paso 1: Crear y activar el entorno virtual
En la raíz del proyecto, creá un entorno virtual aislado y activalo:

```bash
# Crear el entorno virtual
python3 -m venv venv

# Activar en Linux / macOS
source venv/bin/activate

# Activar en Windows (PowerShell)
# \nombre_entorno\Scripts\Activate
```

> Seleccionar el Kernel de tu entorno. Debes asegurarte de que no estas trabajando con el python global del sistema.

### Paso 2: Instalar dependencias
Con el entorno virtual activo, instalá las librerías listadas en `requirements.txt`:

```bash
pip install -r requirements.txt
```

### Paso 3: Configurar las credenciales (`.env`)
El repositorio incluye una plantilla `.env.example`. Copiala para crear tu archivo privado `.env` en la raíz del proyecto:

```bash
cp .env.example .env
```

Abrí el archivo `.env` y reemplazá el valor por tu contraseña real de MySQL, **sin dejar espacios alrededor del signo igual (`=`)**:

```env
DB_PASSWORD=tu_contraseña_secreta_aqui
```

*(El archivo `.env` está incluido en el `.gitignore`, por lo que Git lo ignora automáticamente y tus credenciales nunca se suben al repositorio).*

---

## 3. Uso en Jupyter Notebook

Una vez configurado el entorno, importá las librerías, cargá las variables en memoria y pasá la variable de Python (sin comillas) al parámetro `password`:

```python
import os
from dotenv import load_dotenv
import pandas as pd
import pymysql

# 1) Carga las variables del archivo .env a la memoria del proceso
load_dotenv()

# 2) Rescata el valor y lo guarda en una variable de Python
db_pass = os.getenv("DB_PASSWORD")


def leer_tabla(sql, conexion):
    """Ejecuta una consulta SELECT y devuelve un DataFrame de Pandas."""
    return pd.read_sql(sql, conexion)


try:
    # 3) Establece la conexión usando la variable (sin comillas)
    conn = pymysql.connect(
        host="localhost",
        user="root",
        password=db_pass,  # Acá está el Detalle
        database="barberia_db",
        charset="utf8mb4",
    )
    print("✅ Conexión exitosa a la base de datos.\n")

    # Lectura de tablas o vistas a DataFrames
    df_clientes = leer_tabla("SELECT * FROM cliente;", conn)
    display(df_clientes.head())

except pymysql.Error as e:
    print(f"❌ Error en la base de datos MySQL: {e}")
except Exception as e:
    print(f"⚠️ Error inesperado: {e}")

finally:
    # Cierre seguro de la conexión (los datos ya quedaron en RAM)
    if "conn" in locals() and conn.open:
        conn.close()
        print("🔒 Conexión cerrada correctamente.")
```

---

## 4. ¿Cómo viaja tu contraseña paso a paso?

Para evitar errores comunes con las comillas al manejar variables de entorno, este es el recorrido exacto del dato:

1. **En el archivo `.env`:** Definís la pareja clave-valor (`DB_PASSWORD=mi_contrasenia`).
2. **`load_dotenv()`:** Lee el archivo `.env` y sube esa pareja a las variables de entorno en la memoria RAM del proceso actual.
3. **`db_pass = os.getenv("DB_PASSWORD")`:** La función `getenv` (*get environment*) busca la etiqueta `"DB_PASSWORD"` en memoria y copia su contenido dentro de la variable `db_pass`.
4. **`password=db_pass`:** Al pasarla **sin comillas**, Python envía el contenido guardado dentro de `db_pass`. Si se escribiera con comillas (`password="DB_PASSWORD"`), MySQL intentaría iniciar sesión usando literalmente la palabra `"DB_PASSWORD"` como clave y rechazaría el acceso.

---

## 5. Estructura del repositorio

```text
├── .env.example              # Plantilla de variable de entorno requerida
├── .gitignore                # Exclusión de .env, entorno virtual y archivos locales
├── README.md                 # Documentación del proyecto
├── barberia_db_diagram.png   # Diagrama entidad-relación de referencia
├── conn_barberia_db_mysql.ipynb      # Notebook con el ejemplo de conexión y consulta
└── requirements.txt          # Dependencias principales del proyecto
```

---

### ✅ Buenas prácticas 
- `charset="utf8mb4"` para tildes y emojis.
- `%s` (parametrizado) en lugar de concatenar SQL → **evita inyección**.
- `newline=""` al abrir CSV → evita líneas vacías en Windows.
- Cerrar siempre `cursor` y `connection`.
- Separar cada tabla en su propio DataFrame.

### ❌ Malas prácticas evitadas
- No usar `f"... VALUES('{x}')"` (inyección SQL).
- No dejar la conexión abierta tras importar.
- No usar `fetchall()` en tablas gigantes (usar `SSCursor`).
- No confundir `to_sql(if_exists='replace')` con actualizar: **borra** la tabla.