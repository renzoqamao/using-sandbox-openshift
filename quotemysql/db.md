# Creación y uso de una base de datos MariaDB

En esta sección se van a almacenar las citas en una base de datos MariaDB. Se usará PVC (reclamación de volumenes persistentes) y Secrets (secretos).


## Crear un PVC para la ejecución de MariaDB en Kubernetes

En `quotemysql` se encontrará un archivo `mysqlvolume.yaml`. Tiene un tamaño de 5GB y utiliza el sistema de archivos del host.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysqlvolume
spec:
  resources:
    requests:
      storage: 5Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
```

- Un PersistentVolumeClaim (PVC) es una solicitud de recursos de almacenamiento hecha por una aplicación o pod. Define las características del almacenamiento que necesita la aplicación, como la capacidad, el tipo de acceso (lectura/escritura) y la clase de almacenamiento.

- Un PersistentVolume (PV) es una provisión real de almacenamiento que respalda un PVC. Se configura con detalles específicos del proveedor de almacenamiento, como el tipo de disco (SSD, HDD), la región y la zona de disponibilidad.

Cuando se define un PV para un PVC:

- El administrador del clúster tiene más control sobre el almacenamiento asignado a la aplicación. Puede especificar el proveedor, la ubicación y el rendimiento del almacenamiento.
- La aplicación puede estar más segura de que tendrá el almacenamiento que necesita. El PVC se vinculará automáticamente con un PV coincidente, lo que garantiza que la aplicación tenga acceso a los recursos de almacenamiento que solicitó.

Sin embargo, hay algunos casos en los que no es necesario definir un PV para un PVC:

- Si la aplicación solo necesita una pequeña cantidad de almacenamiento temporal. En este caso, se puede usar un "emptyDir" como volumen. El emptyDir es un directorio local en el nodo del clúster que se elimina cuando se elimina el pod.
- Si la aplicación necesita acceder a un recurso de almacenamiento existente, como un NFS o un bloque de almacenamiento en la nube. En este caso, se puede crear un PVC sin especificar un PV y luego vincularlo manualmente al recurso de almacenamiento existente.

utilizamos el siguiente comando para crear el PVC:

```bash
kubectl create -f mysqlvolume.yaml
```
Ahora creamos un secreto para utilizarlo en la base de datos, navegue hasta el directorio `quotemysql` de su PC local, donde encontrará el archivo `mysql-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysqlpassword
type: Opaque
data:
  password: YWRtaW4=
```

Ejecutamos el siguiente  comando para crear el recurso:

```bash
kubectl create -f mysql-secret.yaml
```

## Cree una base de datos MariaDB, quotesdb, ejecutándose en Kubernetes

En el directorio `quotemysql` encontrará el archivo `mysql-deployment.yaml`. Observe el nombre de la contraseña ( `mysqlpassword`, el secreto que creamos), el persistenteVolumeClaim ( `mysqlvolume`, que creamos) y la `volumeMounts` información.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
  labels:
    sandbox: learn-kubernetes
    learn-kubernetes: quotemysql
spec:
  selector:
    matchLabels:
      app: mysql
      tier: database
  template:
    metadata:
      labels:
        app: mysql
        tier: database
    spec:
      containers:
      - name: mariadb
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysqlpassword
              key: password
        image: mariadb
        resources:
          limits:
            memory: "512Mi"
            cpu: "500m"
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: mysqlvolume
          mountPath: /var/lib/mysql
      volumes:
       - name: mysqlvolume
         persistentVolumeClaim:
           claimName: mysqlvolume
```

Ejecutamos el siguiente comando para poner en marcha la base de datos MariaDB

```bash
kubectl create -f mysql-deployment.yaml
```

## Comandos en PowerShell

Necesitamos el nombre del pod que ejecuta MariaDB. El nombre del grupo comienza con mysql. Ejecute el siguiente comando para obtener el nombre del pod en una variable de entorno:

```Powershell
$a = (kubectl get pods | select-string 'mysql') -match 'mysql([^\s]+)'; $podname = $matches[0]
```

