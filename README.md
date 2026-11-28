# Práctica: Despliegue de Tienda Demo con Git, GitHub y Virtual Host en Apache

## 1. Descripción del despliegue realizado

Se ha realizado el despliegue de **Tienda Demo**, una aplicación web estática (HTML, CSS y JavaScript sin dependencias de servidor) para la práctica de despliegue de aplicaciones web de 2.º DAW, sobre un servidor **Ubuntu Server (`192.168.56.101`)** con **Apache2** mediante un **Virtual Host (`tienda.local`)** y control de versiones con **Git y GitHub**.

### Estructura del proyecto

tienda/
├── index.html
├── README.md
├── css/
│   └── style.css
├── js/
│   └── script.js
└── img/
    └── logo.svg

### Características de la aplicación desplegada
- Catálogo de seis productos ficticios.
- Filtros por categoría y búsqueda de productos.
- Carrito de demostración (sin procesamiento real de pagos ni almacenamiento de pedidos).
- Diseño adaptable a móviles y escritorio.

### Flujo de despliegue ejecutado
1. **Entorno local (Windows):** Descarga y descompresión de la maqueta web, verificación visual inicial en el navegador, inicialización del repositorio Git local y subida inicial a un repositorio público en GitHub.
2. **Servidor de producción (Ubuntu Server):** Creación del directorio `/var/www/tienda`, asignación de propiedad a `vboxuser` mediante `chown`, clonado del repositorio desde GitHub con `git clone` y ajuste de permisos (`755` para directorios y `644` para ficheros).
3. **Configuración de Apache y resolución local:** Creación y habilitación del Virtual Host `tienda.local`, comprobación de sintaxis con `apache2ctl configtest`, recarga del servicio y configuración del archivo `hosts` en Windows (`192.168.56.101 tienda.local`).
4. **Ciclo de actualización:** Modificación del título de la tienda en Windows añadiendo las siglas personales, registro mediante `git commit`, envío al remoto con `git push` y actualización en el servidor Ubuntu mediante `git pull`.

---

## 2. URL del repositorio GitHub utilizado

- **Repositorio GitHub:** https://github.com/TheAlacor/tienda-virtualhost.git

---

## 3. Captura de pantalla del proceso `git clone`

En Ubuntu Server se preparó el directorio `/var/www/tienda` con permisos para `vboxuser` y se clonó el repositorio desde GitHub:

sudo mkdir -p /var/www/tienda
sudo chown -R vboxuser:vboxuser /var/www/tienda
cd /var/www/tienda
git clone https://github.com/USUARIO/tienda-virtualhost.git .

![Captura 1: Proceso git clone en Ubuntu Server](capturas/captura2.1Real.png)

---

## 4. Captura de la estructura de directorios de la web en Ubuntu

Se verificó que todos los ficheros de la web (`index.html`, `css/`, `js/`, `img/`, `README.md`) y el repositorio `.git` estuvieran ubicados directamente en `/var/www/tienda`, aplicando permisos `755` a directorios y `644` a archivos:

ls -la /var/www/tienda
find /var/www/tienda -type d -exec chmod 755 {} +
find /var/www/tienda -type f -exec chmod 644 {} +

![Captura 2: Estructura de directorios y permisos en /var/www/tienda](capturas/captura2.1.png)

---

## 5. Configuración del Virtual Host utilizado

Se creó el fichero de configuración `/etc/apache2/sites-available/tienda.local.conf` apuntando `DocumentRoot` a `/var/www/tienda`:

<VirtualHost *:80>
    ServerName tienda.local
    ServerAlias www.tienda.local
    DocumentRoot /var/www/tienda

    <Directory /var/www/tienda>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/tienda_error.log
    CustomLog ${APACHE_LOG_DIR}/tienda_access.log combined
</VirtualHost>

Activación del sitio y recarga de Apache:

sudo a2ensite tienda.local.conf
sudo apache2ctl configtest
sudo systemctl reload apache2

Resolución de nombres configurada en el equipo cliente Windows (`C:\Windows\System32\drivers\etc\hosts`):

192.168.56.101 tienda.local www.tienda.local

---

## 6. Captura de la web funcionando en el navegador de Windows

Tras actualizar el título en `index.html` con las siglas personales ("Tienda Demo: tecnología y accesorios para tu día a día. Ejemplo [TUS_SIGLAS]") y desplegar los cambios en el servidor, se comprobó el funcionamiento desde el navegador de Windows accediendo a `http://tienda.local`:

![Captura 3: Tienda Demo funcionando en http://tienda.local con el título actualizado](capturas/captura2.3.png)

---

## 7. Evidencia de una actualización mediante `git pull`

Después de realizar el `git commit` y `git push` desde Windows con la modificación del título, se descargó la actualización en el servidor de producción ejecutando `git pull` dentro de `/var/www/tienda`:

cd /var/www/tienda
git pull

![Captura 4: Ejecución de git pull en /var/www/tienda mostrando la actualización](capturas/captura2.2.png)

---

## 8. Explicación de las incidencias encontradas y cómo se han solucionado

1. **Error al subir los archivos iniciales a GitHub (`failed to push some refs` / `couldn't find remote ref main`):**
   - **Causa:** Al inicializar el repositorio localmente en Windows con `git init` y enlazarlo con un repositorio recién creado en GitHub sin commits previos, la rama remota `main` aún no existía al intentar sincronizar historiales.
   - **Solución:** Se verificó el nombre de la rama local con `git branch` y se realizó la subida inicial directamente mediante `git push -u origin main`, creando la rama remota y sincronizando los archivos iniciales.

2. **Error `fatal: not a git repository (or any of the parent directories): .git` al ejecutar `git pull` en Ubuntu:**
   - **Causa:** Al ejecutar `git clone` dentro de `/var/www/tienda` sin indicar `.` al final del comando, Git creó una subcarpeta llamada `tienda-virtualhost` dentro de `/var/www/tienda`, dejando el directorio raíz `/var/www/tienda` sin carpeta `.git`.
   - **Solución:** Se movió todo el contenido de `/var/www/tienda/tienda-virtualhost` (incluidos los archivos ocultos como `.git`) a `/var/www/tienda` mediante `mv tienda-virtualhost/* tienda-virtualhost/.[!.]* .`, se eliminó la subcarpeta vacía con `rmdir tienda-virtualhost` y se reaplicaron los permisos (`755` y `644`), permitiendo ejecutar `git pull` directamente en `/var/www/tienda`.