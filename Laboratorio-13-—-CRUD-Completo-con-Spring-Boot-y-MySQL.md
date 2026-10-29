# Laboratorio 13 — CRUD Completo con Spring Boot y MySQL

**Unidad:** 13 — CRUD y Conexión a Base de Datos Real  
**Duración estimada:** 90 minutos  
**Requisito:** Lab 12 completado (Agenda con H2 funcionando)

---

## ¿Qué vamos a hacer?

En el Lab 12 guardamos y listamos contactos usando H2, una base de datos que vive dentro de la app. Hoy damos el siguiente paso: conectar la aplicación a **MySQL**, una base de datos real que corre como servicio independiente, y completar el CRUD con las operaciones que faltan: **editar** y **eliminar**.

Al final tendrás una aplicación con las cuatro operaciones básicas de cualquier sistema:

| Operación | HTTP | URL |
|---|---|---|
| **C**reate — crear | POST | `/guardar` |
| **R**ead — listar | GET | `/contactos` |
| **U**pdate — editar | GET + POST | `/editar/{id}` + `/actualizar` |
| **D**elete — eliminar | GET | `/eliminar/{id}` |

---

## Conceptos clave

### Capas de la aplicación

Una aplicación Spring Boot bien organizada separa el código en capas con responsabilidades distintas. Hoy agregamos la capa de **Service**, que es donde va la lógica de negocio:

```
Controller  → recibe la petición HTTP, responde al navegador
    ↓
Service     → aquí va la lógica (validaciones, reglas de negocio)
    ↓
Repository  → acceso a la base de datos
    ↓
Base de datos (MySQL)
```

El Controller no debe hablar directo con el Repository — pasa por el Service. Esto facilita cambiar la lógica sin tocar el Controller, y escribir pruebas unitarias más adelante.

### ¿Por qué MySQL?

H2 es excelente para aprender y hacer pruebas, pero los datos desaparecen al reiniciar la app. MySQL es una base de datos que corre como servicio independiente, los datos persisten, y es lo que encontrarás en proyectos reales.

Cambiar de H2 a MySQL en Spring Boot solo requiere modificar el `application.properties` — el código Java no cambia. Eso es una de las ventajas de usar JPA.

---

## Parte 1 — Configurar MySQL

### Instalar MySQL

Si no lo tienes instalado:

- **Windows:** descarga el instalador desde https://dev.mysql.com/downloads/installer/ → elige "MySQL Community Server" → sigue el asistente con la configuración por defecto → anota la contraseña de root que configures.
- **Mac:** con Homebrew: `brew install mysql` → `brew services start mysql` → `mysql_secure_installation` para poner contraseña.
- **Linux (Ubuntu/Debian):** `sudo apt install mysql-server` → `sudo systemctl start mysql` → `sudo mysql_secure_installation`.

### Crear la base de datos

Abre una terminal y entra a MySQL:

```bash
mysql -u root -p
```

Crea la base de datos para el proyecto:

```sql
CREATE DATABASE agenda CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Verifica que se creó:

```sql
SHOW DATABASES;
```

Sal de MySQL:

```sql
EXIT;
```

---

## Parte 2 — Actualizar el proyecto

### Agregar la dependencia de MySQL en `pom.xml`

Abre `pom.xml` y **reemplaza** la dependencia de H2:

```xml
<!-- Quita esto: -->
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>

<!-- Pon esto: -->
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

### Actualizar `application.properties`

Reemplaza todo el contenido con:

```properties
# Conexión a MySQL
spring.datasource.url=jdbc:mysql://localhost:3306/agenda?useSSL=false&serverTimezone=America/Monterrey
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.username=root
spring.datasource.password=TU_PASSWORD_AQUI

# JPA / Hibernate
spring.jpa.database-platform=org.hibernate.dialect.MySQL8Dialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

> Cambia `TU_PASSWORD_AQUI` por la contraseña que pusiste al instalar MySQL.  
> `show-sql=true` imprime en consola el SQL que genera Hibernate — muy útil para aprender qué está pasando.  
> `ddl-auto=update` crea la tabla si no existe y la actualiza si cambias la entidad, sin borrar datos.

---

## Parte 3 — Capa Service

Crea la carpeta `service/` dentro de `com/gremio/`.

Crea `src/main/java/com/gremio/service/ContactoService.java`:

```java
package com.gremio.service;

