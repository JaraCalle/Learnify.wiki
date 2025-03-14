# 🛠️ Reglas de Programación

## 📌 1. Reglas para Modelos (Django)
- **Cada modelo debe tener un `__str__` definido**.  
- **Usar `Meta` para definir `ordering` si aplica**.  
- **Las claves foráneas deben incluir `on_delete=models.CASCADE` o el comportamiento adecuado**.  
- **Si un modelo tiene relaciones ManyToMany, usar `through=` si es necesario**.  
- **Los atributos de los modelos deben usar `camelCase` en lugar de `snake_case`**.  

### ✅ **Ejemplo Correcto**
```python
class Course(models.Model):
    courseTitle = models.CharField(max_length=255)
    
    def __str__(self):
        return self.courseTitle

    class Meta:
        ordering = ["courseTitle"]
```

---

## 📌 2. Reglas para Controladores (Views en Django)
- **Usar `class-based views` en lugar de `function-based views` cuando sea posible**.  
- **Cada endpoint debe tener permisos adecuados (`IsAuthenticated`, `IsAdminUser`)**.  
- **Si una vista devuelve JSON, usar Django REST Framework**.
- **Los nombres de los métodos en las views deben estar en `camelCase`**.  

### ✅ **Ejemplo Correcto**
```python
from django.views import View
from django.http import JsonResponse
from .models import Course

class CourseListView(View):
    def get(self, request):
        courses = Course.objects.values("id", "courseTitle")
        return JsonResponse({"courses": list(courses)})
```

---

## 📌 3. Reglas para Rutas (URLs)
- **Las rutas deben definirse en `urls.py`**.  
- **Usar `path()` o `re_path()` en lugar de `url()` (obsoleto en Django 3+)**.  
- **Evitar rutas duplicadas**.  

### ✅ **Ejemplo Correcto**
```python
from django.urls import path
from .views import CourseListView

urlpatterns = [
    path("courses/", CourseListView.as_view(), name="courseList"),
]
```

---

## 📌 4. Reglas para Frontend (React con TypeScript)
- **Usar hooks en lugar de clases**.  
- **Los componentes deben estar en carpetas separadas (`components/`)**.  
- **Todos los archivos de componentes deben llevar `.tsx` en lugar de `.jsx`**.  
- **Las peticiones a la API deben estar centralizadas en `services/`**.  
- **Evitar el uso de `any`, usar interfaces o tipos explícitos**.  

### ✅ **Ejemplo Correcto**
```tsx
import { useEffect, useState } from "react";
import { getCourses } from "../services/courses";

type Course = {
  id: number;
  title: string;
};

const CourseList: React.FC = () => {
    const [courses, setCourses] = useState<Course[]>([]);

    useEffect(() => {
        getCourses().then(setCourses);
    }, []);

    return (
        <div>
            {courses.map((course) => (
                <h2 key={course.id}>{course.title}</h2>
            ))}
        </div>
    );
};

export default CourseList;
```

---

## 📌 5. Buenas Prácticas Generales
- **Cada `pull request` debe cumplir con estas reglas antes de ser aprobado**.  
- **Usar `TODO:` en comentarios para marcar tareas pendientes**.  
- **Evitar funciones/métodos muy largos; refactorizar cuando sea posible**.  
- **Código limpio: nombres descriptivos y comentarios donde sea necesario**.  
- **Si un `pull request` no sigue estas normas, se solicitarán cambios antes de su aprobación**.  

---
