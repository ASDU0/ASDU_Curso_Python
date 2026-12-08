
# Cadenas de texto en Python

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tema-Strings-7C3AED?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Nivel-Básico-16A34A?style=for-the-badge"/>
</p>

## 1. ¿Qué es una cadena?

Una cadena de texto (`str`) es una secuencia de caracteres
que nos permite almacenar y manipular información textual.

Podemos utilizar comillas simples, dobles o triples.

```python
nombre = "Alex"
ciudad = 'Cusco'
mensaje = """Bienvenido
al curso de Python"""

print(nombre)
print(ciudad)
print(mensaje)
```

### Características

- Son ordenadas.
- Permiten caracteres repetidos.
- Podemos acceder a sus caracteres mediante índices.
- Son inmutables, es decir, no podemos modificar directamente sus caracteres.

---

## 2. Acceso a los caracteres

Cada carácter tiene una posición dentro de la cadena.
En Python, las posiciones comienzan desde cero.

| Índice positivo | 0 | 1 | 2 | 3 | 4 | 5 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Carácter | P | Y | T | H | O | N |
| Índice negativo | -6 | -5 | -4 | -3 | -2 | -1 |

```python
texto = "PYTHON"

print(texto[0])   # P
print(texto[2])   # T
print(texto[-1])  # N
print(texto[-2])  # O
```

---

## 3. Slicing (extraer fragmentos)

El slicing permite obtener una parte de una cadena.

```python
cadena[inicio:fin:paso]
```

La posición final no se incluye.

```python
texto = "Python"

print(texto[0:3])  # Pyt
print(texto[:4])   # Pyth
print(texto[2:])   # thon
print(texto[::2])  # Pto
print(texto[::-1]) # nohtyP
```

---

## 4. Operaciones básicas

### Concatenación

Permite unir dos o más cadenas.

```python
nombre = "Alex"
apellido = "Perez"

print(nombre + " " + apellido)
```

### Repetición

```python
texto = "Hola "

print(texto * 3)
# Hola Hola Hola
```

### Longitud

```python
texto = "Python"

print(len(texto))  # 6
```

### Buscar una palabra

```python
texto = "Estoy aprendiendo Python"

print("Python" in texto)  # True
print("Java" in texto)    # False
```

---

## 5. Métodos de cadenas

Los métodos son herramientas que Python nos proporciona
para trabajar con cadenas de texto.

| Método | Descripción | Ejemplo | Resultado |
|---|---|---|---|
| `upper()` | Convierte a mayúsculas | `"hola".upper()` | HOLA |
| `lower()` | Convierte a minúsculas | `"HOLA".lower()` | hola |
| `capitalize()` | Capitaliza el primer carácter | `"hola".capitalize()` | Hola |
| `title()` | Capitaliza las palabras | `"hola mundo".title()` | Hola Mundo |
| `strip()` | Elimina espacios de los extremos | `" hola ".strip()` | hola |
| `replace()` | Reemplaza texto | `"Hola".replace("H","S")` | Sola |
| `count()` | Cuenta coincidencias | `"banana".count("a")` | 3 |
| `find()` | Busca una posición | `"Python".find("t")` | 2 |
| `startswith()` | Verifica el inicio | `"Python".startswith("Py")` | True |
| `endswith()` | Verifica el final | `"foto.png".endswith(".png")` | True |

### Ejemplo práctico

```python
nombre = "   aLEX pEREZ   "

nombre = nombre.strip()
nombre = nombre.title()

print(nombre)
# Alex Perez
```

---

## 6. Separar y unir cadenas

### split()

Permite dividir una cadena y obtener una lista.

```python
texto = "Python Java C++"

lenguajes = texto.split()

print(lenguajes)
# ['Python', 'Java', 'C++']
```

También podemos utilizar un separador específico.

```python
datos = "Alex,21,Cusco"

print(datos.split(","))
# ['Alex', '21', 'Cusco']
```

### join()

Permite unir varias cadenas utilizando un separador.

```python
lenguajes = ["Python", "Java", "C++"]

texto = " - ".join(lenguajes)

print(texto)
# Python - Java - C++
```

```mermaid
flowchart LR
    A["Cadena de texto"] -->|split| B["Lista"]
    B -->|join| C["Nueva cadena"]

    style A fill:#2563EB,color:#fff
    style B fill:#7C3AED,color:#fff
    style C fill:#16A34A,color:#fff
```

