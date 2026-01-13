# APP_Bot_Teams_ExtraSettings

# 🔐 Permisos y Configuración Completa para Teams Bot

## ❌ Problema: "No tienes permiso para usar esta aplicación aquí"

Este error ocurre cuando:
1. ❌ Faltan permisos en Azure AD App Registration
2. ❌ No se ha dado consentimiento administrativo
3. ❌ La app no está configurada correctamente en Teams Admin Center
4. ❌ El manifest.json de Teams no está correctamente configurado
5. ❌ La app no está instalada/publicada en el tenant

---

## 📋 PARTE 1: Permisos en Azure AD (App Registration)

### Paso 1.1: Permisos de Microsoft Graph

Tu App Registration necesita estos permisos **MÍNIMOS** para un bot básico de Teams:

#### **API Permissions → Microsoft Graph → Application Permissions**

```
✅ User.Read.All
   - Permite al bot leer información básica de usuarios

✅ TeamsAppInstallation.ReadWriteSelfForUser.All (opcional)
   - Permite al bot instalarse proactivamente para usuarios
```

#### **API Permissions → Microsoft Graph → Delegated Permissions**

```
✅ offline_access
   - Mantiene sesión del usuario

✅ openid
   - Información básica de identidad

✅ profile
   - Información de perfil del usuario

✅ User.Read
   - Leer perfil del usuario actual
```

### Paso 1.2: Cómo Agregar los Permisos

```powershell
# 1. Obtener el APP_ID de tu App Registration
az ad app list --display-name "Teams AI Foundry Bot" --query "[0].appId" -o tsv

# 2. Guardar en variable
$APP_ID = "TU_APP_ID_AQUI"

# 3. Agregar permiso User.Read.All (Application Permission)
# Microsoft Graph API ID: 00000003-0000-0000-c000-000000000000
# User.Read.All Permission ID: df021288-bdef-4463-88db-98f22de89214

az ad app permission add `
    --id $APP_ID `
    --api 00000003-0000-0000-c000-000000000000 `
    --api-permissions df021288-bdef-4463-88db-98f22de89214=Role

# 4. Agregar permiso offline_access (Delegated)
# offline_access Permission ID: 7427e0e9-2fba-42fe-b0c0-848c9e6a8182

az ad app permission add `
    --id $APP_ID `
    --api 00000003-0000-0000-c000-000000000000 `
    --api-permissions 7427e0e9-2fba-42fe-b0c0-848c9e6a8182=Scope

# 5. Agregar permiso openid (Delegated)
# openid Permission ID: 37f7f235-527c-4136-accd-4a02d197296e

az ad app permission add `
    --id $APP_ID `
    --api 00000003-0000-0000-c000-000000000000 `
    --api-permissions 37f7f235-527c-4136-accd-4a02d197296e=Scope

# 6. Agregar permiso profile (Delegated)
# profile Permission ID: 14dad69e-099b-42c9-810b-d002981feec1

az ad app permission add `
    --id $APP_ID `
    --api 00000003-0000-0000-c000-000000000000 `
    --api-permissions 14dad69e-099b-42c9-810b-d002981feec1=Scope

# 7. Agregar permiso User.Read (Delegated)
# User.Read Permission ID: e1fe6dd8-ba31-4d61-89e7-88639da4683d

az ad app permission add `
    --id $APP_ID `
    --api 00000003-0000-0000-c000-000000000000 `
    --api-permissions e1fe6dd8-ba31-4d61-89e7-88639da4683d=Scope
```

### Paso 1.3: ⭐ **CRÍTICO** - Dar Consentimiento Administrativo

**Después de agregar los permisos, DEBES dar consentimiento administrativo:**

```powershell
# Dar consentimiento administrativo a TODOS los permisos
az ad app permission admin-consent --id $APP_ID
```

**O mediante el Portal de Azure:**

1. Ve a **Azure Portal** → **Azure Active Directory** → **App registrations**
2. Busca tu app: **Teams AI Foundry Bot**
3. Click en **API permissions**
4. Click en **"Grant admin consent for [Your Organization]"** 
5. Confirma haciendo click en **"Yes"**

✅ **Todos los permisos deben mostrar una marca verde de verificación en la columna "Status"**

---

## 📋 PARTE 2: Configurar Redirect URIs (Importante para SSO)

```powershell
# Agregar Redirect URI para el bot
az ad app update `
    --id $APP_ID `
    --web-redirect-uris "https://token.botframework.com/.auth/web/redirect"
```

**O mediante el Portal:**

1. Ve a **App registrations** → Tu app → **Authentication**
2. En **Platform configurations** → Click **Add a platform**
3. Selecciona **Web**
4. Agrega estas URIs:
   ```
   https://token.botframework.com/.auth/web/redirect
   https://YOUR_BOT_NAME.azurewebsites.net/api/messages
   ```
5. Marca las casillas:
   - ✅ Access tokens (used for implicit flows)
   - ✅ ID tokens (used for implicit and hybrid flows)

---

## 📋 PARTE 3: Configurar Application ID URI

```powershell
# Configurar Application ID URI
az ad app update `
    --id $APP_ID `
    --identifier-uris "api://botid-$APP_ID"
