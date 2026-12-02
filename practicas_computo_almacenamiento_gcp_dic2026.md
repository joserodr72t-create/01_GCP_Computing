# Prácticas Hands-On: Servicios Core de Cómputo y Almacenamiento en GCP
## Compute Engine, Cloud Run functions, Cloud Storage y BigQuery

---

## Introducción y Objetivos

### Objetivo del Lab
Publicar una web en una VM y procesar un CSV de principio a fin: Cloud Storage recibe el fichero, Eventarc invoca una función Python y BigQuery carga los mismos datos para consultarlos.

- ✅ **Compute Engine**: VM web con *startup script*, firewall por *network tags*, Shielded VM, **Spot VM**, snapshot y **Managed Instance Group** con autoescalado
- ✅ **Cloud Storage**: buckets con *uniform bucket-level access*, clases de almacenamiento, versionado, **lifecycle**, **soft delete**, **Autoclass** y **signed URLs**, todo con `gcloud storage` (no `gsutil`)
- ✅ **Cloud Run functions**: función disparada por la subida de un fichero a un bucket vía **Eventarc**, con service accounts dedicadas
- ✅ **BigQuery**: carga desde Cloud Storage, *dry run* para estimar coste, **tablas particionadas** y BigQuery ML (opcional)


---

## Prerequisitos y Setup del Entorno

### Requisitos
- Cuenta Google Cloud con billing habilitado (cuenta de prueba o créditos educativos)
- Un proyecto de laboratorio en el que seas **Owner**, con la VPC `default`, cuota para las VMs y permiso para asignar IP externas
- **Cloud Shell** (todo el lab se hace desde Cloud Shell)


### Configurar el Entorno en Cloud Shell

```bash
# Comprueba que el proyecto y la cuenta activos son los del laboratorio.
gcloud config list
gcloud version
bq version

# ─── Variables de configuración ───
export PROJECT_ID=$(gcloud config get project)
export PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')
export REGION=us-central1
export ZONE=us-central1-a
export ALUMNO=$(gcloud config get account)

# Buckets (los nombres de bucket son únicos a nivel GLOBAL)
export BUCKET_LAB=$PROJECT_ID-lab-storage
export BUCKET_IN=$PROJECT_ID-entrada
export BUCKET_OUT=$PROJECT_ID-salida

gcloud config set compute/region $REGION
gcloud config set compute/zone $ZONE
gcloud config set run/region $REGION

# En una nueva sesión, recupera estas variables con: source ~/lab-computo/entorno.sh
mkdir -p ~/lab-computo
cat > ~/lab-computo/entorno.sh <<EOF
# ─── Prácticas Cómputo y Almacenamiento ───
export PROJECT_ID=$PROJECT_ID
export PROJECT_NUMBER=$PROJECT_NUMBER
export REGION=$REGION
export ZONE=$ZONE
export ALUMNO=$ALUMNO
export BUCKET_LAB=$BUCKET_LAB
export BUCKET_IN=$BUCKET_IN
export BUCKET_OUT=$BUCKET_OUT
EOF

echo "Proyecto: $PROJECT_ID ($PROJECT_NUMBER) — región $REGION"
```

Habilita las APIs:

```bash
gcloud services enable \
    iam.googleapis.com \
    iamcredentials.googleapis.com \
    logging.googleapis.com \
    compute.googleapis.com \
    storage.googleapis.com \
    run.googleapis.com \
    cloudbuild.googleapis.com \
    artifactregistry.googleapis.com \
    eventarc.googleapis.com \
    pubsub.googleapis.com \
    bigquery.googleapis.com

# Output esperado (1-2 minutos):
# Operation "operations/acf.p2-..." finished successfully.
```

Crea la carpeta de trabajo:

```bash
mkdir -p ~/lab-computo && cd ~/lab-computo
```

---

## Práctica 1: Compute Engine

### 1.1 Startup Script

El *startup script* se ejecuta como root cada vez que la VM arranca. Instala nginx y publica una página con datos sacados del **metadata server**:

```bash
# Archivo: ~/lab-computo/startup.sh
cat > startup.sh <<'EOF'
#!/bin/bash
apt-get update -y
apt-get install -y nginx

MD="http://metadata.google.internal/computeMetadata/v1"
H="Metadata-Flavor: Google"
NOMBRE=$(curl -s -H "$H" $MD/instance/name)
ZONA=$(curl -s -H "$H" $MD/instance/zone | awk -F/ '{print $NF}')
TIPO=$(curl -s -H "$H" $MD/instance/machine-type | awk -F/ '{print $NF}')
PREEMPTIBLE=$(curl -fsS -H "$H" "$MD/instance/scheduling/preemptible")

cat > /var/www/html/index.html <<HTML
<html><body style="font-family:Calibri,Arial;margin:40px">
<h1>Master Cloud Computing e IA : Compute Engine</h1>
<ul>
  <li><b>VM:</b> $NOMBRE</li>
  <li><b>Zona:</b> $ZONA</li>
  <li><b>Tipo:</b> $TIPO</li>
  <li><b>Preemptible:</b> $PREEMPTIBLE</li>
</ul>
</body></html>
HTML
systemctl restart nginx
EOF
```

### 1.2 Firewall: Solo lo Necesario

En la VPC `default` recién creada hay reglas para tráfico interno, SSH, RDP e ICMP. Para publicar la web hay que abrir el puerto 80, pero **solo a las VMs con la etiqueta** `http-server`:

