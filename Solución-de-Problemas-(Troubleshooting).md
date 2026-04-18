# 🛠 Solución de Problemas (Troubleshooting)

Aquí encontrarás soluciones a los problemas más comunes al usar ElevenToolbox.

---

## ❗ El script no se abre o se cierra inmediatamente
**Causa:** PowerShell bloquea scripts externos.  
**Solución:**

1. Abre PowerShell como administrador.
2. Ejecuta:
   ```powershell
   Set-ExecutionPolicy RemoteSigned
## ❗ Winget no funciona o no instala aplicaciones
**Causa:** Winget no está actualizado o no está instalado
**Solución:**

1. Abre Microsoft Store
2. Busca **App Installer**
3. Actualízalo
## ❗ El tema claro/oscuro no cambia automáticamete
**Causa:** Windows no está configurado para cambiar el tema
**Solución:**

1. Configuración → Personalización → Colores
2. Activa _Modo claro_ o _Modo oscuro_
3. ElevenToolbox detectará el cambio automáticamente
## ❗ El gestor de arranque no muestra nada
**Causa:** No hay elementos en HKCU/HKLM o la carpeta Startup está vacía
**Solución:** Esto es normal si no tienes programas configurados para iniciar con Windows
## ❗ El activador no se abre
**Causa:** El antivirus lo bloquea
**Solución:** Desactiva temporalmente el antivirus
---
Si tu problema no aparece aquí, abre un **Issue** en GitHub
--
## Como desactivar el antivirus
1. Vamos a inicio y buscamos _Seguridad de Windows_![alt](url)
2. Entramos en _Protección antivirus y contra amenazas_![alt](url)