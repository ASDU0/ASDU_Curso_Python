
# PYTHON | DICCIONARIOS (DICTIONARIES)

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data_Structures-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Topic-Dictionaries-FFD43B?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Level-Beginner_to_Advanced-16A34A?style=for-the-badge" />
</p>

<p align="center">
  <b>Guía completa para comprender y dominar los diccionarios en Python.</b>
</p>

---

# ÍNDICE

1. [¿Qué es un diccionario?](#1-qué-es-un-diccionario)
2. [Características](#2-características)
3. [Crear diccionarios](#3-crear-diccionarios)
4. [Acceder a los elementos](#4-acceder-a-los-elementos)
5. [Agregar elementos](#5-agregar-elementos)
6. [Modificar elementos](#6-modificar-elementos)
7. [Eliminar elementos](#7-eliminar-elementos)
8. [Recorrer diccionarios](#8-recorrer-diccionarios)
9. [Métodos de los diccionarios](#9-métodos-de-los-diccionarios)
10. [Operaciones con diccionarios](#10-operaciones-con-diccionarios)
11. [Diccionarios anidados](#11-diccionarios-anidados)
12. [Comprensión de diccionarios](#12-comprensión-de-diccionarios)
13. [Desempaquetado y combinación](#13-desempaquetado-y-combinación)
14. [Funciones con diccionarios](#14-funciones-con-diccionarios)
15. [Errores comunes](#15-errores-comunes)
16. [Ejercicios prácticos](#16-ejercicios-prácticos)
17. [Proyecto práctico](#17-proyecto-práctico)

---

# 1. ¿Qué es un diccionario?

Un **diccionario (`dict`)** es una estructura de datos incorporada en Python que permite almacenar información mediante pares de clave-valor (*key-value*).

Cada elemento de un diccionario está compuesto por:

- **Clave (Key):** identifica un elemento.
- **Valor (Value):** contiene la información asociada a la clave.

### Ejemplo

```python
persona = {
    "nombre": "Alex",
    "edad": 21,
    "ciudad": "Cusco"
}

print(persona)
```

**Resultado:**

```text
{'nombre': 'Alex', 'edad': 21, 'ciudad': 'Cusco'}
```

### Representación visual

```mermaid
flowchart TD
    A["Diccionario: persona"] --> B["nombre"]
    A --> C["edad"]
    A --> D["ciudad"]
    B --> E["Alex"]
    C --> F["21"]
    D --> G["Cusco"]
```

Cada clave permite recuperar directamente su valor asociado.

---

# 2. Características

Los diccionarios presentan las siguientes características:

| Característica | Descripción |
|---|---|
| Mutables | Se pueden modificar después de crearlos. |
| Ordenados | Conservan el orden de inserción desde Python 3.7. |
| Claves únicas | No pueden existir claves duplicadas. |
| Claves hashables | Las claves deben ser de tipos hashables. |
| Valores heterogéneos | Pueden almacenar diferentes tipos de datos. |
| Acceso por clave | Los elementos se consultan mediante sus claves. |
| Anidamiento | Pueden contener otros diccionarios. |

### Ejemplo de valores heterogéneos

```python
estudiante = {
    "nombre": "Enmanuel",
    "edad": 20,
    "activo": True,
    "notas": [15, 18, 17],
    "direccion": None
}

print(estudiante)
```

### Claves únicas

Si una clave se repite, el último valor asignado prevalece:

```python
datos = {
    "nombre": "Alex",
    "edad": 20,
    "edad": 25
}

print(datos["edad"])
```

**Resultado:**

```text
25
```

---

# 3. Crear diccionarios

Existen diferentes maneras de crear diccionarios en Python.

## 3.1. Utilizando llaves `{}`

```python
persona = {
    "nombre": "Carlos",
    "edad": 22
}
```

## 3.2. Diccionario vacío

```python
diccionario = {}

print(diccionario)
```

También podemos utilizar `dict()`:

```python
diccionario = dict()
```

## 3.3. Utilizando `dict()`

```python
persona = dict(
    nombre="Brayan",
    edad=21,
    ciudad="Cusco"
)

print(persona)
```

**Resultado:**

```text
{'nombre': 'Brayan', 'edad': 21, 'ciudad': 'Cusco'}
```

## 3.4. Desde una lista de tuplas

```python
datos = [
    ("nombre", "Aracely"),
    ("edad", 20),
    ("carrera", "Informática")
]

persona = dict(datos)

print(persona)
```

## 3.5. Utilizando `fromkeys()`

Permite crear un diccionario a partir de una colección de claves.

```python
claves = ["nombre", "edad", "ciudad"]

persona = dict.fromkeys(claves, None)

print(persona)
```

**Resultado:**

```text
{
    'nombre': None,
    'edad': None,
    'ciudad': None
}
```

---

# 4. Acceder a los elementos

Podemos obtener los valores utilizando las claves.

## 4.1. Acceso mediante corchetes `[]`

```python
persona = {
    "nombre": "Hugo",
    "edad": 23
}

print(persona["nombre"])
print(persona["edad"])
```

**Resultado:**

```text
Hugo
23
```

**Importante:** Si la clave no existe, Python genera un `KeyError`.

```python
print(persona["telefono"])
```

## 4.2. Utilizando `get()`

El método `get()` permite consultar una clave sin generar un error cuando esta no existe.

```python
persona = {
    "nombre": "Milagros",
    "edad": 21
}

print(persona.get("nombre"))
print(persona.get("telefono"))
```

**Resultado:**

```text
Milagros
None
```

También podemos establecer un valor predeterminado:

```python
print(persona.get("telefono", "No registrado"))
```

**Resultado:**

```text
No registrado
```

### Diferencia entre `[]` y `get()`

| Operación | Clave existente | Clave inexistente |
|---|---|---|
| `diccionario["clave"]` | Retorna el valor | Genera `KeyError` |
| `diccionario.get("clave")` | Retorna el valor | Retorna `None` |
| `diccionario.get("clave", 0)` | Retorna el valor | Retorna `0` |

---

# 5. Agregar elementos

Para agregar elementos, simplemente asignamos un valor a una nueva clave.

```python
persona = {
    "nombre": "Alex",
    "edad": 21
}

persona["ciudad"] = "Cusco"
persona["profesion"] = "Programador"

print(persona)
```

**Resultado:**

```text
{
    'nombre': 'Alex',
    'edad': 21,
    'ciudad': 'Cusco',
    'profesion': 'Programador'
}
```

## 5.1. Utilizando `update()`

Permite agregar varios elementos simultáneamente.

```python
persona = {
    "nombre": "Alex"
}

persona.update({
    "edad": 21,
    "ciudad": "Cusco",
    "carrera": "Informática"
})

print(persona)
```

## 5.2. Utilizando `setdefault()`

Agrega una clave únicamente si todavía no existe.

```python
persona = {
    "nombre": "Alex"
}

persona.setdefault("edad", 21)

print(persona)
```

Si la clave ya existe, conserva su valor:

```python
persona.setdefault("nombre", "Carlos")

print(persona["nombre"])
```

**Resultado:**

```text
Alex
```

---

# 6. Modificar elementos

Podemos modificar un valor asignando uno nuevo a una clave existente.

```python
estudiante = {
    "nombre": "Brayan",
    "edad": 20,
    "nota": 14
}

estudiante["edad"] = 21
estudiante["nota"] = 18

print(estudiante)
```

**Resultado:**

```text
{'nombre': 'Brayan', 'edad': 21, 'nota': 18}
```

También podemos utilizar `update()`:

```python
estudiante.update({
    "edad": 22,
    "nota": 19
})
```

---

# 7. Eliminar elementos

Python proporciona diferentes métodos para eliminar elementos de un diccionario.

## 7.1. `pop()`

Elimina una clave específica y retorna su valor.

```python
persona = {
    "nombre": "Carlos",
    "edad": 22,
    "ciudad": "Cusco"
}

edad = persona.pop("edad")

print(edad)
print(persona)
```

## 7.2. `popitem()`

Elimina y retorna el último par clave-valor insertado.

```python
persona = {
    "nombre": "Alex",
    "edad": 21,
    "ciudad": "Cusco"
}

elemento = persona.popitem()

print(elemento)
print(persona)
```

## 7.3. `del`

Elimina una clave específica.

```python
persona = {
    "nombre": "Alex",
    "edad": 21
}

del persona["edad"]

print(persona)
```

También podemos eliminar todo el diccionario:

```python
del persona
```

## 7.4. `clear()`

Elimina todos los elementos, pero conserva el diccionario.

```python
persona = {
    "nombre": "Alex",
    "edad": 21
}

persona.clear()

print(persona)
```

**Resultado:**

```text
{}
```

### Comparación

| Método | Funcionalidad |
|---|---|
| `pop(key)` | Elimina una clave específica. |
| `popitem()` | Elimina el último elemento insertado. |
| `del` | Elimina una clave o la variable. |
| `clear()` | Vacía completamente el diccionario. |

---

# 8. Recorrer diccionarios

Podemos utilizar ciclos `for` para recorrer los elementos de un diccionario.

## 8.1. Recorrer las claves

```python
persona = {
    "nombre": "Alex",
    "edad": 21,
    "ciudad": "Cusco"
}

for clave in persona:
    print(clave)
```

También podemos utilizar `keys()`:

```python
for clave in persona.keys():
    print(clave)
```

## 8.2. Recorrer los valores

```python
for valor in persona.values():
    print(valor)
```

## 8.3. Recorrer claves y valores

Utilizamos `items()` para obtener ambos elementos.

```python
for clave, valor in persona.items():
    print(f"{clave}: {valor}")
```

**Resultado:**

```text
nombre: Alex
edad: 21
ciudad: Cusco
```

## 8.4. Recorrer con `enumerate()`

Permite obtener un índice durante la iteración.

```python
for indice, (clave, valor) in enumerate(persona.items()):
    print(indice, clave, valor)
```

**Resultado:**

```text
0 nombre Alex
1 edad 21
2 ciudad Cusco
```

---

# 9. Métodos de los diccionarios

Python dispone de métodos integrados para manipular diccionarios.

| Método | Descripción |
|---|---|
| `clear()` | Elimina todos los elementos. |
| `copy()` | Crea una copia superficial. |
| `fromkeys()` | Crea un diccionario desde varias claves. |
| `get()` | Obtiene el valor de una clave. |
| `items()` | Retorna pares clave-valor. |
| `keys()` | Retorna las claves. |
| `pop()` | Elimina una clave y retorna su valor. |
| `popitem()` | Elimina y retorna el último par. |
| `setdefault()` | Obtiene una clave o la crea. |
| `update()` | Agrega o actualiza elementos. |
| `values()` | Retorna los valores. |

## Ejemplos de métodos

### keys()

```python
persona = {"nombre": "Alex", "edad": 21}

print(persona.keys())
```

### values()

```python
print(persona.values())
```

### items()

```python
print(persona.items())
```

### copy()

```python
original = {
    "nombre": "Alex",
    "edad": 21
}

copia = original.copy()

copia["edad"] = 25

print(original)
print(copia)
```

**Resultado:**

```text
{'nombre': 'Alex', 'edad': 21}
{'nombre': 'Alex', 'edad': 25}
```

**Nota:** `copy()` realiza una copia superficial (*shallow copy*). Si existen estructuras mutables anidadas, estas pueden seguir compartiéndose entre ambos diccionarios.

---

# 10. Operaciones con diccionarios

## 10.1. Verificar si existe una clave

Utilizamos el operador `in`.

```python
persona = {
    "nombre": "Alex",
    "edad": 21
}

print("nombre" in persona)
print("telefono" in persona)
```

**Resultado:**

```text
True
False
```

También podemos utilizar `not in`:

```python
if "telefono" not in persona:
    print("El teléfono no está registrado")
```

## 10.2. Obtener la cantidad de elementos

```python
persona = {
    "nombre": "Alex",
    "edad": 21,
    "ciudad": "Cusco"
}

print(len(persona))
```

**Resultado:** `3`

## 10.3. Comparar diccionarios

```python
persona1 = {
    "nombre": "Alex",
    "edad": 21
}

persona2 = {
    "nombre": "Alex",
    "edad": 21
}

print(persona1 == persona2)
```

**Resultado:** `True`

La igualdad compara las claves y sus valores asociados, independientemente del orden de inserción.

## 10.4. Combinar diccionarios

```python
datos1 = {
    "nombre": "Alex",
    "edad": 21
}

datos2 = {
    "ciudad": "Cusco",
    "carrera": "Informática"
}

resultado = datos1 | datos2

print(resultado)
```

El operador `|` está disponible desde Python 3.9.

También podemos utilizar:

```python
resultado = {**datos1, **datos2}
```

O:

```python
datos1.update(datos2)
```

Si existen claves repetidas, los valores del diccionario de la derecha prevalecen en `|` y en el desempaquetado.

---

# 11. Diccionarios anidados

Un diccionario anidado es aquel que contiene otros diccionarios como valores.

Esta estructura permite representar información jerárquica.

## 11.1. Ejemplo básico

```python
estudiante = {
    "nombre": "Alex",
    "datos": {
        "edad": 21,
        "ciudad": "Cusco"
    }
}

print(estudiante["datos"]["edad"])
```

**Resultado:** `21`

## 11.2. Ejemplo con múltiples estudiantes

```python
estudiantes = {
    "E001": {
        "nombre": "Alex",
        "edad": 21,
        "nota": 18
    },
    "E002": {
        "nombre": "Brayan",
        "edad": 20,
        "nota": 16
    },
    "E003": {
        "nombre": "Carlos",
        "edad": 22,
        "nota": 19
    }
}

print(estudiantes["E001"]["nombre"])
print(estudiantes["E002"]["nota"])
```

## 11.3. Recorrer diccionarios anidados

```python
for codigo, estudiante in estudiantes.items():

    print(f"Código: {codigo}")
    print(f"Nombre: {estudiante['nombre']}")
    print(f"Edad: {estudiante['edad']}")
    print(f"Nota: {estudiante['nota']}")
    print("----------------------")
```

## 11.4. Modificar un diccionario anidado

```python
estudiantes["E001"]["nota"] = 20

estudiantes["E002"]["ciudad"] = "Cusco"

print(estudiantes)
```

### Representación visual

```mermaid
flowchart TD
    A["estudiantes"] --> B["E001"]
    A --> C["E002"]
    A --> D["E003"]
    B --> E["nombre: Alex"]
    B --> F["edad: 21"]
    B --> G["nota: 18"]
    C --> H["nombre: Brayan"]
    C --> I["edad: 20"]
    C --> J["nota: 16"]
```

---

# 12. Comprensión de diccionarios

La comprensión de diccionarios (*Dictionary Comprehension*) permite construir diccionarios utilizando una sintaxis compacta.

### Sintaxis

```python
nuevo_diccionario = {
    clave: valor
    for elemento in iterable
}
```

## 12.1. Crear un diccionario a partir de una lista

```python
numeros = [1, 2, 3, 4, 5]

cuadrados = {
    numero: numero ** 2
    for numero in numeros
}

print(cuadrados)
```

**Resultado:**

```text
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

## 12.2. Utilizar condiciones

```python
numeros = [1, 2, 3, 4, 5, 6, 7, 8]

pares = {
    numero: numero ** 2
    for numero in numeros
    if numero % 2 == 0
}

print(pares)
```

**Resultado:**

```text
{2: 4, 4: 16, 6: 36, 8: 64}
```

## 12.3. Transformar valores

```python
precios = {
    "laptop": 3000,
    "mouse": 50,
    "teclado": 100
}

precios_actualizados = {
    producto: precio * 1.18
    for producto, precio in precios.items()
}

print(precios_actualizados)
```

## 12.4. Intercambiar claves y valores

```python
original = {
    "a": 1,
    "b": 2,
    "c": 3
}

invertido = {
    valor: clave
    for clave, valor in original.items()
}

print(invertido)
```

**Resultado:**

```text
{1: 'a', 2: 'b', 3: 'c'}
```

---

# 13. Desempaquetado y combinación

## 13.1. Desempaquetar diccionarios con `**`

```python
persona = {
    "nombre": "Alex",
    "edad": 21
}

print("Nombre: {nombre}, Edad: {edad}".format(**persona))
```

## 13.2. Operador `**` en funciones

```python
def mostrar_persona(nombre, edad, ciudad):
    print(nombre)
    print(edad)
    print(ciudad)

datos = {
    "nombre": "Alex",
    "edad": 21,
    "ciudad": "Cusco"
}

mostrar_persona(**datos)
```

## 13.3. Argumentos variables con `**kwargs`

Permite recibir una cantidad variable de argumentos nombrados.

```python
def mostrar_datos(**kwargs):

    for clave, valor in kwargs.items():
        print(f"{clave}: {valor}")

mostrar_datos(
    nombre="Alex",
    edad=21,
    carrera="Informática"
)
```

**Resultado:**

```text
nombre: Alex
edad: 21
carrera: Informática
```

---

# 14. Funciones con diccionarios

Podemos crear funciones que reciban, procesen y retornen diccionarios.

## Ejemplo 1: Calcular promedio de notas

```python
def calcular_promedio(notas):

    suma = sum(notas.values())

    cantidad = len(notas)

    return suma / cantidad if cantidad else 0


estudiante = {
    "matematica": 18,
    "programacion": 20,
    "estadistica": 16
}

promedio = calcular_promedio(estudiante)

print(f"Promedio: {promedio}")
```

## Ejemplo 2: Buscar un estudiante

```python
def buscar_estudiante(estudiantes, codigo):

    return estudiantes.get(codigo, "No encontrado")


estudiantes = {
    "E001": "Alex",
    "E002": "Brayan",
    "E003": "Carlos"
}

print(buscar_estudiante(estudiantes, "E002"))
```

## Ejemplo 3: Contar frecuencias

```python
def contar_frecuencias(lista):

    frecuencias = {}

    for elemento in lista:

        frecuencias[elemento] = (
            frecuencias.get(elemento, 0) + 1
        )

    return frecuencias


numeros = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4]

print(contar_frecuencias(numeros))
```

**Resultado:**

```text
{1: 1, 2: 2, 3: 3, 4: 4}
```

---

# 15. Errores comunes

| Error | Causa | Solución |
|---|---|---|
| `KeyError` | Acceder a una clave inexistente. | Utilizar `get()`. |
| `TypeError` | Utilizar una clave no hashable. | Utilizar claves hashables. |
| Claves duplicadas | Repetir una clave. | Recordar que prevalece el último valor. |
| `AttributeError` | Intentar utilizar métodos de dict en otro tipo. | Verificar el tipo de dato. |
| `RuntimeError` | Modificar el tamaño durante una iteración. | Iterar sobre una copia de las claves o elementos. |

## Ejemplo de error KeyError

```python
persona = {
    "nombre": "Alex"
}

# Genera KeyError
print(persona["edad"])
```

Solución:

```python
print(persona.get("edad", "No registrado"))
```

## Ejemplo de claves no válidas

```python
# Error: una lista no puede ser clave
diccionario = {
    [1, 2, 3]: "valor"
}
```

Solución:

```python
diccionario = {
    (1, 2, 3): "valor"
}
```

Las tuplas solo son válidas como claves si todos sus elementos también son hashables.

---

# 16. Ejercicios prácticos

Los siguientes ejercicios permiten reforzar los conceptos aprendidos.

## Nivel básico

- [ ] **Ejercicio 1:** Crear un diccionario que almacene los datos personales de una persona.
- [ ] **Ejercicio 2:** Mostrar el nombre y la edad utilizando las claves.
- [ ] **Ejercicio 3:** Agregar una nueva clave llamada `profesion`.
- [ ] **Ejercicio 4:** Modificar la edad de una persona.
- [ ] **Ejercicio 5:** Eliminar una clave utilizando `pop()`.

## Nivel intermedio

- [ ] **Ejercicio 6:** Crear un diccionario con cinco estudiantes y sus respectivas notas.
- [ ] **Ejercicio 7:** Recorrer un diccionario e imprimir todas sus claves y valores.
- [ ] **Ejercicio 8:** Encontrar el estudiante con la nota más alta.
- [ ] **Ejercicio 9:** Contar cuántas veces aparece cada palabra en una oración.
- [ ] **Ejercicio 10:** Combinar dos diccionarios sin modificar los originales.

## Nivel avanzado

- [ ] **Ejercicio 11:** Crear un sistema de inventario utilizando diccionarios anidados.
- [ ] **Ejercicio 12:** Implementar un sistema de búsqueda de estudiantes por código.
- [ ] **Ejercicio 13:** Utilizar Dictionary Comprehension para filtrar estudiantes aprobados.
- [ ] **Ejercicio 14:** Crear una función que ordene un diccionario según sus valores.
- [ ] **Ejercicio 15:** Implementar un sistema de registro de productos con operaciones CRUD.

---

# 17. Proyecto práctico: Sistema de gestión de estudiantes

Desarrollar un pequeño sistema que permita registrar, consultar, actualizar y eliminar estudiantes.

### Funcionalidades

1. Registrar estudiantes.
2. Consultar estudiantes.
3. Actualizar calificaciones.
4. Eliminar estudiantes.
5. Mostrar el promedio general.
6. Identificar al estudiante con mejor rendimiento.

### Código de referencia

```python
estudiantes = {}

def registrar():

    codigo = input("Código: ")

    if codigo in estudiantes:
        print("El estudiante ya existe")
        return

    nombre = input("Nombre: ")
    nota = float(input("Nota: "))

    estudiantes[codigo] = {
        "nombre": nombre,
        "nota": nota
    }

    print("Estudiante registrado")


def consultar():

    codigo = input("Código: ")

    estudiante = estudiantes.get(codigo)

    if estudiante:
        print(estudiante)
    else:
        print("Estudiante no encontrado")


def actualizar():

    codigo = input("Código: ")

    if codigo in estudiantes:
        nota = float(input("Nueva nota: "))
        estudiantes[codigo]["nota"] = nota
        print("Nota actualizada")
    else:
        print("Estudiante no encontrado")


def eliminar():

    codigo = input("Código: ")

    if estudiantes.pop(codigo, None) is not None:
        print("Estudiante eliminado")
    else:
        print("Estudiante no encontrado")


def listar():

    for codigo, estudiante in estudiantes.items():
        print(
            codigo,
            estudiante["nombre"],
            estudiante["nota"]
        )


while True:

    print("\n===== SISTEMA DE ESTUDIANTES =====")
    print("1. Registrar")
    print("2. Consultar")
    print("3. Actualizar")
    print("4. Eliminar")
    print("5. Listar")
    print("6. Salir")

    opcion = input("Seleccione una opción: ")

    if opcion == "1":
        registrar()

    elif opcion == "2":
        consultar()

    elif opcion == "3":
        actualizar()

    elif opcion == "4":
        eliminar()

    elif opcion == "5":
        listar()

    elif opcion == "6":
        break

    else:
        print("Opción no válida")
```

---

# RESUMEN FINAL

| Concepto | Sintaxis |
|---|---|
| Crear | `d = {}` |
| Acceder | `d["clave"]` |
| Consultar seguro | `d.get("clave")` |
| Agregar | `d["nueva"] = valor` |
| Modificar | `d["clave"] = nuevo_valor` |
| Eliminar | `d.pop("clave")` |
| Recorrer claves | `d.keys()` |
| Recorrer valores | `d.values()` |
| Recorrer elementos | `d.items()` |
| Cantidad | `len(d)` |
| Verificar clave | `"clave" in d` |
| Copiar | `d.copy()` |
| Combinar | `d1.update(d2)` |
| Vaciar | `d.clear()` |

## CONCLUSIÓN

Los diccionarios son una de las estructuras de datos más importantes de Python. Permiten organizar información mediante claves y valores, facilitando la búsqueda, modificación, eliminación y procesamiento de datos.

Su dominio es fundamental para trabajar con:

- Desarrollo web y APIs.
- Bases de datos y procesamiento de información.
- Archivos JSON.
- Automatización de tareas.
- Inteligencia artificial y análisis de datos.
- Sistemas de gestión de información.

---

<p align="center">
  <b>PYTHON DICTIONARIES | STUDY GUIDE</b>
  <br/>
  Aprende · Practica · Domina
</p>