```bash
gcloud compute firewall-rules create allow-http-lab \
    --network=default \
    --direction=INGRESS \
    --allow=tcp:80 \
    --target-tags=http-server \
    --source-ranges=0.0.0.0/0 \
    --description="Práctica 1: HTTP solo para VMs con tag http-server"

gcloud compute firewall-rules list \
    --format="table(name, network, sourceRanges.list(), allowed[].map().firewall_rule().list(), targetTags.list())"
```

### 1.3 Crear la VM Web

```bash
gcloud compute instances create vm-web \
    --zone=$ZONE \
    --machine-type=e2-micro \
    --image-family=debian-12 \
    --image-project=debian-cloud \
    --boot-disk-size=10GB \
    --tags=http-server \
    --metadata-from-file=startup-script=startup.sh \
    --labels=curso=master-ucm,practica=p1

# Output esperado:
# NAME    ZONE           MACHINE_TYPE  PREEMPTIBLE  INTERNAL_IP  EXTERNAL_IP   STATUS
# vm-web  us-central1-a  e2-micro                   10.128.0.3   34.x.x.x      RUNNING

export IP_WEB=$(gcloud compute instances describe vm-web --zone=$ZONE \
    --format='value(networkInterfaces[0].accessConfigs[0].natIP)')

# El startup script tarda 1-2 minutos en instalar nginx
sleep 90 && curl -s http://$IP_WEB | sed 's/<[^>]*>/ /g' | tr -s ' '
```

También puedes abrir `http://IP_WEB` en el navegador.


### 1.4 Seguridad por Defecto: Shielded VM

```bash
gcloud compute instances describe vm-web --zone=$ZONE \
    --format="yaml(shieldedInstanceConfig, shieldedInstanceIntegrityPolicy)"

# Output esperado:
# shieldedInstanceConfig:
#   enableIntegrityMonitoring: true
#   enableSecureBoot: false
#   enableVtpm: true
```

**Pregunta:** ¿qué opciones de Shielded VM vienen activas por defecto? ¿Cuál tendrías que añadir con `--shielded-secure-boot`?

### 1.5 Spot VM

Las **Spot VMs** sustituyen a las antiguas *preemptible VMs*: hasta un **91% de descuento**, sin límite de 24 h, pero Google puede pararlas en cualquier momento.

```bash
gcloud compute instances create vm-spot \
    --zone=$ZONE \
    --machine-type=e2-micro \
    --image-family=debian-12 \
    --image-project=debian-cloud \
    --tags=http-server \
    --metadata-from-file=startup-script=startup.sh \
    --provisioning-model=SPOT \
    --instance-termination-action=STOP

gcloud compute instances describe vm-spot --zone=$ZONE \
    --format="yaml(scheduling)"

# Output esperado:
# scheduling:
#   automaticRestart: false
#   instanceTerminationAction: STOP
#   onHostMaintenance: TERMINATE
#   preemptible: true
#   provisioningModel: SPOT
```


### 1.6 Snapshot del Disco

```bash
gcloud compute snapshots create snap-vm-web \
    --source-disk=vm-web \
    --source-disk-zone=$ZONE \
    --storage-location=$REGION

gcloud compute snapshots list --format="table(name, diskSizeGb, storageBytes, storageLocations.list())"
```

Reto: crea un disco nuevo a partir del snapshot (`gcloud compute disks create ... --source-snapshot=snap-vm-web`) y explica en qué se diferencia un snapshot de una **machine image**.

### 1.7 Instance Template y Managed Instance Group

```bash
# Plantilla (recurso global)
gcloud compute instance-templates create tpl-web \
    --machine-type=e2-micro \
    --image-family=debian-12 \
    --image-project=debian-cloud \
    --tags=http-server \
    --metadata-from-file=startup-script=startup.sh

# MIG zonal con 2 instancias
gcloud compute instance-groups managed create mig-web \
    --zone=$ZONE \
    --template=tpl-web \
    --size=2

# Autoescalado por CPU entre 1 y 3 VMs
gcloud compute instance-groups managed set-autoscaling mig-web \
    --zone=$ZONE \
    --min-num-replicas=1 \
    --max-num-replicas=3 \
    --target-cpu-utilization=0.60 \
    --cool-down-period=60

gcloud compute instance-groups managed list-instances mig-web --zone=$ZONE
```

Comprueba cómo el MIG **mantiene su tamaño objetivo**: borra a mano una VM del grupo y observa cómo el MIG la recrea.

```bash
VM_MIG=$(gcloud compute instance-groups managed list-instances mig-web --zone=$ZONE \
    --format="value(instance.basename())" | head -1)
gcloud compute instances delete $VM_MIG --zone=$ZONE --quiet

# Espera a que termine la reconciliación del grupo.
gcloud compute instance-groups managed list-instances mig-web --zone=$ZONE
# Output esperado: el MIG vuelve a tener su tamaño objetivo tras la reconciliación
```

**Preguntas:**
1. ¿Por qué el autoescalado bajará el grupo a 1 VM al cabo de unos minutos?
2. ¿Qué te falta para poner las VMs del MIG detrás de una única IP? (Pista: load balancer + health check)

---

## Práctica 2: Cloud Storage

> Todos los ejercicios de almacenamiento usan `gcloud storage`.

### 2.1 Crear un Bucket Seguro por Defecto