Este comando coloca el nombre del pod en una variable ( $podname) que se usará en el comando restante. En este ejemplo de partículas, el nombre del pod es mysql-65c8cd6dc6-fs2zj. Opcionalmente, puede usar el comando de PowerShell $podnamepara ver el valor. A continuación se muestra un ejemplo de estos comandos:

```Powershell
$a = (kubectl get pods | select-string 'mysql') -match 'mysql([^\s]+)'; $podname = $matches[0]
```

```Powershell
$podname
```

```Powershell
mysql-749cfb6d5f-qxqwk
```

Ejecute los siguientes tres comandos para copiar los comandos de creación de la base de datos en el pod y ejecutar el script:

```Powershell
kubectl cp ./create_database_quotesdb.sql ${podname}:/tmp/create_database_quotesdb.sql
```
```Powershell
kubectl cp ./create_database.sh ${podname}:/tmp/create_database.sh
```
```Powershell
kubectl exec deploy/mysql -- /bin/bash ./tmp/create_database.sh
```

Ejecute los siguientes tres comandos para copiar los comandos de creación de tablas en el pod y ejecutar el script:


```Powershell
kubectl cp ./create_table_quotes.sql ${podname}:/tmp/create_table_quotes.sql
```
```Powershell
kubectl cp ./create_tables.sh ${podname}:/tmp/create_tables.sh
```
```Powershell
kubectl exec deploy/mysql -- /bin/bash ./tmp/create_tables.sh
```

Ejecute los siguientes cuatro comandos para copiar datos en el pod y completar la base de datos:

```Powershell
kubectl cp ./populate_table_quotes_POWERSHELL.sql ${podname}:/tmp/populate_table_quotes_POWERSHELL.sql
```

```Powershell
kubectl cp ./quotes.csv ${podname}:/tmp/quotes.csv
```

```Powershell
kubectl cp ./populate_tables_POWERSHELL.sh ${podname}:/tmp/populate_tables_POWERSHELL.sh
```

```Powershell
kubectl exec deploy/mysql -- /bin/bash ./tmp/populate_tables_POWERSHELL.sh
```

Ejecute los siguientes tres comandos para consultar la tabla y demostrar que la base de datos está lista:


```Powershell
kubectl cp ./query_table_quotes.sql ${podname}:/tmp/query_table_quotes.sql
```

```Powershell
kubectl cp ./query_table_quotes.sh ${podname}:/tmp/query_table_quotes.sh
```

```Powershell
kubectl exec deploy/mysql -- /bin/bash ./tmp/query_table_quotes.sh
```

## Bash 

Necesitamos el nombre del pod que ejecuta MariaDB. El nombre del grupo comienza con mysql. Ejecute el siguiente comando para obtener el nombre del pod que ejecuta la instancia de MariaDB en una variable de entorno:

```bash
export PODNAME=$(a=$(kubectl get pods | grep 'mysql' | awk '{print $1}') && set – $a && echo $1)
```

Esto coloca el nombre del pod en una variable ( PODNAME) que se utilizará en el comando restante. En este ejemplo particular, el nombre del pod es mysql-65c8cd6dc6-fs2zj.

Ejecute los siguientes tres comandos para copiar los comandos de creación de la base de datos en el pod y ejecutar el script:   

```bash
kubectl cp ./create_database_quotesdb.sql $PODNAME:/tmp/create_database_quotesdb.sql
```

```bash
kubectl cp ./create_database.sh $PODNAME:/tmp/create_database.sh
```

```bash
kubectl exec deploy/mysql -- /bin/bash ./tmp/create_database.sh
```

Ejecute los siguientes tres comandos para copiar los comandos de creación de tablas en el pod y ejecutar el script:


```bash
kubectl cp ./create_table_quotes.sql $PODNAME:/tmp/create_table_quotes.sql
```

```bash
kubectl cp ./create_tables.sh $PODNAME:/tmp/create_tables.sh
```

