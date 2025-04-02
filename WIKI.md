# DataTrap - Discord Bot

*Para el uso en otros servidores se deberán hacer cambios, dichos cambios están en el apartado **"Instalación"**.*

## Funcionalidades

A continuación, se describen los comandos disponibles actualmente:

***¡NOTA!** Los comandos están sujetos a cambios constantes.*

- **`serverinfo`**  
  **Parámetros:** Ninguno  
  **Descripción:** Muestra información sobre el servidor.

- **`mentionrole`**  
  **Parámetros:** `role.id` (Requerido)  
  **Descripción:** Menciona un rol específico en el servidor.

- **`feedchannel`**  
  **Parámetros:** `channel.id` (Requerido)  
  **Descripción:** Menciona un canal de feedback específico.

- **`ayudaproyecto`**  
  **Parámetros:** Ninguno  
  **Descripción:** Pide ayuda para tu proyecto.

- **`crearproyecto`**  
  **Parámetros:** `channel.id` `role.id` `user.id` `String` `String` `String` `Attachment` (Requerido)  
  **Descripción:** Crea un canal de proyecto automáticamente (Solo para administradores).

## Requisitos

- **Node.js**  
- **npm**
- **discord.js**

## Instalación

Para instalar el bot en tu servidor de Discord, sigue estos pasos:

1. Clona este repositorio:
   ```bash
   git clone https://github.com/xerranox/dataTrap.git

2. Instala las dependencias:

   - Instala Node.js de su página oficial: https://nodejs.org/es

   - Instala las **API** de discord:
   ```bash
   npm i discord.js @discordjs/rest discord-api-types

3. Configura tu archivo `config.json` con los parámetros necesarios (ver detalles en el archivo de configuración).

4. Ejecuta el bot:
   ```bash
   node .

