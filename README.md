# Micro Proyecto 2 — Kubernetes en Azure AKS
**Universidad Autónoma de Occidente — Computación en la Nube — Santiago Londoño Mendez**
**Región usada:** eastus2 | **VM:** Standard_D2s_v3 | **Nodos:** 2

---

## ARCHIVOS DEL PROYECTO

| Archivo | Descripción |
|---|---|
| `image-classifier.yaml` | App de clasificación de imágenes CIFAR10 (Punto 2) |
| `vote-app.yaml` | App de votación Cats vs Dogs (Punto 3) |
| `README.md` | Este archivo con todos los comandos |

---

## PASO A PASO COMPLETO PARA RECREAR EL CLÚSTER

### PRE-REQUISITO: Instalar Azure CLI en Windows
Descarga e instala desde: https://aka.ms/installazurecliwindows
Luego abre CMD y verifica:
```
az --version
```

### PASO 0 — Subir archivos yaml al Cloud Shell
Abre https://portal.azure.com → Cloud Shell (ícono >_ arriba)
Sube los archivos image-classifier.yaml y vote-app.yaml con el botón de subida del Cloud Shell.

---

### PASO 1 — Crear el grupo de recursos
```bash
az group create --name rg-microproyecto2 --location eastus2
```
Esperar: "provisioningState": "Succeeded"

---

### PASO 2 — Crear el clúster AKS (tarda 5-10 minutos)
```bash
az aks create \
  --resource-group rg-microproyecto2 \
  --name aks-microproyecto2 \
  --node-count 2 \
  --node-vm-size Standard_D2s_v3 \
  --generate-ssh-keys \
  --tier free \
  --location eastus2 \
  --no-wait
```

---

### PASO 3 — Verificar que el clúster esté listo (repetir cada 3 min)
```bash
az aks show --resource-group rg-microproyecto2 --name aks-microproyecto2 --query provisioningState
```
Esperar hasta: "Succeeded"

---

### PASO 4 — Conectar kubectl al clúster
```bash
az aks get-credentials --resource-group rg-microproyecto2 --name aks-microproyecto2
```
Resultado esperado: Merged "aks-microproyecto2" as current context

---

### PASO 5 — Verificar los nodos ⭐ EVIDENCIA PUNTO 1
```bash
kubectl get nodes
```
Debe mostrar 2 nodos en estado Ready. 

```bash
kubectl get nodes -o wide
```


---

### PASO 6 — Desplegar app clasificación de imágenes ⭐ EVIDENCIA PUNTO 2
```bash
kubectl apply -f image-classifier.yaml
```

Verificar pods:
```bash
kubectl get pods
```
Esperar estado: Running

Obtener IP pública:
```bash
kubectl get service image-classifier-svc
```

Probar la app:
```bash
curl http://IP_EXTERNA/predict
curl http://IP_EXTERNA/
```


---

### PASO 7 — Desplegar app de votación ⭐ EVIDENCIA PUNTO 3
```bash
kubectl apply -f vote-app.yaml
```

Verificar pods:
```bash
kubectl get pods
```

Obtener IP pública:
```bash
kubectl get service azure-vote-front
```

Abrir en navegador: http://IP_EXTERNA


---

### PASO 8 — Monitoreo ⭐ EVIDENCIA PUNTO 4
```bash
kubectl top nodes
```


```bash
kubectl top pods
```


También en el Portal Azure:
- Ir a: portal.azure.com → aks-microproyecto2 → Supervisión → Conclusiones
- 

---

### PASO 9 — Verificar desde CLI LOCAL (segunda evidencia Punto 1)
En tu CMD de Windows (con Azure CLI instalado):
```
az login
az aks get-credentials --resource-group rg-microproyecto2 --name aks-microproyecto2
kubectl get nodes
```


---

### PASO 10 — VER TODOS LOS SERVICIOS Y PODS
```bash
kubectl get pods --all-namespaces
kubectl get services
```

---

## AL TERMINAR LA SUSTENTACIÓN — DESTRUIR EL CLÚSTER

```bash
az group delete --name rg-microproyecto2 --yes --no-wait
```
⚠️ Esto borra TODO. Solo ejecutar cuando ya no necesites el clúster.

---

## NOTAS IMPORTANTES

- Región permitida por la suscripción de estudiante: eastus2
- VM usada: Standard_D2s_v3 (2 vCPU, 8GB RAM, ~$0.096/hora por nodo)
- Costo aproximado por 3 horas de uso: ~$0.58 de los $100 de crédito
- El Cloud Shell es temporal — los archivos se pierden al cerrar sesión
- Siempre subir los .yaml antes de empezar

---

## COMANDOS DE VERIFICACIÓN RÁPIDA

```bash
# Ver estado del clúster
az aks show --resource-group rg-microproyecto2 --name aks-microproyecto2 --query provisioningState

# Ver todos los pods
kubectl get pods

# Ver todos los servicios con IPs
kubectl get services

# Ver métricas
kubectl top nodes
kubectl top pods

# Ver logs de un pod
kubectl logs NOMBRE_DEL_POD
```
