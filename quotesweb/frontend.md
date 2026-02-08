# Creación de frontend REACT

creación de un aplicativo frontend react llamado `quotesweb`. Para desplegar el servicio se utiliza los siguientes comandos en el directorio ``quotesweb/k8s`:


```bash
kubectl create -f quotesweb-deployment.yaml
```


```bash
kubectl create -f quotesweb-service.yaml
```


```bash
kubectl create -f quotesweb-route.yaml
```

**nota** : 

- **kubectl create**: Imperativo. Instruye explícitamente a Kubernetes a crear un nuevo recurso basado en la definición YAML proporcionada. Si el recurso ya existe, normalmente fallará con un error.

- **kubectl apply**: Declarativo. Describe el estado deseado del recurso y deja que Kubernetes determine si debe crear un nuevo recurso, actualizar uno existente o no hacer nada si el recurso ya está en el estado deseado.


En este punto tendriamos la aplicación de `quotesweb` backend ejecutandose en un pod. Puede ejecutar las siguientes el siguiente comando `kubectl get routes` para ver el host/port que corre el Route. Para luego utilizarla en el navegador (es http (llamado protocolo o "scheme")).

![frontend](./images/screenshot.png)

Si desea obtener una cita de manera random cada 5 segundos, consultar a la ruta `/quotes/random`con la url del backend: `http://${backend-url}/quotes/random`

## Escala la aplicación **quotesweb** a dos pods.

En este punto, tiene dos aplicaciones (o servicios de Kubernetes) ejecutándose en nuestro clúster. Mientras observa la aplicación **quotesweb** en su navegador, notará que **hostname** siempre es la misma. Esto se debe a que tiene un módulo que ejecuta nuestro servicio de cotizaciones. Puede probar esto ejecutando el siguiente comando opcional:

```bash
kubectl get pods
```

Solo visualizará dos pods ejecutandose, el backend y el frontend.

Si bien Kubernetes se puede configurar para escalar automáticamente activando pods adicionales, puede imitar este comportamiento desde la línea de comandos y observar los resultados en nuestro navegador. A medida que aumentamos el número de pods, notarás que hay varios hosts que ofrecen **quotes**.

```bash
kubectl scale deployments/quotes --replicas=3
```

Visualizamos: 

```bash
kubectl get pods
```


<button style=" cursor:pointer;
  position:relative;
  padding:10px 20px;
  background:white;
  font-size:28px;
  border-top-right-radius:10px;
  border-bottom-left-radius:10px;
  transition:all 1s;"> [Creación y uso de una base de datos MariaDB](../quotemysql/db.md)</button>