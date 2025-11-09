# 🔐 Veracode Templates - devsecops-scanner

## Templates Reutilizables de Veracode para Azure Pipelines

---

## 📁 Estructura

```
veracode-templates/
├── README.md
├── java/
│   ├── veracode-sast-java.yml    ← SAST para Java/Maven
│   └── veracode-sca-java.yml     ← SCA para dependencias Maven
├── nodejs/
│   └── veracode-sca-nodejs.yml   ← SCA para npm (futuro)
└── docs/
    └── java-integration-guide.md
```

---

## 🚀 Uso Rápido - Java/Maven

### **En tu azure-pipelines.yml:**

```yaml
resources:
  repositories:
    - repository: veracode_templates
      type: git
      name: devsecops-scanner/veracode-templates
      ref: main

stages:
  - stage: Security
    jobs:
      # Veracode SAST
      - template: java/veracode-sast-java.yml@veracode_templates
        parameters:
          appName: 'MiApp'
          artifactName: 'maven-build'
          mockMode: true  # false para modo real
      
      # Veracode SCA
      - template: java/veracode-sca-java.yml@veracode_templates
        parameters:
          appName: 'MiApp'
          mockMode: true  # false para modo real
```

---

## 🧪 Modo Mock (Sin Credenciales)

Todos los templates soportan **mockMode** para testing:

```yaml
mockMode: true   # Simula scan, retorna success
mockMode: false  # Ejecuta scan real con Veracode
```

**Ventajas del modo mock:**
- ✅ Validar estructura del pipeline
- ✅ Testing sin esperar credenciales
- ✅ Demos y training
- ✅ Desarrollo rápido

---

## 🔧 Configuración para Modo Real

### **1. Variable Group: veracode-credentials**

```
Azure DevOps → Project Settings → Pipelines → Library
→ + Variable group
→ Name: veracode-credentials

Variables:
  VERACODE_API_ID: [solicitar a Security Team]
  VERACODE_API_KEY: [solicitar a Security Team]
  VERACODE_SCA_TOKEN: [solicitar a Security Team]
```

### **2. Service Connection: VeracodeConnection**

```
Azure DevOps → Project Settings → Service connections
→ + New service connection → Veracode

Name: VeracodeConnection
API ID: $(VERACODE_API_ID)
API Key: $(VERACODE_API_KEY)
```

### **3. Activar en tu pipeline:**

```yaml
variables:
  - group: veracode-credentials  # Agregar

stages:
  - stage: Security
    jobs:
      - template: java/veracode-sast-java.yml@veracode_templates
        parameters:
          mockMode: false  # Cambiar a false
```

---

## 📚 Templates Disponibles

| Template | Propósito | Mock Mode | Status |
|----------|-----------|-----------|--------|
| `java/veracode-sast-java.yml` | SAST para Java/Maven | ✅ | ✅ Disponible |
| `java/veracode-sca-java.yml` | SCA para Maven dependencies | ✅ | ✅ Disponible |
| `nodejs/veracode-sca-nodejs.yml` | SCA para npm | ✅ | 🚧 Futuro |

---

## 📞 Soporte

- **Slack:** #devsecops-support
- **Email:** devsecops@empresa.com
- **Credenciales:** security-team@empresa.com

---

**Mantenido por:** DevSecOps Team  
**Última actualización:** 2025  
**Versión:** 1.0