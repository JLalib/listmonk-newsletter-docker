# Listmonk en Docker - Sistema de Newsletter Autohospedado

![Listmonk Logo](https://raw.githubusercontent.com/knadh/listmonk/master/assets/logo.png)

Gestiona tus listas de correo, envía campañas profesionales y mantén el control total de tus datos con Docker.

## 📧 ¿Qué es Listmonk?

Listmonk es un sistema de gestión de newsletters y listas de correo autohospedado, gratuito y de código abierto. A diferencia de servicios comerciales como Mailchimp o Sendinblue, Listmonk te permite mantener el control total sobre tus datos de suscriptores y no tiene límites de envíos ni costes recurrentes.

Desarrollado en Go y con una interfaz moderna en Vue.js, Listmonk es extremadamente eficiente: puede enviar millones de correos con un consumo mínimo de recursos. Todo empaquetado en un único binario que se ejecuta en Docker con PostgreSQL como base de datos.

## 📋 Características principales

- **Listas ilimitadas**: Gestiona millones de suscriptores en múltiples listas con opt-in simple o doble.
- **Analíticas integradas**: Visualiza rendimiento de campañas, rebotes, clics y más directamente en el panel.
- **Editor visual**: Crea templates con drag-and-drop, WYSIWYG, Markdown o HTML puro.
- **Alto rendimiento**: Multi-thread con soporte multi-SMTP. Envía millones de correos con RAM mínima.
- **API completa**: API REST para integrar con tus aplicaciones y enviar correos transaccionales.
- **Privacidad total**: Control granular de privacidad, OIDC SSO, roles y permisos personalizables.

## 📋 Requisitos del sistema

- Docker y Docker Compose instalados en tu servidor
- Al menos 1 GB de RAM disponible (recomendado 2 GB)
- Un servidor SMTP configurado (Gmail, SendGrid, Amazon SES, etc.)
- Puerto 9000 disponible (o el que prefieras configurar)

## 🚀 Instalación rápida

### 1. Crear directorio y descargar compose

```bash
mkdir -p ~/listmonk
cd ~/listmonk
curl -LO https://raw.githubusercontent.com/JLalib/listmonk-newsletter-docker/main/docker-compose.yml
```

### 2. Generar archivo de configuración

Ejecuta el contenedor para generar el archivo `config.toml`:

```bash
docker run --rm -it listmonk/listmonk:latest --new-config > config.toml
```

### 3. Editar la configuración

Abre `config.toml` y configura los parámetros importantes:

```toml
[db]
host = "db"
port = 5432
user = "listmonk"
password = "listmonk"
database = "listmonk"
ssl_mode = "disable"

[app]
address = "0.0.0.0:9000"
admin_username = "admin"
admin_password = "admin123"

[[smtp]]
enabled = true
host = "smtp.gmail.com"
port = 587
auth_protocol = "login"
username = "tu-email@gmail.com"
password = "tu-app-password"
hello_hostname = ""
max_conns = 10
idle_timeout = "15s"
wait_timeout = "5s"
max_msg_retries = 2
tls_enabled = true
tls_skip_verify = false
```

> **Importante**: Si usas Gmail, NO uses tu contraseña normal. Necesitas crear una contraseña de aplicación desde la configuración de seguridad de tu cuenta Google.

### 4. Iniciar los contenedores

```bash
docker compose up -d
docker compose logs -f app
```

### 5. Instalar la base de datos

La primera vez, necesitas ejecutar el instalador de la BD:

```bash
docker compose exec app ./listmonk --install
```

Confirma con `y` cuando te pregunte si quieres continuar.

### 6. Acceder a Listmonk

Abre tu navegador y ve a:

```
http://tu-ip-servidor:90:9000
```

Credenciales por defecto:

- **Usuario**: admin
- **Contraseña**: admin123 (o la que configuraste en config.toml)

> 🔒 **Seguridad**: Cambia la contraseña de administrador inmediatamente después del primer login desde Configuración → Usuarios.

## 📧 Configuración del servidor SMTP

Listmonk necesita un servidor SMTP para enviar correos. Estas son las opciones más comunes:

### Opción 1: Gmail (gratis hasta 500 correos/día)

Perfecto para empezar o newsletters pequeñas. Sigue la guía completa en el [blog de Genbyte](https://genbyte.blogspot.com/2026/04/como-configurar-tu-cuenta-personal.html) para configurar tu cuenta personal de Gmail como servidor SMTP.

### Opción 2: SendGrid (gratis hasta 100 correos/día)

```toml
[[smtp]]
enabled = true
host = "smtp.sendgrid.net"
port = 587
username = "apikey"
password = "TU_SENDGRID_API_KEY"
tls_enabled = true
```

### Opción 3: Amazon SES (muy económico para volumen alto)

```toml
[[smtp]]
enabled = true
host = "email-smtp.us-east-1.amazonaws.com"
port = 587
username = "TU_SMTP_USERNAME"
password = "TU_SMTP_PASSWORD"
tls_enabled = true
```

### Probar la configuración SMTP

Desde el panel de Listmonk:
1. Ve a **Configuración → SMTP**
2. Haz clic en **Probar conexión**
3. Introduce un correo de prueba y envía
4. Verifica que el correo llega correctamente

## 📚 Primeros pasos con Listmonk

### 1. Crear tu primera lista

Ve a **Listas → Nueva lista** y configura:
- **Nombre**: Newsletter principal
- **Tipo**: Pública
- **Opt-in**: Doble (recomendado para cumplir GDPR)
- **Descripción**: Breve descripción de qué recibirán los suscriptores

### 2. Añadir suscriptores

Puedes añadirlos de varias formas:
- **Manualmente**: Suscriptores → Nuevo suscriptor
- **Importar CSV**: Suscriptores → Importar
- **Formulario público**: Configuración → Formularios públicos
- **API**: Integra con tu web o aplicación

### 3. Crear un template

Ve a **Campañas → Templates → Nuevo template**:
- Usa el editor visual drag-and-drop
- O escribe HTML personalizado
- Incluye variables como `{{ .Subscriber.Name }}`
- Añade botón de baja automático con `{{ UnsubscribeURL }}`

### 4. Enviar tu primera campaña

Ve a **Campañas → Nueva campaña**:
- Selecciona las listas destinatarias
- Escribe el asunto del correo
- Elige tu template
- Haz una vista previa y envía un correo de prueba
- Programa o envía inmediatamente

## 🔧 Gestión del contenedor

### Ver logs en tiempo real

```bash
docker compose logs -f app
```

### Reiniciar los servicios

```bash
docker compose restart
```

### Detener Listmonk

```bash
docker compose down
```

### Actualizar a la última versión

```bash
docker compose pull
docker compose up -d
docker compose exec app ./listmonk --upgrade
```

### Backup de la base de datos

```bash
docker compose exec db pg_dump -U listmonk listmonk > listmonk-backup-$(date +%Y%m%d).sql
tar -czf listmonk-data-$(date +%Y%m%d).tar.gz ./data ./config.toml
```

### Restaurar desde backup

```bash
docker compose down
docker compose up -d db
cat listmonk-backup-20260419.sql | docker compose exec -T db psql -U listmonk
docker compose up -d
```

## ✅ Mejores prácticas

- Usa doble opt-in: Protege tu reputación de dominio y cumple GDPR/CAN-SPAM.
- Calienta tu dominio: Si usas un dominio nuevo, empieza con volúmenes bajos y aumenta gradualmente.
- Personaliza los correos: Usa variables como nombre del suscriptor para mejorar engagement.
- Segmenta tus listas: Envía contenido relevante a cada grupo de suscriptores.
- Monitoriza rebotes: Limpia regularmente direcciones con bounce para mantener buena reputación.
- Backups regulares: Automatiza backups diarios de la base de datos y configuración.
- Dominio personalizado: Usa un subdominio dedicado para newsletters (news.tudominio.com).
- Autenticación SPF/DKIM: Configura registros DNS para mejorar deliverability.

## 🛠 Solución de problemas comunes

### Los correos no se envían

- Verifica la configuración SMTP en `config.toml`
- Comprueba que el puerto 587 o 465 está abierto en el firewall
- Revisa los logs: `docker compose logs app`
- Prueba la conexión SMTP desde el panel de Listmonk

### Error de conexión a la base de datos

```bash
docker compose ps db
docker compose logs db
```

### Los correos van a spam

- Configura registros SPF, DKIM y DMARC en tu DNS
- Usa un dominio con buena reputación
- Evita palabras spam en asuntos y contenido
- Incluye siempre enlace de baja funcional
- No compres listas de correos

### La interfaz está lenta

- Aumenta la RAM disponible para el contenedor
- Revisa el uso de CPU: `docker stats`
- Optimiza la base de datos PostgreSQL
- Considera usar un reverse proxy con caché

## 🙏 Créditos

- Proyecto Listmonk: [knadh/listmonk](https://github.com/knadh/listmonk)
- Imagen Docker: [listmonk/listmonk](https://hub.docker.com/r/listmonk/listmonk)
- Tutorial de instalación y configuración: [Genbyte Blog](https://genbyte.blogspot.com/2026/04/como-instalar-y-configurar-listmonk-tu.html) por Genbyte

---

¡Disfruta de tu sistema de newsletter autohospedado y sin límites! Si tienes alguna pregunta o sugerencia, no dudes en abrir un issue en este repositorio.