import com.gremio.model.Contacto;
import com.gremio.repository.ContactoRepository;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class ContactoService {

    private final ContactoRepository repo;

    public ContactoService(ContactoRepository repo) {
        this.repo = repo;
    }

    public List<Contacto> listarTodos() {
        return repo.findAll();
    }

    public void guardar(Contacto contacto) {
        repo.save(contacto);
    }

    public Contacto buscarPorId(Long id) {
        return repo.findById(id)
                   .orElseThrow(() -> new RuntimeException("Contacto no encontrado: " + id));
    }

    public void eliminar(Long id) {
        repo.deleteById(id);
    }
}
```

> `@Service` registra esta clase en Spring para que se pueda inyectar.  
> `orElseThrow` lanza una excepción si no encuentra el ID — mejor que regresar null.

---

## Parte 4 — Actualizar el Controller

Reemplaza `ContactoController.java` con la versión completa que incluye editar y eliminar:

```java
package com.gremio.controller;

import com.gremio.model.Contacto;
import com.gremio.service.ContactoService;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;

@Controller
public class ContactoController {

    private final ContactoService service;

    public ContactoController(ContactoService service) {
        this.service = service;
    }

    @GetMapping("/contactos")
    public String listar(Model model) {
        model.addAttribute("contactos", service.listarTodos());
        return "contactos";
    }

    @GetMapping("/nuevo")
    public String formularioNuevo(Model model) {
        model.addAttribute("contacto", new Contacto());
        return "formulario";
    }

    @PostMapping("/guardar")
    public String guardar(@ModelAttribute Contacto contacto) {
        service.guardar(contacto);
        return "redirect:/contactos";
    }

    @GetMapping("/editar/{id}")
    public String formularioEditar(@PathVariable Long id, Model model) {
        model.addAttribute("contacto", service.buscarPorId(id));
        return "formulario";
    }

    @PostMapping("/actualizar")
    public String actualizar(@ModelAttribute Contacto contacto) {
        service.guardar(contacto);
        return "redirect:/contactos";
    }

    @GetMapping("/eliminar/{id}")
    public String eliminar(@PathVariable Long id) {
        service.eliminar(id);
        return "redirect:/contactos";
    }
}
```

> Nota que tanto "nuevo" como "editar" usan la misma vista `formulario.html`. Cuando el contacto tiene ID, Thymeleaf pre-llena los campos automáticamente.  
> `@PathVariable` extrae el `{id}` de la URL: `/editar/5` → `id = 5`.

---

## Parte 5 — Vista unificada: `formulario.html`

Renombra (o reemplaza) `nuevo.html` por `formulario.html` — ahora sirve tanto para crear como para editar:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Contacto</title>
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
        a     { display: block; text-align: center; margin-top: 16px; color: #4a90d9; }
    </style>
</head>
<body>
    <div class="caja">
        <h1 th:text="${contacto.id} != null ? '✏️ Editar Contacto' : '📋 Nuevo Contacto'">
            Contacto
        </h1>

        <form th:action="${contacto.id} != null ? @{/actualizar} : @{/guardar}"
              th:object="${contacto}"
              method="post">

            <!-- Campo oculto: necesario para que el UPDATE sepa qué ID modificar -->
            <input type="hidden" th:field="*{id}" />

            <label>Nombre</label>
            <input type="text" th:field="*{nombre}" placeholder="Nombre" required />

            <label>Apellido</label>
            <input type="text" th:field="*{apellido}" placeholder="Apellido" required />

            <label>Email</label>
            <input type="email" th:field="*{email}" placeholder="correo@ejemplo.com" required />

            <label>Teléfono</label>
            <input type="tel" th:field="*{telefono}" placeholder="81 1234 5678" />

            <button type="submit">💾 Guardar</button>
        </form>
        <a href="/contactos">← Cancelar</a>
    </div>
</body>
</html>
```

> El operador ternario `${contacto.id} != null ? ... : ...` cambia el título y la URL del form dependiendo de si es un contacto nuevo o uno existente. Un solo archivo HTML hace las veces de dos formularios.

---

## Parte 6 — Actualizar `contactos.html`