```

**Formato esperado:**
```
api://botid-{TU_APP_ID}
```

Por ejemplo:
```
api://botid-12345678-1234-1234-1234-123456789abc
```

---

## 📋 PARTE 4: Crear y Configurar Teams App Manifest

### Estructura del Manifest (manifest.json)

```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/teams/v1.24/MicrosoftTeams.schema.json",
  "manifestVersion": "1.24",
  "version": "1.0.0",
  "id": "TU_APP_ID_AQUI",
  "packageName": "com.tuempresa.jarochat",
  "developer": {
    "name": "Tu Empresa",
    "websiteUrl": "https://www.tuempresa.com",
    "privacyUrl": "https://www.tuempresa.com/privacy",
    "termsOfUseUrl": "https://www.tuempresa.com/terms"
  },
  "name": {
    "short": "JaroChat AI",
    "full": "JaroChat AI Assistant - Azure AI Foundry Bot"
  },
  "description": {
    "short": "Bot inteligente con Azure AI",
    "full": "Bot inteligente para Microsoft Teams potenciado por Azure AI Foundry y GPT-4"
  },
  "icons": {
    "outline": "outline.png",
    "color": "color.png"
  },
  "accentColor": "#60A5FA",
  "bots": [
    {
      "botId": "TU_APP_ID_AQUI",
      "scopes": [
        "personal",
        "team",
        "groupchat"
      ],
      "supportsFiles": false,
      "isNotificationOnly": false,
      "commandLists": [
        {
          "scopes": [
            "personal",
            "team",
            "groupchat"
          ],
          "commands": [
            {
              "title": "help",
              "description": "Muestra comandos disponibles"
            },
            {
              "title": "about",
              "description": "Información sobre el bot"
            }
          ]
        }
      ]
    }
  ],
  "permissions": [
    "identity",
    "messageTeamMembers"
  ],
  "validDomains": [
    "token.botframework.com",
    "*.azurewebsites.net"
  ],
  "webApplicationInfo": {
    "id": "TU_APP_ID_AQUI",
    "resource": "api://botid-TU_APP_ID_AQUI"
  }
}
```

### Iconos Requeridos

Necesitas dos archivos de imagen PNG:

1. **color.png**: 192x192 px, fondo de color
2. **outline.png**: 32x32 px, fondo transparente

### Crear el App Package (ZIP)

```
teams-app-package.zip
│
├── manifest.json
├── color.png (192x192)
└── outline.png (32x32)
```

**Comando para crear el ZIP:**

```powershell
# Crear directorio para el package
New-Item -ItemType Directory -Force -Path ".\teams-app-package"

# Copiar archivos
Copy-Item "manifest.json" -Destination ".\teams-app-package\"
Copy-Item "color.png" -Destination ".\teams-app-package\"
Copy-Item "outline.png" -Destination ".\teams-app-package\"

# Crear ZIP
Compress-Archive -Path ".\teams-app-package\*" -DestinationPath ".\teams-app.zip" -Force
```

---

## 📋 PARTE 5: Publicar/Instalar la App en Teams

### Opción A: Subir Manualmente (Para Testing)

1. Abre **Microsoft Teams**
2. Ve a **Apps** (en la barra lateral izquierda)
3. Click en **"Manage your apps"** (parte inferior)
4. Click en **"Upload an app"** → **"Upload a custom app"**
5. Selecciona tu archivo **teams-app.zip**
6. Click en **"Add"** para instalarlo en alcance personal

⚠️ **IMPORTANTE:** Tu organización debe permitir la carga de apps personalizadas.

### Opción B: Publicar en el App Catalog de la Organización

**Para que todos en tu organización puedan instalar el bot:**

1. Ve a **Teams Admin Center**: https://admin.teams.microsoft.com
2. Login con cuenta de administrador
3. Ve a **Teams apps** → **Manage apps**
4. Click en **"Upload new app"**
5. Sube tu **teams-app.zip**
6. Configura políticas de permisos si es necesario

---

## 📋 PARTE 6: Verificar Políticas de Teams Admin

### 6.1: Verificar que Custom Apps estén permitidas

```
Teams Admin Center → Teams apps → Setup policies
```

Asegúrate de que:
- ✅ **Upload custom apps** está **ACTIVADO**
- ✅ Tu app está en la lista de apps permitidas

### 6.2: Verificar App Permission Policies

```
Teams Admin Center → Teams apps → Permission policies
```

Asegúrate de que:
- ✅ La política aplicada a los usuarios permite **"Allow all apps"**
- ✅ O tu bot está específicamente permitido en **"Allowed apps"**

---

## 🔍 VERIFICACIÓN Y TROUBLESHOOTING

### Checklist de Verificación

```powershell
# 1. Verificar que la App Registration existe
az ad app show --id $APP_ID

