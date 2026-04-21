# 📘 Java — Apuntes de Introducción

> **Curso:** Paradigmas de Programación  
> **Tema:** Introducción a Java  

---

## 1. ¿Qué es Java?

Java es un **lenguaje de programación orientado a objetos** creado en **1991** por ingenieros de Sun Microsystems (James Gosling, Patrick Naughton, Mike Sheridan).

### Objetivo principal
Ser un lenguaje **"nexo universal"** que conecte usuarios con información sin importar dónde esté: computadora local, servidor web, base de datos, etc.

### Características clave

| Característica | Descripción |
|----------------|-------------|
| **Orientado a objetos** | Todo se organiza en objetos que interactúan entre sí |
| **Independiente de plataforma** | El mismo código corre en Windows, Mac y Linux |
| **Simple** | Curva de aprendizaje rápida |
| **Seguro** | Tiene barreras de seguridad integradas en el lenguaje |
| **Multihilo** | Soporta múltiples hilos de ejecución a la vez |
| **Distribuido** | Permite conexiones de red, sockets, servidores remotos |

---

## 2. Historia resumida

```
1991 → Nace como proyecto para electrodomésticos inteligentes ("Proyecto Verde")
1992 → Prototipo Star7 (*7) — primer dispositivo con Java
1995 → Java se introduce para computadoras e internet
1997 → Java 1.1 con mejoras importantes
1998 → Java 2 (versión 1.2) con soporte completo para red, BD, componentes
```

> 💡 Java **no fue creado originalmente para internet**, pero se adaptó perfectamente a él.

---

## 3. Estructura mínima de un programa

Todo programa Java necesita **mínimo una clase** con el **método `main`**:

```java
public class MiPrograma {
    public static void main(String[] args) {
        System.out.println("Hola Mundo");
    }
}
```

### Comparación con C++

| C++ | Java |
|-----|------|
| `#include <iostream>` | Se usa `import` (no siempre necesario) |
| Archivo `.h` + `.cpp` | Todo en un solo archivo `.java` |
| `cout << "Hola";` | `System.out.println("Hola");` |
| `int main()` | `public static void main(String[] args)` |
| Tienes que liberar memoria (`delete`) | Java libera memoria automáticamente |

---

## 4. Reglas básicas del lenguaje

### ✅ Regla 1 — Punto y coma obligatorio
Toda instrucción termina con `;`

```java
int edad = 20;
System.out.println("Hola");
```

### ✅ Regla 2 — Nombres de variables
- Deben empezar con **letra**, no con número ni carácter especial
- Pueden contener números **después** de la primera letra

```java
int edad = 20;        // ✅ correcto
int edad1 = 20;       // ✅ correcto
int _altura = 180;    // ✅ correcto
int 1edad = 20;       // ❌ error — empieza con número
int mi-variable = 5;  // ❌ error — contiene guion
```

### ✅ Regla 3 — Nombres de clases con mayúscula
```java
public class MiClase { }    // ✅ correcto — PascalCase
public class miclase { }    // ❌ mala práctica
```

### ✅ Regla 4 — El archivo debe llamarse igual que la clase
```
MiClase.java  →  public class MiClase { }
```

---

## 5. Tipos de datos

Java tiene **dos categorías** de tipos de datos:

### 5.1 Tipos Primitivos
Son los más básicos. **No son objetos**, no necesitan `new` para crearse.

| Tipo | Tamaño | Ejemplo | Uso |
|------|--------|---------|-----|
| `int` | 32 bits | `int x = 5;` | Números enteros |
| `long` | 64 bits | `long x = 100000L;` | Enteros muy grandes |
| `double` | 64 bits | `double x = 3.14;` | Decimales (más preciso) |
| `float` | 32 bits | `float x = 3.14f;` | Decimales (menos preciso) |
| `boolean` | 1 bit | `boolean b = true;` | Verdadero / Falso |
| `char` | 16 bits | `char c = 'A';` | Un solo carácter |
| `byte` | 8 bits | `byte b = 100;` | Entero pequeño |
| `short` | 16 bits | `short s = 200;` | Entero mediano |

