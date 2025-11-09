# 🎯 GUÍA PASO A PASO - Implementación Veracode

## SecureApp-Demo (Java/Maven) + devsecops-scanner

---

## 📋 Resumen Ejecutivo

**Tiempo estimado:** 45 minutos  
**Modo:** MOCK (sin credenciales)  
**Objetivo:** Pipeline funcional con Veracode simulado

---

## 🗂️ FASE 1: Configurar Repositorio Central (devsecops-scanner)

### ✅ Prerequisito Completado:
- [x] Proyecto `devsecops-scanner` creado
- [x] Repositorio `veracode-templates` creado

---

### 📂 **Paso 1.1: Subir Archivos al Repo veracode-templates**

**Proyecto:** `devsecops-scanner`  
**Repositorio:** `veracode-templates`

#### **Archivos a crear:**

```
veracode-templates/
├── README.md                          ← CREAR
├── java/
│   ├── veracode-sast-java.yml        ← CREAR
│   └── veracode-sca-java.yml         ← CREAR
└── (otros lenguajes en el futuro)
```

#### **Acciones:**

**1.1.1. Crear archivo: README.md**

📁 **Ubicación:** `veracode-templates/README.md`  
📄 **Contenido:** Copiar desde:
```
/outputs/PASO-A-PASO/devsecops-scanner/veracode-templates/README.md
```

**Cómo crear:**
```bash
# En Azure DevOps:
1. Ir a: devsecops-scanner → veracode-templates → Files
2. Click en "New" → "File"
3. Name: README.md
4. Copiar contenido del archivo generado
5. Commit: "Add README with documentation"
```

---

