# ☸️ Hands-on Kubernetes: Demo de Errores Comunes & Kustomize

¡Les doy la bienvenida al repositorio práctico de la clase de Kubernetes! El objetivo de este laboratorio es aprender a diagnosticar y solucionar de forma declarativa los errores más comunes de "manual" que ocurren en producción. 

Usaremos **Minikube** como nuestro cluster local y **Kustomize** para gestionar y desplegar nuestros recursos de forma ordenada y profesional.

---

## 📁 Estructura del Proyecto

El repositorio está organizado siguiendo las mejores prácticas de GitOps (estructura de bases y capas de personalización):

```text
.
├── base/ 
│   ├── oom-killed.yaml 
│   ├── crashloop.yaml     
│   └── image-error.yaml  
└── overlays/
    └── playground/    
        └── kustomization.yaml

```

---

## 🛠️ Requisitos Previos

Para correr esta demo en tu máquina, necesitás tener instalado:

1. **Docker** (corriendo en segundo plano).
2. **Minikube** (nuestro motor de Kubernetes local).
3. **kubectl** (opcional, ya que viene integrado en Minikube).
4. **K8SLens** (IDE para Kubernetes).

---

## 🚀 Paso a Paso: Ejecutar la Demo

### 1. Iniciar el cluster local

Levantá tu cluster de Minikube usando Docker como driver (la forma más rápida y ligera):

```bash
minikube start --driver=docker

```

### 2. Desplegar el entorno roto (Playground)

Utilizamos el soporte nativo de Kustomize en `kubectl` (usando el flag `-k`) para inyectar un prefijo (`demo-`) y aplicar todos los manifiestos de un solo saque:

```bash
kubectl create ns demo-karen
kubectl apply -k overlays/playground/

```

### 3. Monitorear el caos 🚨

Dejá corriendo un watcher en tu terminal para ver cómo se rompe todo en vivo:

```bash
while($true) { Clear-Host; kubectl get pods -n demo-karen; Start-Sleep -Seconds 2 }

```

*Vas a ver estados como `OOMKilled`, `CrashLoopBackOff` y `ImagePullBackOff`.*

---

## 🛠️ Diagnóstico Activo con Pod de Debug

El entorno de playground incluye un Pod efímero de herramientas para realizar pruebas de red y verificación de DNS internas entre los microservicios.

### Ingresar al Pod e inspeccionar
Accedemos a la consola interactiva del contenedor de herramientas utilizando `exec -it`:

```bash
kubectl exec -it demo-pod-debug-busybox -n demo-karen -- sh
```

Comandos útiles dentro de la consola del Pod:

Probar resolución de DNS interna:

```bash
nslookup demo-service-detector-de-crash
```
Ejemplo cuando falla: 

```bash
** server can't find demo-detector-de-crash.demo-karen.svc.cluster.local: NXDOMAIN
```

Verificar conectividad por IP o Service:

```bash
ping demo-service-detector-de-crash
```

Si se desea verificar por IP, la misma se obtiene desde:
```bash
kubectl get pods -n demo-karen -o wide
``` 

Se busca la IP correspondiente al pod de demo-detector-de-crash (columna IP).

```bash
ping <IP>
```

Salir de la consola:

```bash
exit
```
---

## 🔍 Guía de Diagnóstico y Solución

En Kubernetes **no parchamos contenedores calientes**. Para solucionar los errores, modificamos los archivos YAML en la carpeta `base/` y volvemos a aplicar la configuración con `kubectl apply -k overlays/playground/`.

### Case 1: OOMKilled (Exit Code 137)

* **Diagnóstico:** El contenedor excede el límite de memoria física asignado.
```bash
kubectl describe pod -l app=oom-demo -n demo-karen

```


* **Solución:** Abrí `base/oom-killed.yaml` y subí el límite de memoria de `30Mi` a `150Mi` y el valor de request de `10Mi` a `50Mi` .


### Case 2: CrashLoopBackOff

* **Diagnóstico:** El proceso interno de la aplicación falla al iniciar (en este caso, simula un fallo de conexión a base de datos).
```bash
kubectl logs -l app=crash-demo -n demo-karen

```


* **Solución:** Abrí `base/crashloop.yaml` y corregí el script simulando una conexión exitosa (asegurándote de mantener el proceso vivo), borrando la siguiente línea:

```bash
command: ["nginx", "-g", "daemon off; binario-roto;"]

```

### Case 3: ImagePullBackOff

* **Diagnóstico:** El tag de la imagen no existe o está mal escrito.
```bash
kubectl describe pod -l app=image-demo -n demo-karen

```


* **Solución:** Abrí `base/image-error.yaml` y cambiá el tag inexistente de Nginx por uno válido como `nginx:alpine`.

---

## 🧹 Limpieza

Una vez finalizados los ejercicios, podés destruir absolutamente todo el entorno del playground con un solo comando sin dejar basura en tu cluster:

```bash
kubectl delete -k overlays/playground/

```

Si querés apagar Minikube por completo:

```bash
minikube stop

```