---

## 7. Validación de cadenas

Estos métodos nos permiten comprobar el contenido de una cadena.

| Método | Descripción |
|---|---|
| `isalpha()` | Verifica si contiene solo letras. |
| `isdigit()` | Verifica si contiene solo dígitos. |
| `isalnum()` | Verifica si contiene letras o números. |
| `isspace()` | Verifica si contiene solo espacios en blanco. |
| `isupper()` | Verifica si está en mayúsculas. |
| `islower()` | Verifica si está en minúsculas. |

```python
print("Python".isalpha())    # True
print("12345".isdigit())     # True
print("Python123".isalnum()) # True
print("Hola123".isalpha())   # False
```

---

## 8. Recorrer una cadena

Podemos utilizar un ciclo `for` para recorrer cada carácter.

```python
texto = "Python"

for caracter in texto:
    print(caracter)
```

### Ejemplo: contar vocales

```python
texto = "Programacion"
contador = 0

for caracter in texto.lower():
    if caracter in "aeiou":
        contador += 1

print("Cantidad de vocales:", contador)
```

---

## 9. Formateo de cadenas (F-Strings)

Las F-Strings permiten insertar variables dentro de un texto
de manera sencilla.

```python
nombre = "Alex"
edad = 21

print(f"Mi nombre es {nombre} y tengo {edad} años")
```

También podemos realizar operaciones.

```python
precio = 15.50
cantidad = 3

print(f"Total: S/ {precio * cantidad:.2f}")
```

**Resultado:** `Total: S/ 46.50`

---

## 10. Inmutabilidad

No podemos modificar directamente un carácter de una cadena.

```python
texto = "Hola"

# Incorrecto
# texto[0] = "S"

# Correcto
texto = texto.replace("H", "S")

print(texto)  # Sola
```

Los métodos de transformación generan una nueva cadena,
por lo que debemos guardar el resultado.

```python
texto = "python"

texto = texto.upper()

print(texto)  # PYTHON
```

---

## 11. Ejemplo aplicado al Web Scraping

Cuando extraemos información de una página web, muchas veces
necesitamos limpiar y transformar los datos obtenidos.

```python
producto = "   Laptop Lenovo   "
precio = "S/ 2,500.90"

producto = producto.strip()
precio = precio.replace("S/", "")
precio = precio.replace(",", "")
precio = float(precio.strip())

print(producto)
print(precio)
```

**Resultado:**

```text
Laptop Lenovo
2500.9
```

```mermaid
flowchart LR
    A["S/ 2,500.90"] --> B["2500.90"]
    B --> C["2500.9 - float"]

    style A fill:#DC2626,color:#fff
    style B fill:#D97706,color:#fff
    style C fill:#16A34A,color:#fff
```

---

## 12. Ejercicios prácticos

### Nivel básico

- [ ] Solicitar un nombre y mostrarlo en mayúsculas.
- [ ] Mostrar el primer y último carácter de una palabra.
- [ ] Contar la cantidad de caracteres de una cadena.
- [ ] Invertir una palabra utilizando slicing.

### Nivel intermedio

- [ ] Contar las vocales de una oración.
- [ ] Contar cuántas palabras contiene una oración.
- [ ] Verificar si una palabra es un palíndromo.
- [ ] Contar cuántas veces aparece cada carácter utilizando diccionarios.

### Reto práctico

Solicitar el nombre y apellido de una persona y generar
automáticamente su nombre de usuario.

**Entrada:**

```text
Nombre: Alex
Apellido: Perez
```

**Salida esperada:**

```text
Usuario: alex.perez
```

<details>
<summary>Ver solución</summary>

```python
nombre = input("Nombre: ")
apellido = input("Apellido: ")

usuario = nombre.strip().lower() + "." + apellido.strip().lower()

print(f"Usuario: {usuario}")
```

</details>

---

## Referencias

- [Documentación oficial de Python](https://docs.python.org/es/3/library/stdtypes.html#text-sequence-type-str)
- [Métodos de cadenas](https://docs.python.org/es/3/library/stdtypes.html#string-methods)

---

<p align="center">
  <img src="https://img.shields.io/badge/Teoría-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/Ejemplos-7C3AED?style=flat-square"/>
  <img src="https://img.shields.io/badge/Práctica-16A34A?style=flat-square"/>
</p>