```bash
gcloud storage buckets create gs://$BUCKET_LAB \
    --location=$REGION \
    --default-storage-class=STANDARD \
    --soft-delete-duration=7d \
    --uniform-bucket-level-access \
    --public-access-prevention

gcloud storage buckets describe gs://$BUCKET_LAB \
    --format="yaml(location, default_storage_class, uniform_bucket_level_access, public_access_prevention, soft_delete_policy)"

# Output esperado:
# default_storage_class: STANDARD
# location: US-CENTRAL1
# public_access_prevention: enforced
# soft_delete_policy:
#   retentionDurationSeconds: '604800'      ← 7 días por defecto
# uniform_bucket_level_access: true
```

| Opción | Qué hace |
|--------|----------|
| `--uniform-bucket-level-access` | Desactiva las ACL por objeto: el acceso se controla **solo con IAM** |
| `--public-access-prevention` | Impide hacer público el bucket o sus objetos, aunque alguien lo intente |
| Soft delete (7 días en este bucket) | Los objetos borrados se pueden recuperar durante ese tiempo |

### 2.2 Subir Objetos en Distintas Clases

```bash
cd ~/lab-computo
for i in 1 2 3; do echo "Informe $i — $(date)" > informe-$i.txt; done

# Clase por defecto del bucket (Standard)
gcloud storage cp informe-1.txt gs://$BUCKET_LAB/

# Clase explícita por objeto
gcloud storage cp informe-2.txt gs://$BUCKET_LAB/ --storage-class=NEARLINE
gcloud storage cp informe-3.txt gs://$BUCKET_LAB/ --storage-class=COLDLINE

for i in 1 2 3; do
  gcloud storage objects describe "gs://$BUCKET_LAB/informe-$i.txt" --format="table(name,storage_class)"
done

# Cambiar la clase de un objeto existente (reescritura)
gcloud storage objects update gs://$BUCKET_LAB/informe-1.txt --storage-class=ARCHIVE
```

| Clase | Duración mínima | Uso típico |
|-------|-----------------|------------|
| Standard | — | Datos calientes |
| Nearline | 30 días | Acceso ~1 vez al mes |
| Coldline | 90 días | Acceso ~1 vez al trimestre |
| Archive | 365 días | Archivo y cumplimiento normativo |
| Rapid (nueva) | — | Solo en **buckets zonales**: latencia muy baja para IA/analítica |

**Pregunta:** acabas de pasar `informe-1.txt` a Archive. Si lo borras mañana, ¿qué se te cobra?

### 2.3 Versionado de Objetos

```bash
gcloud storage buckets update gs://$BUCKET_LAB --versioning

echo "Versión 2" > informe-2.txt && gcloud storage cp informe-2.txt gs://$BUCKET_LAB/
echo "Versión 3" > informe-2.txt && gcloud storage cp informe-2.txt gs://$BUCKET_LAB/

# Listar TODAS las versiones (con número de generación)
gcloud storage ls -a gs://$BUCKET_LAB/informe-2.txt

# Output esperado:
# gs://...-lab-storage/informe-2.txt#1790000000000001
# gs://...-lab-storage/informe-2.txt#1790000000000002
# gs://...-lab-storage/informe-2.txt#1790000000000003

# Leer una versión antigua
gcloud storage ls -a "gs://$BUCKET_LAB/informe-2.txt" | sort -t'#' -k2,2n | head -1 | xargs -r gcloud storage cat
```

### 2.4 Lifecycle Management

```bash
cat > lifecycle.json <<'EOF'
{
  "rule": [
    {
      "action": {"type": "SetStorageClass", "storageClass": "NEARLINE"},
      "condition": {"age": 30, "matchesStorageClass": ["STANDARD"]}
    },
    {
      "action": {"type": "SetStorageClass", "storageClass": "COLDLINE"},
      "condition": {"age": 90, "matchesStorageClass": ["NEARLINE"]}
    },
    {
      "action": {"type": "Delete"},
      "condition": {"age": 365}
    },
    {
      "action": {"type": "Delete"},
      "condition": {"numNewerVersions": 2, "isLive": false}
    }
  ]
}
EOF

gcloud storage buckets update gs://$BUCKET_LAB --lifecycle-file=lifecycle.json
gcloud storage buckets describe gs://$BUCKET_LAB --raw --format="json(lifecycle)"
```

**Pregunta:** explica con tus palabras qué hace la cuarta regla.

### 2.5 Soft Delete: Recuperar un Objeto Borrado

```bash
gcloud storage rm gs://$BUCKET_LAB/informe-3.txt --all-versions

# El objeto ya no aparece...
gcloud storage ls gs://$BUCKET_LAB/

# ...pero sigue en soft delete
gcloud storage ls --soft-deleted -a gs://$BUCKET_LAB/

# Restaurarlo (este objeto tiene una sola generación en el ejercicio)
gcloud storage restore --all-versions "gs://$BUCKET_LAB/informe-3.txt"
gcloud storage ls gs://$BUCKET_LAB/
```

> El soft delete también cobra almacenamiento durante su retención. En buckets de datos temporales se puede reducir o desactivar con `--soft-delete-duration`.

### 2.6 Autoclass

Autoclass mueve cada objeto de clase **según su acceso real**, sin reglas. Es **incompatible** con las reglas `SetStorageClass` del lifecycle, así que lo probamos en un bucket aparte:

```bash
gcloud storage buckets create gs://$BUCKET_LAB-autoclass \
    --location=$REGION \
    --uniform-bucket-level-access \
    --public-access-prevention \
    --enable-autoclass

gcloud storage buckets describe gs://$BUCKET_LAB-autoclass --format="yaml(autoclass)"
```