```java
// Ejemplos de declaración
int edad = 25;
double precio = 19.99;
boolean estaActivo = true;
char inicial = 'J';
```

### 5.2 Tipos de Objeto (Reference Types)
Son más complejos, **tienen métodos** y necesitan ser instanciados.

```java
// String — cadena de texto
String nombre = "Juan";
String saludo = new String("Hola");

// Arreglos
int[] numeros = {1, 2, 3, 4, 5};
String[] dias = new String[7];
```

> 💡 La diferencia clave: los tipos primitivos guardan el **valor directamente**,
> los tipos objeto guardan una **referencia** (dirección en memoria) al objeto.

---

## 6. Declarar e inicializar variables

```java
// Forma 1: declarar y luego asignar
int edad;
edad = 20;

// Forma 2: declarar y asignar en una línea (más común)
int edad = 20;

// Forma 3: declarar varias del mismo tipo
int x = 1, y = 2, z = 3;
```

---

## 7. Imprimir en consola

```java
// Imprime y salta de línea
System.out.println("Hola Mundo");

// Imprime SIN saltar de línea
System.out.print("Hola ");
System.out.print("Mundo");  // resultado: Hola Mundo

// Imprime con formato (como printf en C++)
System.out.printf("Mi nombre es %s y tengo %d años%n", "Juan", 20);
```

---

## 8. Estructura de una Clase (POO)

```java
public class Persona {

    // Atributos (privados — encapsulamiento)
    private String nombre;
    private int edad;

    // Constructor
    public Persona(String nombre, int edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    // Métodos getter (para leer atributos privados)
    public String getNombre() {
        return nombre;
    }

    public int getEdad() {
        return edad;
    }

    // Métodos setter (para modificar atributos privados)
    public void setEdad(int edad) {
        this.edad = edad;
    }

    // Método común
    public void saludar() {
        System.out.println("Hola, soy " + nombre);
    }
}
```

### Usar la clase en `main`

```java
public class Main {
    public static void main(String[] args) {
        // Crear objeto (instanciar)
        Persona p = new Persona("Juan", 20);

        // Llamar métodos
        p.saludar();                          // Hola, soy Juan
        System.out.println(p.getNombre());    // Juan
        System.out.println(p.getEdad());      // 20

        p.setEdad(21);
        System.out.println(p.getEdad());      // 21
    }
}
```

---

## 9. Diferencias importantes Java vs C++

| Aspecto | C++ | Java |
|---------|-----|------|
| Archivos | `.h` + `.cpp` | Un solo `.java` |
| Memoria | Manual (`delete`) | Automática (Garbage Collector) |
| Herencia múltiple | ✅ Sí | ❌ No (solo `interfaces`) |
| Punteros | ✅ Sí | ❌ No directamente |
| Destructor | `~Clase()` | No existe (GC lo maneja) |
| Compilación | Código máquina nativo | Bytecode → JVM |

---

## 10. Palabras reservadas importantes

```java
public      // accesible desde cualquier clase
private     // solo accesible desde la misma clase
protected   // accesible desde la clase y sus subclases
class       // define una clase
new         // crea un nuevo objeto
this        // referencia al objeto actual
extends     // herencia
implements  // implementar una interfaz
static      // pertenece a la clase, no al objeto
void        // el método no retorna nada
return      // retorna un valor desde un método
```

---

## 📝 Resumen rápido

```
1. Todo va dentro de una clase
2. El programa empieza en main()
3. Toda instrucción termina en ;
4. Los tipos primitivos (int, double, boolean...) no son objetos
5. Los tipos objeto (String, arreglos...) se crean con new
6. Los atributos de una clase van private
7. Se accede a ellos con getters y setters
8. Java maneja la memoria automáticamente (no hay delete)
```

---

> 📌 **Próxima materia:** Interfaces Gráficas con Swing (JFrame, JPanel, JButton...)
