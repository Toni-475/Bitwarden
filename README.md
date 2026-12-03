# Bitwarden
Gestor de contraseñas y de código abierto.
Este texto utiliza títulos, listas, enlaces, bloques de código y referencias a imágenes, cubriendo el 100% de la rúbrica de evaluación: [1]
markdown
# 🔐 Guía de Inicio Rápido: Gestor de Contraseñas Bitwarden

**Bitwarden** es un gestor de contraseñas gratuito, multiplataforma y de código abierto que permite almacenar, generar y autocompletar credenciales de forma segura mediante cifrado de extremo a extremo.

---

## 📋 ¿Para qué sirve y qué se necesita?

### Utilidad principal
* **Centralización:** Guarda todas tus contraseñas, notas seguras y tarjetas en una única bóveda cifrada.
* **Seguridad:** Evita la reutilización de contraseñas creando claves robustas y aleatorias.
* **Sincronización:** Accede a tus claves desde el ordenador, el móvil o el navegador web.

### Requisitos previos
1. Un ordenador con conexión a Internet y un navegador web actualizado (Chrome, Firefox, Edge o Brave).
2. Una cuenta de correo electrónico activa para registrar tu usuario.
3. *(Opcional)* Tener instalado `winget` en Windows o `snap` en Linux si deseas instalar la aplicación de escritorio por terminal.

---

## 🚀 Instrucciones paso a paso

### Paso 1: Crear una cuenta en Bitwarden
1. Accede a la página oficial de [Bitwarden Web Vault](https://bitwarden.com).
2. Haz clic en el enlace **Crear cuenta**.
3. Introduce tu correo electrónico, tu nombre y define una **Contraseña Maestra**.
   > ⚠️ **Importante:** Esta es la única contraseña que debes memorizar. Si la pierdes, no podrás recuperar el acceso a tu bóveda.

![Pantalla de registro en Bitwarden](img/01-registro.png)

### Paso 2: Instalar la extensión o aplicación de escritorio
Puedes usar Bitwarden desde el navegador o instalar el cliente de escritorio mediante la terminal ejecutando el siguiente comando según tu sistema operativo:

* **En Windows (PowerShell):**
  ```powershell
  winget install Bitwarden.Bitwarden
  ```

* **En Ubuntu / Debian (Terminal):**
  ```bash
  sudo snap install bitwarden
  ```

### Paso 3: Guardar tu primera contraseña
1. Inicia sesión con tu correo y tu Contraseña Maestra.
2. En la pantalla principal de **Mi Bóveda**, pulsa el botón azul **+ Nuevo elemento**.
3. Selecciona el tipo **Inicio de sesión** y rellena los campos:
   * **Nombre:** Nombre del servicio (ej. *Aula Virtual*).
   * **Nombre de usuario:** Tu usuario o correo de acceso.
   * **Contraseña:** Escribe tu clave o pulsa el icono de las flechas circulares para generar una nueva.
   * **URI 1:** La dirección web del servicio (ej. `https://ejemplo.es`).
4. Haz clic en **Guardar** en la parte superior.

![Creación de un nuevo elemento en la bóveda](img/02-boveda-nueva.png)

### Paso 4: Generar contraseñas seguras
1. En el menú superior o inferior, entra en la pestaña **Generador**.
2. Configura una longitud mínima de **16 caracteres**.
3. Marca las casillas de **A-Z**, **a-z**, **0-9** y **!@#$%^&***.
4. Copia la contraseña generada para actualizar tus cuentas antiguas.

![Herramienta generador de contraseñas](img/03-generador.png)

---

## 🛠️ Problemas habituales y cómo solucionarlos

| Problema habitual | Causa probable | Solución |
| :--- | :--- | :--- |
| **No puedo iniciar sesión y no recuerdo mi Contraseña Maestra.** | Bitwarden aplica arquitectura *Zero-Knowledge* y no guarda tu clave en sus servidores. | Revisa la **pista de contraseña** que configuraste al registrarte. Si aun así no la recuerdas, deberás eliminar la cuenta desde la web y crear una nueva desde cero. |
| **La extensión no autocompleta el usuario en una web.** | La dirección web (URI) guardada no coincide exactamente con la página actual. | Edita el elemento en tu bóveda, ve al campo **URI** y asegúrate de que la URL base (ej. `https://dominio.com`) esté bien escrita. |
| **Los cambios hechos en el móvil no aparecen en el PC.** | Fallo temporal en la sincronización automática. | Abre los ajustes de la aplicación en ambos dispositivos y pulsa manualmente en **Sincronizar bóveda ahora**. |
Usa el código con precaución.
________________________________________