**Pregunta:** ¿cuándo elegirías Autoclass y cuándo un lifecycle a mano?


---

## Práctica 3: Cloud Run functions con Eventarc

Construimos un pequeño pipeline orientado a eventos: **al subir un CSV a `-entrada`**, una función lo analiza y deja un resumen JSON en **`-salida`**.

> Desde 2024, *Cloud Functions* se llama **Cloud Run functions**: se despliegan como servicios de Cloud Run (`gcloud run deploy --function`) y los eventos llegan vía **Eventarc**.

### 3.1 Buckets de Entrada y Salida

```bash
for b in $BUCKET_IN $BUCKET_OUT; do
  gcloud storage buckets create gs://$b \
      --location=$REGION \
      --uniform-bucket-level-access \
      --public-access-prevention
done
```

> **Usamos dos buckets a propósito:** si la función escribiera en el mismo bucket que la dispara, cada resumen generaría otra invocación. Con dos buckets solo las subidas a entrada activan la función.

### 3.2 Service Accounts Dedicadas (mínimo privilegio)

```bash
# SA con la que CORRE la función
gcloud iam service-accounts create sa-fn-procesar --display-name="Runtime de procesar-csv"
export SA_FN=sa-fn-procesar@$PROJECT_ID.iam.gserviceaccount.com

# SA que usa Eventarc para INVOCAR la función
gcloud iam service-accounts create sa-eventarc --display-name="Trigger Eventarc procesar-csv"
export SA_TRIGGER=sa-eventarc@$PROJECT_ID.iam.gserviceaccount.com

# La función solo lee de -entrada y solo escribe en -salida (bindings a nivel de bucket)
gcloud storage buckets add-iam-policy-binding gs://$BUCKET_IN \
    --member="serviceAccount:$SA_FN" --role="roles/storage.objectViewer"
gcloud storage buckets add-iam-policy-binding gs://$BUCKET_OUT \
    --member="serviceAccount:$SA_FN" --role="roles/storage.objectCreator"

# El trigger necesita recibir eventos
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:$SA_TRIGGER" --role="roles/eventarc.eventReceiver" \
    --condition=None

# El service agent de Cloud Storage publica los eventos en Pub/Sub
GCS_AGENT=$(
  curl -fsS \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    "https://storage.googleapis.com/storage/v1/projects/${PROJECT_ID}/serviceAccount" |
  jq -er '.email_address | select(type == "string" and length > 0)'
) && {
  printf 'Agente de Cloud Storage: <%s>\n' "$GCS_AGENT"

  gcloud projects add-iam-policy-binding "$PROJECT_ID" \
    --member="serviceAccount:${GCS_AGENT}" \
    --role="roles/pubsub.publisher" \
    --condition=None \
    --format=none
}
```

| Identidad | Tipo | Rol | Ámbito |
|-----------|------|-----|--------|
| `sa-fn-procesar` | Gestionada por el usuario | `storage.objectViewer` / `storage.objectCreator` | Bucket entrada / salida |
| `sa-eventarc` | Gestionada por el usuario | `eventarc.eventReceiver` + `run.invoker` | Proyecto / servicio |
| `service-…@gs-project-accounts…` | Service agent | `pubsub.publisher` | Proyecto |


### 3.3 Código de la Función

```bash
mkdir -p ~/lab-computo/procesar-csv && cd ~/lab-computo/procesar-csv
```
Edita el archivo main.py con nano o vi

```python
# Archivo: ~/lab-computo/procesar-csv/main.py
"""
Cloud Run function disparada por google.cloud.storage.object.v1.finalized.
Lee un CSV del bucket de entrada y escribe un resumen JSON en el bucket de salida.
"""
import csv
import io
import json
import os
from datetime import datetime, timezone

import functions_framework
from cloudevents.http import CloudEvent
from google.api_core.exceptions import PreconditionFailed
from google.cloud import storage

BUCKET_OUT = os.environ["BUCKET_OUT"]
client = storage.Client()


@functions_framework.cloud_event
def procesar_csv(cloud_event: CloudEvent) -> None:
    data = cloud_event.data
    bucket, nombre = data["bucket"], data["name"]
    print(f"📥 Evento {cloud_event['type']} → gs://{bucket}/{nombre}")

    if not nombre.lower().endswith(".csv"):
        print("⏭  No es un CSV, se ignora")
        return

    generacion = int(data["generation"])
    objeto = client.bucket(bucket).blob(nombre, generation=generacion)
    contenido = objeto.download_as_text(encoding="utf-8-sig")
    lector = csv.DictReader(io.StringIO(contenido))
    columnas = lector.fieldnames or []
    filas = list(lector)

    resumen = {
        "origen": f"gs://{bucket}/{nombre}",
        "procesado_en": datetime.now(timezone.utc).isoformat(),
        "filas": len(filas),
        "columnas": columnas,
        "muestra": filas[:3],
    }

    # Una salida por generación: una segunda entrega del evento conserva el resultado.
    destino = f"resumenes/{nombre.rsplit('.', 1)[0]}-{generacion}.json"
    try:
        client.bucket(BUCKET_OUT).blob(destino).upload_from_string(
            json.dumps(resumen, ensure_ascii=False, indent=2),
            content_type="application/json",
            if_generation_match=0,
        )
    except PreconditionFailed:
        print(f"Ya se procesó la generación {generacion}")
        return
    print(f"✅ {len(filas)} filas → gs://{BUCKET_OUT}/{destino}")
```

