# Laboratorio 12 — Agenda de Contactos con Spring Boot y Base de Datos

**Unidad:** 12 — Persistencia de Datos con Spring Boot  
**Duración estimada:** 90 minutos  
**Nivel:** Intermedio-Avanzado  
**Requisito:** Lab 11 completado (proyecto Hola Mundo funcionando)

---

## Conexión con laboratorios anteriores

En el Lab 11 creaste tu primera aplicación web con Spring Boot y mostraste datos **en memoria** (variables hardcoded en el Controller). En una aplicación real los datos deben **persistir**: que no se pierdan al reiniciar el servidor.

En este laboratorio conectarás Spring Boot a una **base de datos** usando JPA, crearás un formulario web para capturar contactos y los guardarás y consultarás desde la BD.

---

## Objetivo

- Configurar una base de datos H2 embebida con Spring Boot
- Crear una entidad JPA (`Contacto`) mapeada a una tabla
- Usar `JpaRepository` para guardar y consultar sin escribir SQL
- Crear un formulario HTML con Thymeleaf para insertar contactos
- Listar todos los contactos guardados en la base de datos

---

## Conceptos clave

### ¿Qué es JPA?

**JPA** (Java Persistence API) es una especificación de Java que permite mapear clases Java a tablas de base de datos sin escribir SQL manual.

```
Clase Java Contacto      ←→     Tabla BD contacto
─────────────────────           ─────────────────
String nombre            ←→     columna nombre VARCHAR
String apellido          ←→     columna apellido VARCHAR
String email             ←→     columna email VARCHAR
String telefono          ←→     columna telefono VARCHAR
Long id                  ←→     columna id (PK autoincrement)
```

Spring Boot usa **Hibernate** como implementación de JPA. Crea las tablas automáticamente al arrancar la app.

### ¿Qué es H2?

**H2** es una base de datos escrita en Java que corre **dentro de tu aplicación** — no necesitas instalar nada externo. Es perfecta para aprender y hacer pruebas. Spring Boot la detecta automáticamente si está en el `pom.xml`.

> En producción cambiarías H2 por MySQL o PostgreSQL cambiando solo el `application.properties` — el código Java no cambia.

### ¿Qué es un Repository?

`JpaRepository` es una interfaz de Spring Data que **ya tiene implementados** los métodos más comunes:

| Método | Qué hace |
|---|---|
| `save(contacto)` | INSERT o UPDATE |
| `findAll()` | SELECT * |
| `findById(id)` | SELECT por PK |
| `deleteById(id)` | DELETE por PK |

No tienes que escribir SQL — Spring lo genera por ti.

---

## Estructura del proyecto

```
agenda-web/
├── src/main/java/com/gremio/
│   ├── AgendaWebApplication.java       ← punto de entrada (generado)
│   ├── model/
│   │   └── Contacto.java               ← entidad JPA (tabla BD)
│   ├── repository/
│   │   └── ContactoRepository.java     ← acceso a datos
│   └── controller/
│       └── ContactoController.java     ← rutas HTTP
└── src/main/resources/
    ├── templates/
    │   ├── contactos.html              ← lista de contactos
    │   └── nuevo.html                 ← formulario de captura
    └── application.properties         ← configuración de BD
```

---

## Instrucciones

### Parte 1 — Crear el proyecto 

1. Abre **https://start.spring.io**

2. Configura:

   | Campo | Valor |
   |---|---|
   | Project | Maven |
   | Language | Java |
   | Spring Boot | 3.3.x |
   | Group | `com.gremio` |
   | Artifact | `agenda-web` |
   | Packaging | Jar |
   | Java | 17 |

3. Agrega las dependencias:
   - ✅ **Spring Web** — servidor HTTP
   - ✅ **Thymeleaf** — plantillas HTML
   - ✅ **Spring Data JPA** — acceso a base de datos
   - ✅ **H2 Database** — base de datos embebida

4. **GENERATE** → descarga `agenda-web.zip` → descomprime → abre en VS Code

---

### Parte 2 — Configurar la base de datos

Abre `src/main/resources/application.properties` y agrega:

```properties
# Base de datos H2 embebida
spring.datasource.url=jdbc:h2:mem:agenda
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

# JPA / Hibernate
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create-drop

# Consola web de H2 (para ver las tablas en el navegador)
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

> 💡 `ddl-auto=create-drop` hace que Spring cree la tabla al arrancar
> y la borre al apagar. Para que los datos persistan entre reinicios
> usa `update` en su lugar.

Cuando la app esté corriendo puedes ver la base de datos en:
**http://localhost:8080/h2-console**
(JDBC URL: `jdbc:h2:mem:agenda` → Connect)

---

### Parte 3 — Entidad `Contacto` 

Crea `src/main/java/com/gremio/model/Contacto.java`:

```java
package com.gremio.model;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Contacto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;
    private String apellido;
    private String email;
    private String telefono;

    // Constructor vacío (requerido por JPA)
    public Contacto() {}

    // Constructor con campos
    public Contacto(String nombre, String apellido, String email, String telefono) {
        this.nombre   = nombre;
        this.apellido = apellido;
        this.email    = email;
        this.telefono = telefono;
    }

    // Getters y Setters
    public Long   getId()        { return id; }
    public String getNombre()    { return nombre; }
    public String getApellido()  { return apellido; }
    public String getEmail()     { return email; }
    public String getTelefono()  { return telefono; }

    public void setId(Long id)             { this.id = id; }
    public void setNombre(String nombre)   { this.nombre = nombre; }
    public void setApellido(String a)      { this.apellido = a; }
    public void setEmail(String email)     { this.email = email; }
    public void setTelefono(String t)      { this.telefono = t; }
}
```

> `@Entity` → esta clase se mapea a una tabla llamada `contacto`  
> `@Id` → campo de llave primaria  
> `@GeneratedValue` → el ID se asigna automáticamente (autoincrement)  
> El **constructor vacío** es obligatorio para JPA

---

### Parte 4 — Repository *(en clase con el profesor)*

Crea `src/main/java/com/gremio/repository/ContactoRepository.java`:

```java
package com.gremio.repository;

import com.gremio.model.Contacto;
import org.springframework.data.jpa.repository.JpaRepository;

public interface ContactoRepository extends JpaRepository<Contacto, Long> {
    // No necesitas escribir nada aquí
    // Spring Data JPA genera save(), findAll(), findById(), deleteById() automáticamente
}
```

> 💡 Son solo 3 líneas útiles. `JpaRepository<Contacto, Long>` significa:
> "repositorio para la entidad Contacto cuyo ID es de tipo Long"

---

### Parte 5 — Controller 

Crea `src/main/java/com/gremio/controller/ContactoController.java`:

```java
package com.gremio.controller;

import com.gremio.model.Contacto;
import com.gremio.repository.ContactoRepository;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;

@Controller
public class ContactoController {

    private final ContactoRepository repo;

    // Spring inyecta el repository automáticamente
    public ContactoController(ContactoRepository repo) {
        this.repo = repo;
    }

    // GET /contactos → muestra la lista
    @GetMapping("/contactos")
    public String listar(Model model) {
        model.addAttribute("contactos", repo.findAll());
        return "contactos";
    }

    // GET /nuevo → muestra el formulario vacío
    @GetMapping("/nuevo")
    public String formulario(Model model) {
        model.addAttribute("contacto", new Contacto());
        return "nuevo";
    }

    // POST /guardar → recibe el formulario y guarda en BD
    @PostMapping("/guardar")
    public String guardar(@ModelAttribute Contacto contacto) {
        repo.save(contacto);
        return "redirect:/contactos";
    }
}
```

> 💡 `@PostMapping` recibe datos de un formulario HTML  
> `@ModelAttribute` enlaza automáticamente los campos del form con el objeto `Contacto`  
> `redirect:/contactos` manda al usuario a la lista después de guardar

---

### Parte 6 — Vista: formulario `nuevo.html` 

Crea `src/main/resources/templates/nuevo.html`:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Nuevo Contacto</title>
    <style>
        body  { font-family: Arial, sans-serif; background: #1a1a2e;
                color: #e0e0e0; display: flex; justify-content: center;
                margin-top: 60px; }
        .caja { background: #16213e; padding: 40px; border-radius: 12px;
                border: 1px solid #4a90d9; width: 380px; }
        h1    { color: #f0c040; text-align: center; margin-bottom: 24px; }
        label { display: block; margin-bottom: 4px; color: #aaa; font-size: .9em; }
        input { width: 100%; padding: 10px; margin-bottom: 16px;
                background: #0f3460; border: 1px solid #4a90d9;
                border-radius: 6px; color: #fff; box-sizing: border-box; }
        button { width: 100%; padding: 12px; background: #4a90d9;
                 border: none; border-radius: 6px; color: white;
                 font-size: 1em; cursor: pointer; }
        a     { display: block; text-align: center; margin-top: 16px;
                color: #4a90d9; }
    </style>
</head>
<body>
    <div class="caja">
        <h1> Nuevo Contacto</h1>
        <form th:action="@{/guardar}" th:object="${contacto}" method="post">
            <label>Nombre</label>
            <input type="text" th:field="*{nombre}" placeholder="Nombre" required />

            <label>Apellido</label>
            <input type="text" th:field="*{apellido}" placeholder="Apellido" required />

            <label>Email</label>
            <input type="email" th:field="*{email}" placeholder="correo@ejemplo.com" required />

            <label>Teléfono</label>
            <input type="tel" th:field="*{telefono}" placeholder="81 1234 5678" />

            <button type="submit">Guardar contacto</button>
        </form>
        <a href="/contactos">← Ver todos los contactos</a>
    </div>
</body>
</html>
```

