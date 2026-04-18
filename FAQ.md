# ❓ Preguntas Frecuentes (FAQ)

Esta sección cubre dudas sobre ElevenToolbox, su funcionamiento interno y su interacción con Windows 11

## ¿Es seguro usar ElevenToolbox?
Sí. Los tweaks están diseñados para ser seguros y reversibles.

## ¿Necesito conocimientos avanzados?
No. La interfaz está pensada para cualquier usuario.

## ¿Puedo romper Windows?
No si usas los tweaks recomendados.

## ¿Puedo añadir mis propias apps?
Sí. El catálogo es totalmente editable.

## ¿Funciona en Windows 10?
No está diseñado para ello, pero algunos módulos podrían funcionar.

## 🔧 ¿Qué tweaks son seguros y cuáles requieren más precaución?

### 🟦 Esenciales (100% seguros)
- Limpieza de temporales  
- Optimización básica de servicios  
- Mostrar extensiones de archivo  
- Activar NumLock  
- Limpieza de caché de Windows Update  
- Ajustes de energía no invasivos  

Estos tweaks no afectan a la estabilidad del sistema.

---

### 🟧 Avanzados (requieren entender lo que hacen)
- Desactivar telemetría  
- Ajustes de red (TCP, latencia, QoS)  
- Desactivar servicios no críticos  
- Ajustes de privacidad profundos  

Son seguros, pero pueden cambiar el comportamiento del sistema.

---

### 🟥 Extra (solo para usuarios expertos)
- Tweaks que modifican políticas del sistema  
- Cambios en servicios sensibles  
- Ajustes agresivos de rendimiento  
- Modificaciones profundas del registro  

Estos tweaks pueden mejorar mucho el rendimiento, pero deben usarse con criterio.
De todas formas, todas nuestras optimizaciones están probadas y todas funcionan perfectamente


## ⚙️ ¿Qué pasa si cierro ElevenToolbox mientras instala aplicaciones?
Winget sigue instalando en segundo plano.
Lo único que pierdes es el registro visual dentro de la app

## 🛡 ¿Por qué pide permisos de administrador?
Porque Winget, los tweaks del sistema y los cambios en servicios necesitan elevación para funcionar correctamente

## 🧱 ¿Puedo usar ElevenToolbox en máquinas virtuales?
Si, siempre y cuando ElevenToolbox se vaya a ejecutar en Windows 11 de 64 bits

## 🧬 ¿Qué hace exactamente el modo automático del optimizador?
- Aplica tweaks **Esenciales**
- Aplica algunos **Avanzados seguros**
- Limpia archivos temporales
- Optimiza servicios básicos
- Ajusta energía
- No toca tweaks Extra

## 🧯 ¿Cómo restauro los cambios si algo no me gusta?
De momento, la función de restaurar los cambios no está implementada, pero si abres un _issue_ en github, te pasamos el restaurador de cambios

## 🔐 ¿Por qué el activador HWID está separado?
Para evitar
- Integrarlo directamente en la interfaz
- Problemas con antivirus
- Riesgos legales
- Modificar archivos internos
ElevenToolbox **solo lo lanza**, no lo modifica

## 🛡 ¿Cómo desactivar temporalmente Windows Defender en Windows 11?
⚠️ **Advertencia:** Desactivar Defender reduce la protección del sistema.
Úsalo solo temporalmente y vuelve a activarlo después

### Método 1 - Desactivar protección en tiempo real (recomendado)
1. Abre **Configuración**
2. Ve a: **Privacidad y seguridad → Seguridad de Windows**
3. Entra en **Protección contra virus y amenazas**
4. Pulsa **Administración configuración**
5. Desactiva:
  - Protección en tiempo real
  - Protección basada en la nube
  - Envío automático de muestras
 Esto desactiva Defender temporalmente
## Método 2 - Desactivar Defender desde PowerShell (Temporal)
Ejecuta Powershell como administrador y usa:
```powershell
   Set-MpPreference -DisableRealtimeMonitoring $true

Para volver a activarlo:

```powershell
   Set-MpPreference -DisableRealtimeMonitoring $false