```bash
cat > requirements.txt <<'EOF'
functions-framework==3.*
cloudevents==1.*
google-cloud-storage==3.*
EOF
```

> Guarda el bloque Python completo como `main.py` en la misma carpeta que `requirements.txt`. Puedes usar el editor integrado de Cloud Shell.

### 3.4 Desplegar la Función

Cloud Build necesita una identidad para construir la imagen desde el código fuente. Crea una cuenta dedicada y selecciónala explícitamente en el despliegue. Si el CLI ofrece crear el repositorio regional `cloud-run-source-deploy`, acepta su creación.

```bash
gcloud iam service-accounts create sa-build-csv --display-name="Build de procesar-csv"
SA_BUILD="sa-build-csv@$PROJECT_ID.iam.gserviceaccount.com"

# Esperamos un par de minutos a la propagación de IAM

gcloud projects add-iam-policy-binding "$PROJECT_ID" \
    --member="serviceAccount:$SA_BUILD" --role=roles/run.builder --condition=None
```

```bash
cd ~/lab-computo/procesar-csv

gcloud run deploy procesar-csv \
    --source . \
    --function=procesar_csv \
    --build-service-account="projects/$PROJECT_ID/serviceAccounts/$SA_BUILD" \
    --base-image=python313 \
    --region=$REGION \
    --service-account=$SA_FN \
    --set-env-vars=BUCKET_OUT=$BUCKET_OUT \
    --no-allow-unauthenticated \
    --max-instances=5

# Solo la SA del trigger puede invocarla
gcloud run services add-iam-policy-binding procesar-csv \
    --region=$REGION \
    --member="serviceAccount:$SA_TRIGGER" \
    --role="roles/run.invoker"
```

### 3.5 Crear el Trigger de Eventarc

```bash
gcloud eventarc triggers create trg-procesar-csv \
    --location=$REGION \
    --destination-run-service=procesar-csv \
    --destination-run-region=$REGION \
    --event-filters="type=google.cloud.storage.object.v1.finalized" \
    --event-filters="bucket=$BUCKET_IN" \
    --service-account=$SA_TRIGGER

gcloud eventarc triggers list --location=$REGION

# Output esperado:
# NAME              TYPE                                         DESTINATION        ACTIVE
# trg-procesar-csv  google.cloud.storage.object.v1.finalized     Cloud Run service: procesar-csv  Yes
```

> El trigger puede tardar **hasta 2 minutos** en estar activo. El bucket y el trigger deben estar **en la misma región**.

### 3.6 Obtener el CSV y Probar la Función

