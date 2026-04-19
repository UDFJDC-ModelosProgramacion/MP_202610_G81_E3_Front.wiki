### HU01: Ver refugio específico

| Elemento | Descripción |
| :--- | :--- |
| **Nombre** | Ver refugio específico |
| **Resumen** | Como usuario quiero ver la información específica de un refugio para saber en donde se ubica y cómo contactar al refugio. |
| **Criterios de Aceptación** | **Escenario 1. El refugio existe**<br>Dado que existen refugios registrados y el refugio específico si es encontrado<br>Cuando el usuario busca el refugio<br>Entonces se muestra la información básica del refugio y se muestra la información de contacto del refugio.<br><br>**Escenario 2. El refugio no se encuentra**<br>Dado que existen refugios registrados y el refugio especificado no existe<br>Cuando el usuario intenta buscar el refugio<br>Entonces se mostrará que el refugio no existe.<br><br>**Escenario 3. No hay refugios registrados**<br>Dado que no hay refugios registrados<br>Cuando el usuario intenta buscar el refugio<br>Entonces se muestra que no hay refugios registrados. |
| **Mockup** | <img src="https://github.com/user-attachments/assets/641a3cc1-40ea-4408-b81e-f7625d32373e" alt="Buscar Refugio" style="width:100%; max-width:800px; height:auto;"> |

---

### HU02: Añadir mascotas al refugio

| Elemento | Descripción |
| :--- | :--- |
| **Nombre** | Añadir mascotas al refugio |
| **Resumen** | Como administrador quiero agregar mascotas a un refugio específico para que pueda ser adoptada. |
| **Criterios de Aceptación** | **Escenario 1. Se añade una mascota al refugio**<br>Dado que existen refugios registrados y se llenan todos los campos de registro<br>Cuando el administrador añade una mascota<br>Entonces la mascota es registrada de manera exitosa.<br><br>**Escenario 2. No hay refugios registrados**<br>Dado que no existen refugios registrados<br>Cuando el administrador intenta añadir una mascota<br>Entonces se muestra que no hay refugios registrados y la mascota no es agregada.<br><br>**Escenario 3. Campos faltantes**<br>Dado que existen refugios registrados y no se llenan todos los campos de registro<br>Cuando el administrador intenta añadir una mascota<br>Entonces la mascota no es registrada y se indican los datos faltantes.<br><br>**Escenario 4. Formato inválido en los datos**<br>Dado que existen refugios registrados y el administrador ingresa datos con formato inválido<br>Cuando el administrador intenta registrar la mascota<br>Entonces el sistema rechaza el registro y muestra un mensaje indicando el error en los datos. |
| **Mockup** | <img src="https://github.com/user-attachments/assets/300d50da-7fc2-4fbf-83b4-ca467829591a" alt="Añadir Mascota" style="width:100%; max-width:800px; height:auto;"> |

---

### HU03: Editar los datos del refugio

| Elemento | Descripción |
| :--- | :--- |
| **Nombre** | Editar los datos del refugio |
| **Resumen** | Como administrador quiero editar los datos del refugio para actualizar la información. |
| **Criterios de Aceptación** | **Escenario 1. Los datos del refugio son actualizados**<br>Dado que el refugio específico si es encontrado y se llenan todos los campos para editar y el nombre del refugio es único y el email del refugio es único y el formato del email es correcto<br>Cuando el administrador edita los datos del refugio<br>Entonces se actualiza el refugio con los nuevos datos.<br><br>**Escenario 2. El refugio no se encuentra**<br>Dado que el refugio específico no es encontrado<br>Cuando el administrador intenta editar los datos del refugio<br>Entonces se muestra que el refugio no fue encontrado.<br><br>**Escenario 3. Nombre duplicado**<br>Dado que el refugio específico si es encontrado y se llenan todos los campos para editar y el nombre del refugio no es único<br>Cuando el administrador intenta editar los datos del refugio<br>Entonces no se actualizan los datos del refugio y se muestra que el nombre está duplicado y se mantienen los datos originales.<br><br>**Escenario 4. Email duplicado**<br>Dado que el refugio específico si es encontrado y se llenan todos los campos para editar y el email del refugio no es único<br>Cuando el administrador intenta editar los datos del refugio<br>Entonces no se actualizan los datos del refugio y se muestra que el email está duplicado y se mantienen los datos originales.<br><br>**Escenario 5. Campos faltantes**<br>Dado que el refugio específico si es encontrado y no se llenan todos los campos para editar<br>Cuando el administrador intenta editar los datos del refugio<br>Entonces no se actualizan los datos del refugio y se muestran los datos faltantes y se mantienen los datos originales.<br><br>**Escenario 6. Formato inválido**<br>Dado que el refugio específico si es encontrado y se llenan todos los campos para editar y el email del refugio es único y el formato del email es incorrecto<br>Cuando el administrador intenta editar los datos del refugio<br>Entonces no se actualizan los datos del refugio y se mantienen los datos originales. |
| **Mockup** | <img src="https://github.com/user-attachments/assets/a23e5400-52b8-49f2-9f18-065e23c7bdbe" alt="Editar Refugio" style="width:100%; max-width:800px; height:auto;"> |