```bash
kubectl exec deploy/mysql -- /bin/bash ./tmp/create_tables.sh
```

Ejecute los siguientes cuatro comandos para completar la tabla de la base de datos:

```bash
kubectl cp ./populate_table_quotes_BASH.sql $PODNAME:/tmp/populate_table_quotes_BASH.sql
```

```bash
kubectl cp ./quotes.csv $PODNAME:/tmp/quotes.csv
```

```bash
kubectl cp ./populate_tables_BASH.sh $PODNAME:/tmp/populate_tables_BASH.sh
```

```bash
kubectl exec deploy/mysql -- /bin/bash ./tmp/populate_tables_BASH.sh
```
Ejecute los siguientes tres comandos para consultar la base de datos y probar nuestro trabajo:



```bash
kubectl cp ./query_table_quotes.sql $PODNAME:/tmp/query_table_quotes.sql
```

```bash
kubectl cp ./query_table_quotes.sh $PODNAME:/tmp/query_table_quotes.sh
```

```bash
kubectl exec deploy/mysql -- /bin/bash ./tmp/query_table_quotes.sh
```

## Actualice el programa back-end y observe los resultados

La versión 2 del backend lee la información de la base de datos mysql. El nombre del servicio no está codificado en el código fuente. En cambio lee el nombre de la variable de entorno `DB_SERVICE_NAME`

```javascript
    try:
        conn = mariadb.connect(
            user="root",
            password="admin",
            host=os.environ['DB_SERVICE_NAME'],
            database="quotesdb",
            port=3306)
```

El siguiente comando creará esa variable de entorno en nuestra implementación. Cuando actualicemos a la versión 2, estará disponible el código Python:

```bash
kubectl set env deployment/quotes DB_SERVICE_NAME=mysql
```
En este punto, tenemos una aplicación de front-end ( quotesweb ) comunicándose con la aplicación de back-end ( quotes ). También tenemos una base de datos, ejecutándose en el servicio mysql .

Lo que debemos hacer es actualizar nuestra aplicación de back-end para usar nuestra base de datos. Kubernetes hará esto sobre la marcha mediante lo que se llama una actualización continua. Ya tenemos una imagen de la versión 2 en un registro de imágenes, por lo que todo lo que tenemos que hacer es cambiar la imagen en nuestra implementación de comillas para que apunte a la versión 2. Kubernetes extraerá la imagen, activará un pod que ejecute la versión 2 y luego cambiará. el enrutamiento a la versión 2.


Para cambiar a la versión 2, ejecutar el siguiente comando:

```bash
kubectl set image deploy quotes quotes=quay.io/donschenck/quotes:v2
```

Después de unos segundos (segundos, no minutos), es posible que deba actualizar su navegador y volver a ingresar la URL del punto final. En ese punto, notará que se accede aleatoriamente a varias citas más.

## Destruye el módulo MariaDB para observar la autocuración de Kubernetes

Debido a que utilizamos un PVC para nuestra base de datos, en lugar de una base de datos efímera, nuestros datos permanecen intactos cuando una cápsula se cae. Puede probar esto eliminando el pod que ejecuta su base de datos MariaDB. Kubernetes reemplazará el pod inmediatamente y MariaDB se reiniciará sin intervención del operador. Adelante, inténtalo.

Ejecute el siguiente comando para eliminar el pod MariaDB en ejecución:

### Powershell

```powershell
kubectl delete pod ${podname}
```

### Bash

```Bash
kubectl delete pod $PODNAME
```


## Para eliminar toda la actividad:

- Para remover la función quotes

```Bash
kubectl delete pod $PODNAME
```


- Para remover la aplicación quotesweb

```Bash
kubectl delete all -l learn-kubernetes=quotesweb
```

- Para remover solo los objetos de MariaDB

```Bash
kubectl delete all -l learn-kubernetes=quotemysql
```

- Para eliminar todos los objetos asociados a esta actividad:

```Bash
kubectl delete all -l sandbox=learn-kubernetes
```