> 💡 `th:action="@{/guardar}"` — URL del POST  
> `th:object="${contacto}"` — enlaza el form con el objeto del Controller  
> `th:field="*{nombre}"` — equivale a `name="nombre"` + `id="nombre"` + el valor actual

---

### Parte 7 — Vista: lista `contactos.html` *(trabajo casa)*

Crea `src/main/resources/templates/contactos.html` con:

- Un título `<h1>` con el texto "Agenda de Contactos"
- Un enlace a `/nuevo` para agregar un contacto
- Una tabla con columnas: **Nombre**, **Apellido**, **Email**, **Teléfono**
- Un `th:each` para recorrer `${contactos}`
- Un mensaje cuando la lista esté vacía (usa `th:if` y `th:unless`)

Pista para la tabla:

```html
<tr th:each="c : ${contactos}">
    <td th:text="${c.nombre}">-</td>
    <td th:text="${c.apellido}">-</td>
    <td th:text="${c.email}">-</td>
    <td th:text="${c.telefono}">-</td>
</tr>
```

---

### Parte 8 — Ejecutar y probar 

```bash
# Mac / Linux:
./mvnw spring-boot:run

# Windows:
mvnw.cmd spring-boot:run
```

Prueba estas URLs:

| URL | Qué hace |
|---|---|
| `http://localhost:8080/nuevo` | Formulario para agregar contacto |
| `http://localhost:8080/contactos` | Lista de contactos guardados |
| `http://localhost:8080/h2-console` | Consola de base de datos (ver tablas) |

Flujo completo:
1. Ve a `/nuevo` → llena el formulario → Guardar
2. Te redirige automáticamente a `/contactos`
3. El contacto aparece en la tabla
4. Abre `/h2-console` → JDBC URL: `jdbc:h2:mem:agenda` → Connect → ejecuta `SELECT * FROM CONTACTO`

---

## Ejemplo de salida esperada

**`/nuevo`** — Formulario oscuro con 4 campos y botón Guardar

**`/contactos`**
```
📋 Agenda de Contactos          [+ Nuevo contacto]

┌──────────┬──────────┬─────────────────────┬──────────────┐
│ Nombre   │ Apellido │ Email               │ Teléfono     │
├──────────┼──────────┼─────────────────────┼──────────────┤
│ Sylva    │ Bosque   │ sylva@gremio.com    │ 81 1111 2222 │
│ Thorin   │ Escudo   │ thorin@gremio.com   │ 81 3333 4444 │
└──────────┴──────────┴─────────────────────┴──────────────┘
```

---

## Criterios de evaluación

| Criterio | Puntos |
|---|---|
| Proyecto con las 4 dependencias correctas (Web, Thymeleaf, JPA, H2) | 10 |
| `application.properties` configurado correctamente | 10 |
| `Contacto.java` con anotaciones JPA (`@Entity`, `@Id`, `@GeneratedValue`) | 20 |
| `ContactoRepository` extendiendo `JpaRepository` | 10 |
| `ContactoController` con GET y POST funcionando | 20 |
| Formulario `nuevo.html` guarda en la BD | 15 |
| Lista `contactos.html` muestra datos con `th:each` | 15 |
| **Total** | **100** |

---

## Preguntas de reflexión

Responde en `respuestas.txt`:

1. ¿Qué hace `@Entity`? ¿Por qué se requiere el constructor vacío?
2. ¿Por qué `ContactoRepository` no tiene ningún método escrito pero aun así puedes llamar `findAll()` y `save()`?
3. ¿Qué diferencia hay entre `@GetMapping` y `@PostMapping`? ¿Cuándo usarías cada uno?
4. Agregar modulos de delete y update

---

## Entregable

Sube la carpeta **`lab12_agenda`** con el proyecto completo:

```
lab12_agenda/
├── pom.xml
└── src/main/
    ├── java/com/gremio/
    │   ├── AgendaWebApplication.java
    │   ├── model/Contacto.java
    │   ├── repository/ContactoRepository.java
    │   └── controller/ContactoController.java
    └── resources/
        ├── templates/
        │   ├── nuevo.html
        │   └── contactos.html
        └── application.properties
```

---

*Laboratorio preparado para el curso de Programación Orientada a Objetos — Ago-Dic 2025*