# 2. Verificar permisos configurados
az ad app permission list --id $APP_ID

# 3. Verificar Azure Bot existe
az bot show --name jarochat-teams-bot --resource-group jarochatAIdemoteam

# 4. Verificar canal de Teams habilitado
az bot msteams show --name jarochat-teams-bot --resource-group jarochatAIdemoteam
```

### Errores Comunes y Soluciones

| Error | Causa | Solución |
|-------|-------|----------|
| "No tienes permiso" | Falta consentimiento admin | `az ad app permission admin-consent --id $APP_ID` |
| "App not found" | App no está en el tenant | Publicar app en Teams Admin Center |
| "Invalid manifest" | Manifest mal formado | Validar JSON con Developer Portal |
| "Bot not responding" | Endpoint incorrecto | Verificar Messaging Endpoint en Azure Bot |

---

## 📚 DOCUMENTACIÓN OFICIAL DE MICROSOFT

### Documentación Principal

1. **Registro de Bots en Azure:**
   - https://learn.microsoft.com/en-us/azure/bot-service/bot-service-quickstart-registration

2. **Permisos de Teams Apps:**
   - https://learn.microsoft.com/en-us/microsoftteams/app-permissions

3. **Microsoft Graph Permissions:**
   - https://learn.microsoft.com/en-us/graph/permissions-reference

4. **Manifest Schema de Teams:**
   - https://learn.microsoft.com/en-us/microsoftteams/platform/resources/schema/manifest-schema

5. **Autenticación de Bots:**
   - https://learn.microsoft.com/en-us/microsoftteams/platform/bots/how-to/authentication/add-authentication

6. **Single Sign-On (SSO) para Bots:**
   - https://learn.microsoft.com/en-us/microsoftteams/platform/bots/how-to/authentication/bot-sso-register-aad

7. **Subir Apps a Teams:**
   - https://learn.microsoft.com/en-us/microsoftteams/platform/concepts/deploy-and-publish/apps-upload

8. **Developer Portal para Teams:**
   - https://dev.teams.microsoft.com/apps
   - https://learn.microsoft.com/en-us/microsoftteams/platform/concepts/build-and-test/manage-your-apps-in-developer-portal

9. **Teams Admin Center:**
   - https://admin.teams.microsoft.com
   - https://learn.microsoft.com/en-us/microsoftteams/manage-apps

10. **Resource-Specific Consent (RSC):**
    - https://learn.microsoft.com/en-us/microsoftteams/platform/graph-api/rsc/resource-specific-consent

11. **Bot Framework Documentation:**
    - https://learn.microsoft.com/en-us/azure/bot-service/

12. **Consentimiento Administrativo:**
    - https://learn.microsoft.com/en-us/entra/identity-platform/v2-admin-consent

---

## 🎯 RESUMEN EJECUTIVO

### Para un Bot Básico de Teams necesitas:

#### ✅ **En Azure AD App Registration:**
1. Permisos de Microsoft Graph (User.Read.All, offline_access, openid, profile, User.Read)
2. Consentimiento administrativo otorgado
3. Redirect URI configurado
4. Application ID URI: `api://botid-{APP_ID}`

#### ✅ **En Azure Bot Service:**
1. Bot creado y configurado
2. Canal de Microsoft Teams habilitado
3. Messaging Endpoint configurado

#### ✅ **En Teams:**
1. Manifest.json correctamente configurado
2. App package creado (ZIP con manifest + iconos)
3. App subida a Teams o publicada en App Catalog
4. Políticas de Teams que permiten la app

#### ✅ **Permisos Administrativos:**
1. Consentimiento administrativo en Azure AD
2. App permitida en Teams Admin Center

---

## 🚀 SCRIPT AUTOMATIZADO

Ver archivo: `configure_teams_bot_permissions.ps1`

Este script automatiza todos los pasos de configuración de permisos.

---

## 📞 Soporte Adicional

Si después de seguir esta guía sigues teniendo problemas:

1. **Verifica los logs del bot** en Azure Portal
2. **Usa Bot Framework Emulator** para testing local
3. **Consulta Teams Admin Center** para ver el estado de la app
4. **Revisa Azure AD Audit Logs** para ver problemas de autenticación

### Contactos Útiles:
- **Azure Support:** https://azure.microsoft.com/support/
- **Microsoft Teams Developer Community:** https://aka.ms/TeamsDeveloper
- **Bot Framework GitHub:** https://github.com/microsoft/botframework-sdk

---

**Última actualización:** Enero 2026
**Versión:** 1.0
