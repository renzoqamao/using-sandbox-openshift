# Laboratorio de Kubernetes Openshift utilizando **developer sandbox**

## Prerrequisitos

- [openshift CLI](https://github.com/openshift/origin/releases)
- [Kubernetes CLI](https://kubernetes.io/docs/reference/kubectl/) (opcional)
- [Git](https://git-scm.com/downloads)
- [A Developer Sandbox for Red Hat OpenShift account](https://developers.redhat.com/content-gateway/link/3881639)


## ¿ Qué se va a realizar ?

- Acceda a Developer Sandbox y prepare una configuración local de Kubernetes
- Clonar repositorios de código fuente
- Cree un programa de back-end llamado **quotes** y un programa de front-end de React llamado **quotesweb**
- Cree una reclamación de volumen persistente (PVC) y un secreto para usar con la base de datos.
- Cree una base de datos y complete las cotizaciones de su tabla.
- Actualice las cotizaciones del programa back-end y observe los resultados en **quotesweb**
- Destruye apod y observa la capacidad de autocuración de Kubernetes


## Configurar el entorno

Para conectarse al entorno de OpenShift es necesario:
- Tus credenciales
- Cluster de kubernetes (o Openshift)
- Un context , namespaces en el cluster.


## Extracción de información del sandbox de OpenShift

Primero lanzamos un ambiente para el cluster de Openshift

![create sandBoxOC](./images/createSandboxOC.png)

### username

El **username** es el valor que se muestra en la esquina superior derecha de openshift sandbox.

![username](./images/username.png)

### token

Para obtener el token puede seguir estos pasos [link](https://developers.redhat.com/blog/2021/04/21/access-your-developer-sandbox-for-red-hat-openshift-from-the-command-line#off_and_running)

1. Ingresar a **Command Line Tools**

![paso 1](./images/paso1CLT.png)

2. Click en **Copy login command** y luego 

![paso 2](./images/paso2CopyLoginCommand.png)

3. click en **Display token** y se podrá ver el token

![paso 3](./images/displayToken.png)

4. token

![paso 4](./images/verToken.png)


### api_serverl_url

la  url del api-server se encuentra en el comando de login con el token :

![api server url](./images/URLApiServer.png)

### Cluster_name

El nombre del cluster esta en el link de la consola

![url cluster name](./images/UrlWithNameOfCluster.png)

En este caso el nombre es:
**api-sandbox-x8i5-p1-openshiftapps-com:6443**

**nota**: se agregó el api y se reemplazaron los (**.**) por (**-**).

### Context

El contexto puede ser construido(para la demo automaticamente) en este caso utilizamos el formato:

```yaml
{username}-dev/{cluster_name}/{username}.
```


## Ver la configuración local de tu configuración de kubernetes

```bash
kubectl config view
```

Si deseas omodificar o borrar la configuración puedes encontrar el archivo de configuración en: **~/.kube/config** 

Con la información que recopiló, ejecute los siguientes cuatro comandos de kubectl, sustituyendo sus propios valores donde se indique:

```bash
kubectl config set-credentials {username}/{cluster_name} --token={token}
```

```bash
kubectl config set-cluster {cluster_name} --server={api_server_url}
```

```bash
kubectl config set-context {context} --user={username}/{cluster_name} --namespace={username}-dev --cluster={cluster_name}
```

```bash
kubectl config use-context {context}
```


## Para este laboratorio

```bash
git clone https://github.com/redhat-developer-demos/quotesweb.git
```

```bash
git clone https://github.com/redhat-developer-demos/quotemysql.git
```

```bash
git clone https://github.com/redhat-developer-demos/qotd-python.git
```


<button style=" cursor:pointer;
  position:relative;
  padding:10px 20px;
  background:white;
  font-size:28px;
  border-top-right-radius:10px;
  border-bottom-left-radius:10px;
  transition:all 1s;"> [Creación de back-end RESTful Service](./qotd-python/backend.md)</button>