**1.1.2. Crear directorio: java/**

📁 **Ubicación:** `veracode-templates/java/`

**Cómo crear:**
```bash
# En Azure DevOps:
1. Ir a: veracode-templates → Files
2. Click en "New" → "Folder"
3. Name: java
4. Create placeholder: .gitkeep
5. Commit
```

---

**1.1.3. Crear archivo: java/veracode-sast-java.yml**

📁 **Ubicación:** `veracode-templates/java/veracode-sast-java.yml`  
📄 **Contenido:** Copiar desde:
```
/outputs/PASO-A-PASO/devsecops-scanner/veracode-templates/java/veracode-sast-java.yml
```

**Cómo crear:**
```bash
# En Azure DevOps:
1. Ir a: veracode-templates → java → Files
2. Click en "New" → "File"
3. Name: veracode-sast-java.yml
4. Copiar contenido del archivo generado
5. Commit: "Add Veracode SAST template for Java"
```

---

**1.1.4. Crear archivo: java/veracode-sca-java.yml**

📁 **Ubicación:** `veracode-templates/java/veracode-sca-java.yml`  
📄 **Contenido:** Copiar desde:
```
/outputs/PASO-A-PASO/devsecops-scanner/veracode-templates/java/veracode-sca-java.yml
```

**Cómo crear:**
```bash
# En Azure DevOps:
1. Ir a: veracode-templates → java → Files
2. Click en "New" → "File"
3. Name: veracode-sca-java.yml
4. Copiar contenido del archivo generado
5. Commit: "Add Veracode SCA template for Java"
```

---

### ✅ **Checkpoint 1:**

Verificar que `veracode-templates` tiene esta estructura:

```
veracode-templates/
├── README.md                      ✓
└── java/
    ├── veracode-sast-java.yml    ✓
    └── veracode-sca-java.yml     ✓
```

---

## 🗂️ FASE 2: Modificar SecureApp-Demo

**Proyecto:** (tu proyecto actual)  
**Repositorio:** `SecureApp-Demo`

---

### 📂 **Paso 2.1: Actualizar .pipelines/build-stage.yml**

📁 **Ubicación:** `SecureApp-Demo/.pipelines/build-stage.yml`  
🔧 **Acción:** **REEMPLAZAR** contenido completo

📄 **Contenido nuevo:** Copiar desde:
```
/outputs/PASO-A-PASO/SecureApp-Demo/.pipelines/build-stage.yml
```

**Cómo actualizar:**
```bash
# En Azure DevOps:
1. Ir a: SecureApp-Demo → .pipelines → build-stage.yml
2. Click en "Edit"
3. BORRAR todo el contenido actual
4. PEGAR contenido del nuevo archivo
5. Commit: "Update build-stage.yml with artifact publishing"
```

**📌 Cambios clave:**
- ✅ Agrega `PublishPipelineArtifact` (publica target/ como "maven-build")
- ✅ Mejora logging y verificación
- ✅ Compatible con templates de Veracode

---

### 📂 **Paso 2.2: Actualizar .pipelines/security-stage.yml**

📁 **Ubicación:** `SecureApp-Demo/.pipelines/security-stage.yml`  
🔧 **Acción:** **REEMPLAZAR** contenido completo

📄 **Contenido nuevo:** Copiar desde:
```
/outputs/PASO-A-PASO/SecureApp-Demo/.pipelines/security-stage.yml
```

**Cómo actualizar:**
```bash
# En Azure DevOps:
1. Ir a: SecureApp-Demo → .pipelines → security-stage.yml
2. Click en "Edit"
3. BORRAR todo el contenido actual
4. PEGAR contenido del nuevo archivo
5. Commit: "Update security-stage.yml to use Veracode templates"
```

**📌 Cambios clave:**
- ✅ Llama a `veracode-sast-java.yml@veracode_templates`
- ✅ Llama a `veracode-sca-java.yml@veracode_templates`
- ✅ Ambos en modo mock (mockMode: true)

---

### 📂 **Paso 2.3: Actualizar azure-pipelines.yml**

📁 **Ubicación:** `SecureApp-Demo/azure-pipelines.yml`  
🔧 **Acción:** **REEMPLAZAR** contenido completo

📄 **Contenido nuevo:** Copiar desde:
```
/outputs/PASO-A-PASO/SecureApp-Demo/azure-pipelines.yml
```

**Cómo actualizar:**
```bash
# En Azure DevOps:
1. Ir a: SecureApp-Demo → azure-pipelines.yml (raíz)
2. Click en "Edit"
3. BORRAR todo el contenido actual
4. PEGAR contenido del nuevo archivo
5. Commit: "Update pipeline with Veracode integration"
```

**📌 Cambios clave:**
- ✅ Agrega `resources` para referenciar veracode-templates
- ✅ Variable `appName` definida
- ✅ Comments extensivos sobre configuración

---

### ✅ **Checkpoint 2:**

Verificar que `SecureApp-Demo` tiene esta estructura:

```
SecureApp-Demo/
├── azure-pipelines.yml              ✓ ACTUALIZADO
├── .pipelines/
│   ├── build-stage.yml              ✓ ACTUALIZADO
│   └── security-stage.yml           ✓ ACTUALIZADO
├── pom.xml                          ✓ (sin cambios)
└── src/                             ✓ (sin cambios)
```

---

## 🗂️ FASE 3: Testing (Modo Mock - Sin Credenciales)

### 📂 **Paso 3.1: Ejecutar el Pipeline**

**Cómo ejecutar:**

```bash
# Opción A: Push automático (si ya hiciste commits)
1. Los commits anteriores ya deben haber activado el pipeline
2. Ir a: Azure DevOps → Pipelines → SecureApp-Demo

# Opción B: Ejecución manual
1. Ir a: Azure DevOps → Pipelines → SecureApp-Demo
2. Click en "Run pipeline"
3. Seleccionar rama: develop o feature/test
4. Click "Run"
```

---

### 📂 **Paso 3.2: Verificar Ejecución**

**Qué esperar ver:**

```
Pipeline: SecureApp-Demo
├── Stage: Build (🔨)
│   └── Job: MavenBuild
│       ├─ ✅ Setup Java 11
│       ├─ ✅ Maven Clean Package
│       ├─ ✅ Verify Build Output
│       └─ ✅ Publish Build Artifacts
│
└── Stage: Security (🔒)
    ├── Job: VeracodeSCA
    │   └─ ✅ Veracode SCA Scan (MOCK)
    │       • Logs muestran: "Running in MOCK mode"
    │       • Muestra vulnerabilidades simuladas
    │       • Retorna success
    │
    └── Job: VeracodeSAST
        └─ ✅ Veracode SAST Scan (MOCK)
            • Logs muestran: "Running in MOCK mode"
            • Muestra flaws simulados
            • Retorna success
```

---

### 📂 **Paso 3.3: Revisar Logs**

**Cómo ver logs detallados:**

```bash
1. Click en el job "VeracodeSCA"
2. Click en el step "Veracode SCA Scan (MOCK)"
3. Ver output:
   ========================================
   📦 Veracode SCA - MOCK MODE
   ========================================
   
   ℹ️  Running in MOCK mode (no credentials required)
   
   Application: SecureApp-Demo
   ...
   ✅ Veracode SCA scan completed successfully (mock)

4. Repetir para "VeracodeSAST"
```

---

### ✅ **Checkpoint 3:**

Verificar que:
- [ ] Pipeline ejecuta completamente
- [ ] Stage Build pasa (✅)
- [ ] Stage Security pasa (✅)
- [ ] Logs muestran "MOCK MODE"
- [ ] No hay errores de "template not found"

---

## 🗂️ FASE 4: Activar Modo Real (Cuando tengas credenciales)

### 📂 **Paso 4.1: Solicitar Credenciales**

**Contactar:**
- Security Team: security-team@empresa.com
- Slack: #security-requests

**Solicitar:**
```
Asunto: Solicitud de credenciales Veracode para SecureApp-Demo

Hola Security Team,

Solicito credenciales de Veracode para integrar en el pipeline 
del proyecto SecureApp-Demo (Java/Maven).

Credenciales necesarias:
- VERACODE_API_ID
- VERACODE_API_KEY  
- VERACODE_SCA_TOKEN

Proyecto: SecureApp-Demo
Responsable: [Tu nombre]
Propósito: Integración CI/CD con análisis de seguridad

Gracias,
[Tu nombre]
```

---

### 📂 **Paso 4.2: Crear Variable Group**

**Cómo crear:**

```bash
1. Azure DevOps → Project Settings
2. Pipelines → Library
3. Click "+ Variable group"
4. Name: veracode-credentials
5. Description: Veracode API credentials for security scans
6. Add variable:
   Name: VERACODE_API_ID
   Value: [valor recibido]
   🔒 Click en el candado (marcar como Secret)
7. Add variable:
   Name: VERACODE_API_KEY
   Value: [valor recibido]
   🔒 Click en el candado (marcar como Secret)
8. Add variable:
   Name: VERACODE_SCA_TOKEN
   Value: [valor recibido]
   🔒 Click en el candado (marcar como Secret)
9. Click "Save"
10. Permissions → Grant access to all pipelines (checkbox)
```

---

### 📂 **Paso 4.3: Crear Service Connection**

**Cómo crear:**

```bash
1. Azure DevOps → Project Settings
2. Service connections
3. Click "New service connection"
4. Buscar y seleccionar: "Veracode"
5. Connection name: VeracodeConnection (nombre exacto)
6. API ID: $(VERACODE_API_ID)
7. API Key: $(VERACODE_API_KEY)
8. ✅ Grant access permission to all pipelines
9. Click "Save"
```

---

### 📂 **Paso 4.4: Activar en Pipeline**

**4.4.1. Editar: azure-pipelines.yml**

```yaml
# CAMBIO 1: Descomentar Variable Group
variables:
  - group: veracode-credentials  # ← DESCOMENTAR esta línea
  
  - name: MAVEN_CACHE_FOLDER
    value: $(Pipeline.Workspace)/.m2/repository
  ...
```

**4.4.2. Editar: .pipelines/security-stage.yml**

```yaml
# CAMBIO 2: Desactivar modo mock en SCA
- template: ../java/veracode-sca-java.yml@veracode_templates
  parameters:
    appName: 'SecureApp-Demo'
    mockMode: false  # ← CAMBIAR true → false
    ...

# CAMBIO 3: Desactivar modo mock en SAST
- template: ../java/veracode-sast-java.yml@veracode_templates
  parameters:
    appName: 'SecureApp-Demo'
    artifactName: 'maven-build'
    mockMode: false  # ← CAMBIAR true → false
    ...
```

**Commit:**
```
git commit -m "Enable Veracode real scanning mode"
git push
```

---

### 📂 **Paso 4.5: Ejecutar con Modo Real**

**Cómo ejecutar:**

```bash
1. Azure DevOps → Pipelines → SecureApp-Demo
2. Click "Run pipeline"
3. Branch: develop
4. Click "Run"
```

**Qué esperar:**
- Stage Build pasa igual
- Stage Security ahora conecta con Veracode real
- Logs NO mostrarán "MOCK MODE"
- Scan tarda 15-30 minutos (SAST)
- Scan tarda 2-5 minutos (SCA)

---

## ✅ **CHECKLIST COMPLETO**

### **Fase 1: Repositorio Central**
- [ ] Proyecto devsecops-scanner creado
- [ ] Repositorio veracode-templates creado
- [ ] README.md subido
- [ ] java/veracode-sast-java.yml subido
- [ ] java/veracode-sca-java.yml subido

### **Fase 2: SecureApp-Demo**
- [ ] azure-pipelines.yml actualizado
- [ ] .pipelines/build-stage.yml actualizado
- [ ] .pipelines/security-stage.yml actualizado
- [ ] Commits realizados

### **Fase 3: Testing Mock**
- [ ] Pipeline ejecutado
- [ ] Stage Build pasa
- [ ] Stage Security pasa
- [ ] Logs revisados (mock mode)

### **Fase 4: Modo Real (cuando tengas credenciales)**
- [ ] Credenciales solicitadas
- [ ] Variable Group creado
- [ ] Service Connection creado
- [ ] mockMode cambiado a false
- [ ] Variable Group descomentado
- [ ] Pipeline ejecutado en modo real
- [ ] Scans completan exitosamente

---

## 🎯 RESUMEN DE ARCHIVOS

### **Crear en devsecops-scanner/veracode-templates:**
```
README.md
java/
├── veracode-sast-java.yml
└── veracode-sca-java.yml
```

### **Modificar en SecureApp-Demo:**
```
azure-pipelines.yml              (REEMPLAZAR)
.pipelines/
├── build-stage.yml              (REEMPLAZAR)
└── security-stage.yml           (REEMPLAZAR)
```

---

## 📞 Soporte

**Dudas sobre:**
- **Templates:** #devsecops-support
- **Credenciales:** security-team@empresa.com
- **Pipeline errors:** devops@empresa.com

---

**Tiempo total estimado:** 45 minutos (modo mock)  
**Estado:** ✅ Listo para implementar  
**Última actualización:** 2025