---

#  Entregable #2 – Arquitectura MVC + Servicios + DI + Docker

A continuación, se presentan evidencias generales del proyecto. Para mayor detalle, se puede consultar el código fuente, y la aplicación ya se encuentra desplegada.
---

##  Aspectos a Tener en Cuenta

###  Estructura Visual Coherente

* Mantener coherencia en **colores, fondos, tipos de letra** y la estructura visual en todas las vistas.

![image](https://github.com/user-attachments/assets/d5da6024-3895-4de7-a591-b96588208ab8)
![image](https://github.com/user-attachments/assets/9214fd23-5e92-4a53-9621-df43297e22e0)
![image](https://github.com/user-attachments/assets/bf4fb8a8-b36a-4408-aab2-905cf92ad815)
![image](https://github.com/user-attachments/assets/4fa97066-147c-4d9c-ae2c-81194e25d6e7)

---

###  Formularios Bien Diseñados

* Formularios con **estructura lógica y clara**.

![image](https://github.com/user-attachments/assets/1d05e7e6-3e93-4d37-a940-c2eacce0a8e3)

---

###  Evitar Pérdida de Datos en Formularios

* Al encontrar errores, los datos **deben persistir**.

![image](https://github.com/user-attachments/assets/2213b162-f13b-4a91-9b28-2a9ee765636f)
*Ejemplo: Al no rellenar campos obligatorios, no se envía el formulario pero los datos ingresados se conservan.*

---

###  Botones de Fácil Acceso

* Menú principal, menús laterales y pie de página bien accesibles.

![image](https://github.com/user-attachments/assets/8be41c54-ebc1-4229-9466-07e42d573394)
![image](https://github.com/user-attachments/assets/96354778-8d1c-4f7a-b1b1-ec3076ccacdb)
![image](https://github.com/user-attachments/assets/74de2005-f3c2-4f68-acf0-34257f52eaa9)

---

##  Instrucciones Globales (Entregable #2)

###  Diagramas

DIAGRAMA DE CLASES
![image](https://github.com/user-attachments/assets/1b2fbd0e-2316-477f-8e73-4fc7c38d61d7)

ENTIDAD RELACION BASE DE DATOS
![image](https://github.com/user-attachments/assets/cbb46d4a-f795-4e24-86a3-900fb951ef9e)

ARQUITECTURA 
![image](https://github.com/user-attachments/assets/990bdbb2-e1d5-47ca-b9e3-8c340ddda58f)

---

##  Requisitos del Sistema

* Implementación en **dos idiomas** (utilizar `LANG`, sin textos quemados en controladores o vistas).

![image](https://github.com/user-attachments/assets/51cf3e93-7a9f-4ff1-9ece-5aaa2babe975)
![Untitled](https://github.com/user-attachments/assets/227677bb-f161-4620-bf5f-93f1665e4dd4)


* Implementar **dos pruebas unitarias** simples (Django ya las soporta de forma nativa).

* Crear un **servicio web** que provea información en formato JSON.

---

##  Inversión de Dependencias (DI)

*(Agregar descripción de las interfaces y clases concretas utilizadas)*

---

##  Despliegue de la Aplicación

* Utilizar **Docker** para el despliegue en **Google Cloud Platform (GCP)**.
* **Deploy:** (https://learnify-deploy.vercel.app/)](https://learnify-deploy.vercel.app/)

---
