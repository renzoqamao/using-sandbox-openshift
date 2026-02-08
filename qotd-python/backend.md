# Creación de back-end RESTful service

## sobre el backend RESTful

## API Endpoints

Una aplicación de back-end, citas(quotes) , proporciona datos de tipo cita(quote) del día a través de una API RESTful. Los puntos finales son los siguientes:

**Endpoint:** `/`  
**HTTP Method:** GET  
**Result:** Retorna la cadena de texto `"qotd"` que identifica el servicio.

**Endpoint:** `/version`  
**HTTP Method:** GET  
**Result:** Retorna candena de texto denotando la versión del servicio., e.g. `"2.0.0"`.

**Endpoint:** `/writtenin`  
**HTTP Method:** GET  
**Result:** Retorna el lenguaje de programación en el cual está escrito el servicio. En este caso, es python, pero este servicio esta disponible en diferentes lenguajes de programación.

**Endpoint:** `/quotes`  
**HTTP Method:** GET  
**Result:** Retorna un JSON array que contiene todas las ` quotes`  disponibles.

**Endpoint:** `/quotes/random`  
**HTTP Method:** GET  
**Result:** Retorna un objeto JSON de una quote de manera aleatoria del conjunto disponible.

**Endpoint:** `/quotes/{id}`  
**HTTP Method:** GET  
**Result:** Retorna un objeto JSON de un `quote` específicada dentro del conjunto de `quotes` disponibles, identificada con el parametro `{id}`.


## Cree un programa de back-end llamado QUOTES, luego establezca las variables de entorno que utilizará el código.

En este paso, crearemos objetos de Kubernetes asociados con la aplicación de QUOTES : un Deployment , un Service y una Route (que es similar a los objetos Ingress y Ingress Controller). También configuraremos una Variable de entorno que nos permitirá cambiar el nombre del servicio de base de datos si así lo deseamos.

## Acerca de la ruta, el ingreso y el controlador de ingreso  

Dado que Red Hat administra Developer Sandbox para Red Hat OpenShift, no tiene acceso de administrador al clúster de Kubernetes. Una de las limitaciones de esto es que no se le otorgan derechos para crear objetos Ingress y Ingress Controller.

OpenShift tiene su propio objeto integrado similar a Ingress, el Route . Para este tutorial, haremos trampa y usaremos el objeto Ruta . 


En el directorio donde clonó el repositorio `qotd-python` , vaya al subdirectorio `k8s` y ejecute los siguientes tres comandos:

```bash
kubectl create -f quotes-deployment.yaml
```


```bash
kubectl create -f service.yaml
```


```bash
kubectl create -f route.yaml
```


En este punto tendriamos la aplicación de `Quotes` backend ejecutandose en un pod. Puede ejecutar las siguientes el siguiente comando `kubectl get routes` para ver el host/port que corre el Route. Para luego realizar un ``CURL` al endpoint correspondiente.

**NOTA**: En powershell se puede utilizar $(curl http://quotes-rhn-engineering-dschenck-dev.apps.sandbox.x8i5.p1.openshiftapps.com/quotes).content


## Objects and Labels


``` yaml
kind: Deployment
apiVersion: apps/v1
metadata:
  name: quotes # los contenedores se nombrarán quotes , más algunos caracteres aleatorios.
  labels: # etiquetas para los contenedores
    app: quotes
    sandbox: learn-kubernetes
    sandbox-learn-kubernetes: quotes

spec:
  replicas: 
  selector:
    matchLabels:
      app: quotes
  template:
    metadata:
      labels:
        app: quotes
    spec:
      containers:
        - name: quotes
          image: quay.io/donschenck/quotes:v1 # IMAGEN PREDISEÑADA 
          imagePullPolicy: Always
          ports:
            - containerPort: 10000
              protocol: TCP
```

<button style=" cursor:pointer;
  position:relative;
  padding:10px 20px;
  background:white;
  font-size:28px;
  border-top-right-radius:10px;
  border-bottom-left-radius:10px;
  transition:all 1s;"> [Creación de un frontend Service](../quotesweb/frontend.md)</button>