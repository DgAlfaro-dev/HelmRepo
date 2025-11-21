# Plataforma de Negociación de Piezas Automotrices - Infraestructura Helm

Este repositorio contiene la configuración de infraestructura para desplegar los microservicios y herramientas principales de la Plataforma de Negociación de Piezas Automotrices en un clúster de Kubernetes usando Helm y Helmfile.

---

## 📦 Componentes

| Microservicio     | Descripción                                 |
|-------------------|---------------------------------------------|
| `helm-postgresql` | Base de datos para los servicios (Keycloak) |
| `helm-keycloak`   | Gestión de autenticación y usuarios         |
| `helm-kong`       | API Gateway sin base de datos (DB-less)     |
| `helm-dummy`      | Servicio de prueba para enrutar vía Kong    |

---

## 🚀 Requisitos Previos

- Kubernetes (Minikube, k3d, AKS, etc.)
- Helm ≥ v3
- Helmfile
- kubectl


## Si no encuentra las imagenes al hacer el start, descargarlas de manera manual.

docker pull postgres:15

docker pull quay.io/keycloak/keycloak:22.0.1

docker pull kong:3.5.0


---

## 🔧 Instalación

Desde la raíz de `platform-config`:

```bash
cd platform-config
helmfile apply
```

---

## Poner a correr la imagen

```bash
minikube start --kubernetes-version=v1.27.3
```

## Verificar si los pods estan corriendo correctamente

```bash
kubectl get pods
```

---


## Kong 

## 🧠 Funcionamiento General

Esta infraestructura está diseñada para demostrar cómo enrutar peticiones HTTP a microservicios detrás de un API Gateway (Kong) asegurado mediante autenticación OpenID Connect (OIDC) usando Keycloak.

Kong se ejecuta en modo DB-less, cargando su configuración desde un `ConfigMap` con formato declarativo (`kong.yml`). Para permitir autenticación OIDC sin usar la versión empresarial de Kong, se utilizó el plugin comunitario [`kong-oidc`](https://github.com/nokia/kong-oidc) y se integró en una imagen Docker personalizada basada en Kong 2.8.1 (versión compatible).

Se expone un único servicio (`dummy-service`) que responde en `/hello`, y el cual sólo es accesible a través de Kong si el usuario presenta un token válido emitido por Keycloak.

## 🔐 Flujo de Autenticación OIDC

1. Obten el token de Keycloak:

```bash
kubectl port-forward svc/keycloak 8080:8080
```

```bash
curl -X POST http://localhost:8080/realms/demo/protocol/openid-connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=password" \
  -d "client_id=kong-client" \
  -d "client_secret=<PEGAR_SECRET>" \
  -d "username=testuser" \
  -d "password=testpassword"
```

## Si da un 404 debido a que el realm no existe, seguir el siguiente paso a paso:

# Guía: Creación de Realm, Cliente y Usuario en Keycloak para Kong + OIDC

Esta guía detalla los pasos necesarios para configurar el entorno de autenticación en Keycloak compatible con Kong y el plugin OIDC comunitario.

---

## ✅ 1. Acceder a Keycloak

1. Abre una terminal y ejecuta el siguiente comando para exponer Keycloak localmente:

```bash
kubectl port-forward svc/keycloak 8080:8080
```

2. En tu navegador, abre:

```
http://localhost:8080
```

3. Inicia sesión con:

- **Usuario:** `admin`
- **Contraseña:** `adminpassword` *(ajusta si configuraste otro valor)*

---

## 🛠️ 2. Crear el Realm `demo`

1. Haz clic en el menú desplegable de Realm (esquina superior izquierda) y selecciona **"Add realm"**.
2. Ingresa como nombre: `demo`
3. Haz clic en **Create**.

---

## 🛠️ 3. Crear el Cliente `kong-client`

1. En el menú izquierdo, ve a **Clients**.
2. Haz clic en **Create client**.
3. Rellena los siguientes campos:

- **Client ID:** `kong-client`
- Marca **Client authentication**
- Haz clic en **Next**

4. Configura:

- **Access type:** `confidential`
- **Valid redirect URIs:** `*`

5. Haz clic en **Save**.

6. Luego, ve a la pestaña **Credentials** y **copia el `client_secret`** que se generó.

---

## 🛠️ 4. Crear el Usuario `testuser`

1. Ve al menú **Users**.
2. Haz clic en **Add user**.
3. Completa:

- **Username:** `testuser`
- Deja los demás valores por defecto
- Haz clic en **Create**

4. En la ficha del usuario, ve a la pestaña **Credentials**.

- Escribe una contraseña, por ejemplo: `testpassword`
- Desactiva la opción **Temporary**
- Haz clic en **Set Password**

---

## ♻️ 5. Actualizar configuración en Kong

### 1. Editar `kong.yml`

Reemplaza el valor de `client_secret` por el nuevo:

```yaml
plugins:
  - name: oidc
    config:
      client_id: kong-client
      client_secret: DsWtN1sKWccSjKSwbz1qsCg8yKZgLOLr  # reemplazar aquí
      discovery: http://keycloak.default.svc.cluster.local:8080/realms/demo/.well-known/openid-configuration
      bearer_only: "yes"
      session_secret: my_session_secret
      redirect_uri_path: /_kong_auth
```

### 2. Volver a crear el ConfigMap:

```bash
kubectl delete configmap kong-config
kubectl create configmap kong-config --from-file=kong.yml=platform-config/kong/kong.yml --namespace default
```

### 3. Reiniciar el pod de Kong:

```bash
kubectl delete pod -l app=kong
```

---

Con esto, tu entorno de autenticación estará listo para emitir y validar tokens JWT con Keycloak + Kong + OIDC.



2. Llama al servicio a través de Kong usando el token:

```bash
curl -i http://kong.local/dummy \
  -H "Authorization: Bearer <access_token>"
```

3. Resultado esperado:

```json
{
  "message": "Hello from Dummy Service!"
}
```