Google publica `us-states.csv` en su bucket de ejemplos. Contiene una fila por estado. La primera línea es la cabecera; las dos columnas son de texto. Puedes [descargar el CSV en el navegador](https://storage.googleapis.com/cloud-samples-data/bigquery/us-states/us-states.csv) o copiarlo con el siguiente bloque. Espera a que el trigger esté activo antes de subirlo.

```bash
cd ~/lab-computo

# CSV de ejemplo: estados de EE. UU. (dataset público de Google)
gcloud storage cp gs://cloud-samples-data/bigquery/us-states/us-states.csv .
head -3 us-states.csv

# Subirlo al bucket de entrada → dispara la función
gcloud storage cp us-states.csv gs://$BUCKET_IN/

# La generación identifica esta subida incluso si repites la prueba.
GEN=$(gcloud storage objects describe "gs://$BUCKET_IN/us-states.csv" --format='value(generation)')
RESUMEN="gs://$BUCKET_OUT/resumenes/us-states-${GEN}.json"
for intento in {1..24}; do
  if gcloud storage cat "$RESUMEN" 2>/dev/null; then break; fi
  sleep 5
done
# Si no aparece el JSON, consulta los logs del bloque siguiente.

# Output esperado:
# {
#   "origen": "gs://...-entrada/us-states.csv",
#   "procesado_en": "2026-10-...",
#   "filas": 50,
#   "columnas": ["name", "post_abbr"],
#   "muestra": [{"name": "Alabama", "post_abbr": "AL"}, ...]
# }
```

Ver los logs de la función:

```bash
gcloud logging read \
    'resource.type="cloud_run_revision" AND resource.labels.service_name="procesar-csv"' \
    --limit=10 --format="value(timestamp, textPayload)"
```

### 3.7 Comprobar el Mínimo Privilegio

```bash
# Sube un fichero que no es CSV: la función lo ignora
echo "hola" > nota.txt && gcloud storage cp nota.txt gs://$BUCKET_IN/

# Comprueba en los logs el mensaje «No es un CSV» y que no se genera otro JSON.
```

**Preguntas:**
1. ¿Por qué la función no es pública (`--no-allow-unauthenticated`) y aun así recibe los eventos?
2. ¿Qué tres identidades intervienen en el flujo y qué permiso usa cada una?
3. ¿Qué ocurriría con el resumen si Eventarc entregase dos veces el mismo evento?

---

## Práctica 4: BigQuery

### 4.1 Crear el Dataset y Cargar el CSV desde Cloud Storage

```bash
bq --project_id="$PROJECT_ID" --location=US mk --dataset \
    --description="Práctica 4 - BigQuery" "$PROJECT_ID:lab_bq"

# Usa el CSV original de la práctica 3. El JSON del bucket de salida sirve de control.
bq --project_id="$PROJECT_ID" --location=US load \
    --replace --source_format=CSV --skip_leading_rows=1 \
    "$PROJECT_ID:lab_bq.us_states" "gs://$BUCKET_IN/us-states.csv" \
    'name:STRING,post_abbr:STRING'

bq show --schema --format=prettyjson "$PROJECT_ID:lab_bq.us_states"
bq head -n 5 "$PROJECT_ID:lab_bq.us_states"
bq --project_id="$PROJECT_ID" --location=US query --use_legacy_sql=false \
    'SELECT COUNT(*) AS estados, COUNT(DISTINCT post_abbr) AS abreviaturas FROM lab_bq.us_states'

# Resultado esperado: 50 estados y 50 abreviaturas distintas.
```

**Comprobación:** compara `estados` con `filas` en el JSON de la función. La carga omite la cabecera y sustituye la tabla de este ejercicio si repites el comando. Si empiezas directamente en BigQuery, crea el bucket de entrada como en 3.1 y copia el fichero con `gcloud storage cp gs://cloud-samples-data/bigquery/us-states/us-states.csv "gs://$BUCKET_IN/us-states.csv"`.

> Usamos `US` para poder consultar también los datasets públicos de Austin y de pingüinos de los apartados siguientes. El bucket de entrada está en Iowa (`us-central1`), compatible con esta carga.

### 4.2 Estimar el Coste Antes de Ejecutar (dry run)

En el modelo **on-demand** se paga por bytes leídos (el primer **1 TiB al mes es gratis**). Antes de lanzar una query grande, mide:

```bash
# SELECT * — lee todas las columnas
bq --project_id="$PROJECT_ID" --location=US query --use_legacy_sql=false --dry_run '
SELECT * FROM `bigquery-public-data.austin_bikeshare.bikeshare_trips`'

# Solo dos columnas
bq --project_id="$PROJECT_ID" --location=US query --use_legacy_sql=false --dry_run '
SELECT start_time, duration_minutes FROM `bigquery-public-data.austin_bikeshare.bikeshare_trips`'

# Output esperado (aproximado):
# Query successfully validated. Assuming the tables are not modified,
# running this query will process XXX bytes of data.
```

**Pregunta:** ¿cuántas veces más datos lee el `SELECT *`? ¿Por qué? (Pista: almacenamiento columnar.)

### 4.3 Tabla Particionada y Clusterizada

```bash
bq --project_id="$PROJECT_ID" --location=US query --use_legacy_sql=false '
CREATE OR REPLACE TABLE lab_bq.viajes
PARTITION BY DATE(start_time)
CLUSTER BY subscriber_type
AS
SELECT trip_id, subscriber_type, start_time, duration_minutes, start_station_name
FROM `bigquery-public-data.austin_bikeshare.bikeshare_trips`
WHERE DATE(start_time) >= DATE "2023-01-01"
  AND DATE(start_time) <  DATE "2024-01-01"'

# Comparar bytes leídos con y sin filtro por la columna de partición
bq --project_id="$PROJECT_ID" --location=US query --use_legacy_sql=false --dry_run '
SELECT COUNT(*) FROM lab_bq.viajes WHERE subscriber_type = "Walk Up"'

bq --project_id="$PROJECT_ID" --location=US query --use_legacy_sql=false --dry_run '
SELECT COUNT(*) FROM lab_bq.viajes
WHERE DATE(start_time) BETWEEN "2023-01-01" AND "2023-01-31"
  AND subscriber_type = "Walk Up"'
```

Ejecuta la segunda query de verdad y anota los **bytes procesados** y los **bytes facturados** que muestra la consola (**BigQuery Studio → Job information**).

### 4.4 Consultas de Análisis

```sql
-- Ejecutar en BigQuery Studio (consola) o con bq --project_id="$PROJECT_ID" --location=US query --use_legacy_sql=false '...'

-- Top 5 estaciones de salida en 2023
SELECT start_station_name, COUNT(*) AS viajes
FROM lab_bq.viajes
WHERE DATE(start_time) BETWEEN "2023-01-01" AND "2023-12-31"
GROUP BY start_station_name
ORDER BY viajes DESC
LIMIT 5;

-- Duración media por tipo de usuario y mes
SELECT
  FORMAT_DATE("%Y-%m", DATE(start_time)) AS mes,
  subscriber_type,
  ROUND(AVG(duration_minutes), 1) AS duracion_media
FROM lab_bq.viajes
WHERE DATE(start_time) >= "2023-01-01"
GROUP BY mes, subscriber_type
ORDER BY mes, duracion_media DESC
LIMIT 20;
```

### 4.5 BigQuery ML (opcional)

Entrena un modelo con SQL, sin mover los datos:

```sql
CREATE OR REPLACE MODEL lab_bq.modelo_pinguinos
OPTIONS (model_type = 'linear_reg', input_label_cols = ['body_mass_g']) AS
SELECT *
FROM `bigquery-public-data.ml_datasets.penguins`
WHERE body_mass_g IS NOT NULL;

-- Métricas del modelo
SELECT * FROM ML.EVALUATE(MODEL lab_bq.modelo_pinguinos);

-- Predicciones
SELECT predicted_body_mass_g, species, island, sex
FROM ML.PREDICT(MODEL lab_bq.modelo_pinguinos,
  (SELECT * FROM `bigquery-public-data.ml_datasets.penguins` WHERE body_mass_g IS NOT NULL LIMIT 5));
```

**Preguntas:**
1. ¿Cuándo te compensa pasar del modelo **on-demand** a una **edición** (Standard / Enterprise / Enterprise Plus)?
2. ¿Qué tabla de esta práctica es candidata a una política de expiración de particiones?

---

## Comandos Útiles y Mejores Prácticas

### Comandos Útiles

```bash
# Compute Engine
gcloud compute machine-types list --zones=$ZONE --filter="name~'^(e2|n4|c4)'" --limit=20
gcloud compute images list --filter="family~debian"
gcloud compute ssh vm-web --zone=$ZONE

# Cloud Storage
gcloud storage du -s gs://$BUCKET_LAB                 # tamaño total
gcloud storage ls -L gs://$BUCKET_LAB/informe-1.txt          # metadatos y clase
gcloud storage rsync ~/lab-computo/procesar-csv gs://$BUCKET_LAB/codigo --recursive --dry-run

# Cloud Run functions
gcloud run services list --region="$REGION"
gcloud run revisions list --service=procesar-csv --region=$REGION
gcloud run services describe procesar-csv --region=$REGION --format=export > servicio.yaml

# BigQuery
bq ls                                            # datasets
bq ls lab_bq                                     # tablas
bq show --format=prettyjson lab_bq.viajes        # metadatos (particionado, tamaño)
bq ls -j -n 10                                   # últimos jobs
```

### Mejores Prácticas Aplicadas

**1. Compute Engine**
- ✅ Firewall por *network tags*, no abierto a todas las VMs
- ✅ *Startup scripts* para que la VM sea reproducible (y reutilizable en un template)
- ✅ Spot VMs para cargas tolerantes a interrupciones
- ✅ MIG con autoescalado y reposición de instancias en lugar de VMs sueltas
- ✅ Labels (`curso`, `practica`) para identificar costes

**2. Cloud Storage**
- ✅ Uniform bucket-level access + Public Access Prevention desde la creación
- ✅ Lifecycle o Autoclass para no pagar Standard por datos fríos
- ✅ Versionado + soft delete para protegerse de borrados
- ✅ Signed URLs firmadas por impersonación, sin claves
- ✅ `gcloud storage` en lugar de `gsutil`

**3. Cloud Run functions**
- ✅ Despliegue desde código fuente (buildpacks), sin gestionar imágenes a mano
- ✅ Una service account por función, con permisos a nivel de bucket
- ✅ Funciones privadas, invocadas solo por la SA del trigger
- ✅ Buckets de entrada y salida separados (sin bucles de eventos)

**4. BigQuery**
- ✅ Dry run antes de ejecutar queries grandes
- ✅ Seleccionar solo las columnas necesarias
- ✅ Particionado por fecha y clustering por la columna de filtro habitual
- ✅ Dataset y origen de la carga en ubicaciones compatibles

### Preguntas de Repaso

1. Una VM del MIG deja de responder por HTTP, pero sigue encendida. ¿Qué comprobación añadirías para que el grupo la sustituya?
2. ¿Qué pasa con los datos de un objeto Archive que borras a los 10 días?
3. ¿Por qué Cloud Run functions necesita Eventarc para reaccionar a Cloud Storage, y qué papel juega Pub/Sub?
4. Diseña la combinación de clases y reglas de lifecycle para logs que se consultan la primera semana y se guardan 5 años por normativa.
5. En BigQuery, ¿qué tiene más impacto en el coste de una query: el número de filas devueltas o las columnas leídas?



---

## Conclusión

Has recorrido los servicios core de cómputo y almacenamiento de Google Cloud con ejemplos funcionales:

✅ **Compute Engine**: VM web con startup script, firewall por tags, Shielded VM, Spot VM, snapshot y MIG autoescalado
✅ **Cloud Storage**: clases, versionado, lifecycle, soft delete, Autoclass y signed URLs sin claves
✅ **Cloud Run functions + Eventarc**: pipeline orientado a eventos con service accounts de mínimo privilegio
✅ **BigQuery**: carga desde GCS, dry run, particionado, clustering y BigQuery ML


---

## Práctica 5: Destrucción de Recursos y Comprobación de Costes

Ejecuta esta práctica al terminar las consultas. Recupera las variables en Cloud Shell y comprueba el identificador que aparece en pantalla. Elige **una** vía: 5.1 si puedes dar de baja el proyecto completo, o 5.2 si necesitas conservarlo.

```bash
source ~/lab-computo/entorno.sh
gcloud config set project "${PROJECT_ID:?Falta el proyecto del laboratorio}"
gcloud projects describe "$PROJECT_ID" --format='table(projectId,name,projectNumber)'
```


### 5.1 Conservar el proyecto y eliminar los recursos de la práctica

Ejecuta los bloques correspondientes a los ejercicios que completaste. Comprueba que los nombres coinciden con tus recursos, especialmente si el proyecto es compartido. Si aparece un error de permisos, queda pendiente el recurso indicado.

**1. Detener los eventos y el cómputo.** Elimina primero el trigger para que la función deje de recibir eventos. Borra el grupo gestionado antes de las VMs independientes para que el grupo no reponga instancias.

```bash
gcloud eventarc triggers delete trg-procesar-csv --location="$REGION" --quiet
gcloud run services delete procesar-csv --region="$REGION" --quiet

gcloud compute instance-groups managed delete mig-web --zone="$ZONE" --quiet
gcloud compute instance-templates delete tpl-web --quiet
gcloud compute instances delete vm-web --zone="$ZONE" --quiet
gcloud compute instances delete vm-spot --zone="$ZONE" --quiet
gcloud compute snapshots delete snap-vm-web --quiet
gcloud compute firewall-rules delete allow-http-lab --quiet
```

Si completaste el reto 1.6, el disco restaurado tiene un nombre que elegiste tú y existe independientemente del snapshot. Localízalo y bórralo tras comprobar su nombre y zona.

```bash
gcloud compute disks list --format='table(name,zone.basename(),sizeGb,users)'
# Solo para el disco adicional del reto; sustituye ambos valores.
# gcloud compute disks delete NOMBRE_DEL_DISCO --zone=ZONA_DEL_DISCO
```

**2. Eliminar los datos analíticos y la imagen.** El borrado recursivo de `lab_bq` incluye sus tablas y el modelo opcional. En Artifact Registry elimina el paquete de la función con sus versiones. El repositorio puede contener imágenes de otros servicios.

```bash
bq rm -r -f -d "$PROJECT_ID:lab_bq"
REPO="$REGION-docker.pkg.dev/$PROJECT_ID/cloud-run-source-deploy"
gcloud artifacts docker images list "$REPO" --include-tags
gcloud artifacts docker images delete "$REPO/procesar-csv" --delete-tags --quiet
```

**3. Eliminar los cuatro buckets y sus versiones.** Desactiva primero el borrado recuperable (*soft delete*) en cada bucket dedicado al laboratorio y espera a que se propague el cambio. El borrado recursivo sobre la URL del bucket elimina también sus versiones de objetos y el propio bucket.

```bash
for b in "$BUCKET_LAB" "$BUCKET_LAB-autoclass" "$BUCKET_IN" "$BUCKET_OUT"; do
  if gcloud storage buckets update "gs://$b" --clear-soft-delete; then
    sleep 35
    gcloud storage rm --recursive "gs://$b"
  fi
done
```

Las generaciones borradas **antes** del cambio conservan su plazo original. También puede aparecer un cargo puntual por eliminación anticipada de objetos Nearline, Coldline o Archive usados en la práctica 2. [Borrado recuperable](https://docs.cloud.google.com/storage/docs/soft-delete) · [Duración mínima por clase](https://cloud.google.com/storage/pricing#early-delete)

**4. Revisar los ficheros auxiliares del despliegue.** El despliegue desde código fuente puede dejar archivos en un bucket de staging compartido. Lista los buckets del proyecto y revisa los objetos del bucket de fuentes que corresponda. En un proyecto compartido, elimina únicamente los archivos que puedas atribuir al build de `procesar-csv`.

```bash
gcloud storage buckets list --project="$PROJECT_ID" --format='table(name,location)'
# Sustituye por el bucket y el objeto identificados en el historial del build.
# gcloud storage ls --recursive "gs://BUCKET_DE_FUENTES"
# gcloud storage rm "gs://BUCKET_DE_FUENTES/RUTA_EXACTA_DEL_ARCHIVO"
```

**5. Retirar las identidades del laboratorio.**

```bash
# ─── Service accounts ───
for binding in 'sa-build-csv roles/run.builder' 'sa-eventarc roles/eventarc.eventReceiver'; do
  read -r cuenta rol <<< "$binding"
  gcloud projects remove-iam-policy-binding "$PROJECT_ID" \
      --member="serviceAccount:$cuenta@$PROJECT_ID.iam.gserviceaccount.com" \
      --role="$rol" --condition=None --quiet
done
for sa in sa-firmante sa-fn-procesar sa-eventarc sa-build-csv; do
  gcloud iam service-accounts delete $sa@$PROJECT_ID.iam.gserviceaccount.com --quiet
done
# El agente de Storage es compartido. Solo si añadiste el rol para este lab
# y ningún otro trigger lo usa, ejecuta las tres líneas siguientes sin el "# ".
# gcloud projects remove-iam-policy-binding "$PROJECT_ID" \
#     --member="serviceAccount:$(gcloud storage service-agent --project="$PROJECT_ID")" \
#     --role=roles/pubsub.publisher --condition=None
```

### 5.2 Verificar el cierre

**Si conservaste el proyecto**, ejecuta este inventario. Comprueba que han desaparecido `mig-web`, sus VMs y discos, `vm-web`, `vm-spot`, `snap-vm-web`, la función, su trigger, el paquete `procesar-csv`, los cuatro buckets y el dataset `lab_bq`. En un proyecto compartido seguirán apareciendo recursos de otros ejercicios.

```bash
gcloud compute instance-groups managed list
gcloud compute instances list
gcloud compute disks list
gcloud compute snapshots list
gcloud eventarc triggers list --location="$REGION"
gcloud run services list --region="$REGION"
gcloud artifacts docker images list "$REGION-docker.pkg.dev/$PROJECT_ID/cloud-run-source-deploy"
gcloud storage buckets list --format='value(name)'
bq ls --project_id="$PROJECT_ID"
```

**En ambos casos**, abre **Facturación → Informes**, filtra por el ID del proyecto y agrupa por servicio. Compara los días posteriores al cierre con el último día de práctica. Los datos de facturación llegan con retraso. Si aparecen costes en días de uso posteriores, identifica el servicio y revisa sus recursos o su política de retención. [Informes de Cloud Billing](https://docs.cloud.google.com/billing/docs/how-to/reports)
