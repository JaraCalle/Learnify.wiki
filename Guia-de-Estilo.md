# Lenguajes Utilizados
- **Backend:** Django (Python) con `camelCase`
- **Frontend:** React (TypeScript) con `camelCase`

---
# Modelo del producto
https://www.figma.com/design/KXRVd3h3yKCOpUBA1pfpZz/Untitled?node-id=0-1&t=txF2FbGlMEwvL6HO-1
---
## 1. Python (Django)
### 📌 Reglas Generales
- Seguir el estándar **PEP 8**, pero usando `camelCase` en lugar de `snake_case`.
- Usar **nombres en inglés** para variables y funciones (`courseTitle`, `userEmail`).
- Clases en **PascalCase**, funciones y variables en **camelCase**.
- Indentación de **4 espacios**.
- Documentar las funciones con **docstrings**.
- Evitar métodos muy largos (+20 líneas).
- Usar **f-strings** en vez de `.format()` o concatenación.

### ✅ **Ejemplo Correcto**
```python
class Course(models.Model):
    """Model representing a course."""
    courseTitle = models.CharField(max_length=255)

    def __str__(self):
        return self.courseTitle
```

### ❌ **Ejemplo Incorrecto**
```python
class course(models.Model):
    course_title=models.CharField(max_length=255)
```

---

## 2. TypeScript (React)
### 📌 Reglas Generales
- Usar **Prettier** para formatear el código automáticamente.
- Usar **ESLint** con reglas estándar de React y TypeScript.
- Componentes en **PascalCase**, variables y funciones en **camelCase**.
- Usar destructuring en `props`.
- Prefiere `useState`, `useEffect` y otros hooks en lugar de clases.
- Siempre tipar variables, estados y props.
- Evitar el uso de `any`, usar `unknown` o tipos explícitos.

### ✅ **Ejemplo Correcto**
```tsx
type CourseCardProps = {
  title: string;
};

const CourseCard: React.FC<CourseCardProps> = ({ title }) => <h2>{title}</h2>;
```

### ❌ **Ejemplo Incorrecto**
```tsx
function courseCard(props: any) { return <h2>{props.title}</h2> }
```