Agrega las columnas de Editar y Eliminar a la tabla:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Agenda de Contactos</title>
    <style>
        body  { font-family: Arial, sans-serif; background: #1a1a2e;
                color: #e0e0e0; padding: 40px; }
        h1    { color: #f0c040; }
        a.btn { display: inline-block; padding: 10px 20px; background: #4a90d9;
                color: white; border-radius: 6px; text-decoration: none;
                margin-bottom: 20px; }
        table { width: 100%; border-collapse: collapse; }
        th    { background: #0f3460; color: #4a90d9; padding: 12px; text-align: left; }
        td    { padding: 10px; border-bottom: 1px solid #333; }
        tr:hover { background: #16213e; }
        a.editar   { color: #4a90d9; text-decoration: none; margin-right: 12px; }
        a.eliminar { color: #e05252; text-decoration: none; }
        .vacio { color: #aaa; font-style: italic; margin-top: 20px; }
    </style>
</head>
<body>
    <h1>📋 Agenda de Contactos</h1>
    <a class="btn" href="/nuevo">+ Nuevo contacto</a>

    <div th:if="${#lists.isEmpty(contactos)}" class="vacio">
        No hay contactos aún.
    </div>

    <table th:unless="${#lists.isEmpty(contactos)}">
        <tr>
            <th>Nombre</th>
            <th>Apellido</th>
            <th>Email</th>
            <th>Teléfono</th>
            <th>Acciones</th>
        </tr>
        <tr th:each="c : ${contactos}">
            <td th:text="${c.nombre}">-</td>
            <td th:text="${c.apellido}">-</td>
            <td th:text="${c.email}">-</td>
            <td th:text="${c.telefono}">-</td>
            <td>
                <a class="editar"   th:href="@{/editar/{id}(id=${c.id})}">Editar</a>
                <a class="eliminar" th:href="@{/eliminar/{id}(id=${c.id})}"
                   onclick="return confirm('¿Eliminar este contacto?')">Eliminar</a>
            </td>
        </tr>
    </table>
</body>
</html>
```

---

## Parte 7 — Probar el CRUD completo

Corre la app:

```bash
# Mac / Linux
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

Verifica en consola que diga:
```
HikariPool-1 - Added connection com.mysql.cj.jdbc.ConnectionImpl
Started AgendaWebApplication in X.XXX seconds
```

Prueba el flujo completo:

1. `/nuevo` → captura un contacto → Guardar → aparece en la lista
2. Clic en **Editar** → modifica el nombre → Guardar → el cambio se refleja
3. Clic en **Eliminar** → confirma → el contacto desaparece
4. Abre MySQL Workbench o la terminal y ejecuta `SELECT * FROM contacto;` para ver los datos directamente en la BD

---

## Criterios de evaluación

| Criterio | Puntos |
|---|---|
| Conexión a MySQL configurada y app arranca sin errores | 15 |
| `ContactoService` con las 4 operaciones | 20 |
| Controller actualizado usando Service (no Repository directo) | 15 |
| Formulario único funciona para crear y editar | 20 |
| Editar pre-llena los campos y guarda los cambios | 15 |
| Eliminar borra el registro con confirmación | 10 |
| Datos persisten al reiniciar la app | 5 |
| **Total** | **100** |

---

## Preguntas de reflexión

Responde en `respuestas.txt`:

1. ¿Por qué agregamos la capa Service? ¿Qué problema resuelve tener el Controller hablando directo con el Repository?
2. El formulario `formulario.html` sirve tanto para crear como para editar. ¿Cómo sabe Thymeleaf si mostrar "Nuevo Contacto" o "Editar Contacto"? ¿Qué papel juega el campo `<input type="hidden" th:field="*{id}" />`?
3. `repo.save(contacto)` hace INSERT cuando el contacto es nuevo y UPDATE cuando ya existe. ¿Cómo sabe JPA la diferencia? y Explicar la clase servicio, @PostMapping get mapping  

---

## Entregable

Sube la carpeta **`lab13_crud`** con el proyecto completo:

```
lab13_crud/
├── pom.xml
└── src/main/
    ├── java/com/gremio/
    │   ├── AgendaWebApplication.java
    │   ├── model/Contacto.java
    │   ├── repository/ContactoRepository.java
    │   ├── service/ContactoService.java
    │   └── controller/ContactoController.java
    └── resources/
        ├── templates/
        │   ├── formulario.html
        │   └── contactos.html
        └── application.properties
```

---

*Laboratorio preparado para el curso de Programación Orientada a Objetos — Ago-Dic 2025*
