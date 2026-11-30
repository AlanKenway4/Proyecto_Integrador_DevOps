# Online Boutique - Proyecto Integrador DevOps

Implementación de prácticas DevOps sobre la aplicación **Online Boutique**, integrando infraestructura como código, integración y despliegue continuo, Kubernetes, Helm, Ansible y Vault para automatizar el despliegue y mejorar la administración de la configuración y los secretos.

El proyecto parte de [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo), una aplicación de comercio electrónico de demostración distribuida bajo la licencia Apache 2.0. Las modificaciones de este repositorio corresponden al Proyecto Integrador de la Metodología DevOps.

**Resultado final (30 de noviembre de 2026):** se completó el pipeline de CI/CD con credenciales obtenidas desde Vault, la construcción y publicación de 12 imágenes en Docker Hub, el despliegue automático con Helm y una compra simulada en la aplicación.

---

## El problema

Online Boutique es una aplicación basada en microservicios que requiere diferentes procesos para construir imágenes, publicar contenedores, desplegar servicios y administrar información sensible.

Realizar estos procesos manualmente incrementa el riesgo de errores, configuraciones inconsistentes y exposición de credenciales. Además, cada actualización puede requerir repetir tareas de construcción y despliegue.

El objetivo del proyecto fue aplicar una metodología DevOps para automatizar estos procesos y crear un flujo de trabajo reproducible, organizado y con controles de acceso para las credenciales.

Desde la perspectiva del cliente, la finalidad es mantener disponible una tienda en línea que permita consultar productos, agregar artículos al carrito, cambiar la moneda, calcular envíos y completar compras simuladas, sin que cada actualización dependa de configurar manualmente todos los servicios.

---

## La propuesta

Durante la Fase I se propuso implementar un flujo DevOps para automatizar la infraestructura, construcción, publicación y despliegue de los microservicios de Online Boutique.

La solución utiliza:

- **Terraform** para administrar infraestructura como código.
- **Docker** para construir las imágenes de los microservicios.
- **Docker Hub** como registro definitivo de las imágenes.
- **GitHub Actions** para automatizar procesos de CI/CD.
- **Kubernetes y Kind** para ejecutar la aplicación en un clúster local.
- **Helm** para administrar el despliegue.
- **Ansible** para automatizar la configuración del servidor Vault.
- **HashiCorp Vault** para administrar secretos.
- **AWS EC2** para ejecutar Vault fuera del clúster.
- **Git y GitHub** para control de versiones.
- **Trello** para planeación y seguimiento del proyecto.

La propuesta busca reducir tareas manuales, limitar el acceso a las credenciales y mantener un proceso de despliegue consistente.

### Planeación y control de versiones

Se utilizó Trello con un tablero Kanban y la estrategia GitHub Flow. Las funcionalidades se desarrollaron en ramas independientes, se registraron mediante commits y se integraron a `main` mediante Pull Requests. Las correcciones finales de los workflows y la documentación se realizaron directamente en `main`.

---

## Arquitectura

```mermaid
flowchart TD
    DEV[Desarrollador] -->|git push| GH[GitHub - main]
    GH --> CI[GitHub Actions - CI Docker]
    TF[Terraform] --> KIND[Kind - Kubernetes local]
    TF --> EC2[AWS EC2]
    AN[Ansible] -->|Configura| EC2
    EC2 --> V[Vault - KV v2]
    CI -->|Token de solo lectura| V
    V -->|Credenciales Docker Hub| CI
    CI -->|Construye y publica 12 imágenes| DH[Docker Hub]
    CI -->|CI exitoso| CD[GitHub Actions - CD Helm]
    CD --> RUNNER[Runner self-hosted Windows]
    RUNNER -->|Helm upgrade| KIND
    DH -->|Descarga imágenes| KIND
    KIND --> APP[Online Boutique]
    APP -->|Port forwarding| USER[Navegador - localhost:8080]
```

Vault se ejecuta fuera del clúster Kubernetes, en una instancia EC2 de AWS con almacenamiento en disco. GitHub Actions obtiene desde Vault las credenciales de Docker Hub mediante un token de solo lectura.

La integración continua se ejecuta en runners alojados por GitHub. Cuando termina correctamente, el despliegue continuo se activa mediante `workflow_run` y utiliza un runner self-hosted de Windows para acceder al clúster Kind local y ejecutar Helm.

Docker Hub es el registro definitivo del proyecto. GHCR se utilizó durante la Fase II inicial, pero fue sustituido al integrar Vault con el pipeline principal.

---

## Tecnologías usadas

| Herramienta | Función en el proyecto |
|---|---|
| Git / GitHub | Control de versiones y repositorio |
| Trello | Planeación Kanban |
| Terraform | Infraestructura local y EC2 |
| AWS EC2 | Servidor externo de Vault |
| Ansible | Aprovisionamiento y configuración de Vault |
| HashiCorp Vault | Gestión de secretos y políticas |
| GitHub Actions | Integración y despliegue continuo |
| Docker / Docker Hub | Construcción y publicación de imágenes |
| Docker Desktop / Kind | Clúster Kubernetes local |
| kubectl | Administración y verificación del clúster |
| Helm | Despliegue y actualización de la aplicación |
| WSL / Ubuntu / PowerShell | Entornos de administración y ejecución |

---

# Cómo funciona

## Infraestructura con Terraform

Durante la Fase II se administró el clúster local `online-boutique` mediante Terraform y Kind. El archivo `terraform_local/main.tf` contiene la configuración del clúster. El siguiente fragmento corresponde al recurso utilizado:

```hcl
resource "kind_cluster" "online_boutique" {
  name           = "online-boutique"
  wait_for_ready = true
}
```

La opción `wait_for_ready` permite esperar a que el clúster esté disponible antes de finalizar su aprovisionamiento. Se comprobó la reproducibilidad de la infraestructura mediante una prueba de destrucción y recreación del clúster durante la Fase II.

Durante la Fase III se utilizó `terraform_fase3/main.tf` para crear la infraestructura externa de Vault en AWS. Los principales recursos son:

- Instancia EC2 Ubuntu de tipo `t3.micro`.
- Security Group con reglas de SSH y acceso al puerto `8200`.
- Key Pair para conexión SSH.
- Disco asociado a la instancia para el almacenamiento de Vault.

Para inicializar y aplicar la configuración desde la raíz del repositorio:

```bash
cd terraform_fase3
terraform init
terraform validate
terraform plan
terraform apply
terraform output
```

Cuando se reinicia el laboratorio de AWS Academy, la IP pública de EC2 puede cambiar. Si la instancia ya existe, el estado de Terraform puede actualizarse sin crear o eliminar recursos:

```bash
terraform apply -refresh-only
terraform output
```

---

## Pipeline CI/CD con GitHub Actions y Helm

El repositorio contiene tres workflows principales del proyecto:

| Archivo | Función |
|---|---|
| [fase2-ci.yml](.github/workflows/fase2-ci.yml) | Obtiene credenciales desde Vault, autentica Docker Hub y construye y publica las imágenes |
| [fase2-cd.yml](.github/workflows/fase2-cd.yml) | Despliega la aplicación con Helm mediante el runner local |
| [vault-demo.yml](.github/workflows/vault-demo.yml) | Comprueba de manera independiente la lectura de secretos y la autenticación en Docker Hub |

El workflow `Fase II - CI Docker` se ejecuta con cada push a `main` o mediante una ejecución manual. Utiliza una matriz de 11 servicios y un job independiente para `cartservice`, debido a que este último tiene un contexto de construcción diferente.

Las 12 imágenes construidas y publicadas son:

| | | |
|---|---|---|
| adservice | checkoutservice | currencyservice |
| emailservice | frontend | loadgenerator |
| paymentservice | productcatalogservice | recommendationservice |
| shippingservice | shoppingassistantservice | cartservice |

Cada job recupera las credenciales desde Vault, inicia sesión en Docker Hub y construye su imagen mediante Docker Buildx. Este fragmento del workflow muestra la construcción y publicación de los servicios de la matriz:

```yaml
- name: Build and push ${{ matrix.service }}
  uses: docker/build-push-action@v6
  with:
    context: ./src/${{ matrix.service }}
    push: true
    tags: |
      alankenway4/online-boutique-${{ matrix.service }}:latest
      alankenway4/online-boutique-${{ matrix.service }}:main
      alankenway4/online-boutique-${{ matrix.service }}:${{ github.sha }}
```

Para `cartservice` se utiliza `./src/cartservice/src` como contexto. Las etiquetas `latest`, `main` y el SHA del commit permiten identificar las imágenes publicadas y desplegar la versión asociada a un cambio concreto.

Registro de imágenes: [Docker Hub — alankenway4](https://hub.docker.com/u/alankenway4).

### Despliegue continuo

El workflow de CD se activa cuando finaliza el workflow de CI. La condición del job impide el despliegue automático si CI no termina correctamente:

```yaml
on:
  workflow_run:
    workflows:
      - Fase II - CI Docker
    types:
      - completed
  workflow_dispatch:

jobs:
  deploy:
    if: ${{ github.event_name == 'workflow_dispatch' || github.event.workflow_run.conclusion == 'success' }}
    runs-on: self-hosted
```

El runner utiliza el SHA del commit que activó el CI para seleccionar las imágenes del despliegue automático. Para una ejecución manual utiliza la etiqueta `main`.

El archivo `helm-chart/values.yaml` establece el registro definitivo de imágenes:

```yaml
images:
  repository: docker.io/alankenway4
  tag: "main"
```

El pipeline ejecuta Helm con la etiqueta seleccionada, espera a que los recursos estén disponibles y verifica los pods y servicios del clúster.

```powershell
& "$env:USERPROFILE\Downloads\helm-v3.22.1\windows-amd64\helm.exe" upgrade --install online-boutique .\helm-chart --namespace default --set images.tag=$env:IMAGE_TAG --wait --timeout 10m
```

El frontend se configura como servicio interno para que el despliegue sea compatible con Kind. Redis y BusyBox conservan sus imágenes de origen; no forman parte de las 12 imágenes propias construidas por CI.

---

## Configuración con Ansible

Ansible se utilizó para automatizar la instalación y configuración del servidor Vault. La estructura utilizada fue:

```text
ansible/
├── group_vars/
│   └── vault.yml
├── politicas/
│   ├── admin.hcl
│   └── ci-readonly.hcl
├── templates/
│   └── vault.hcl.j2
├── instalar-vault.yml
└── inventario-aws.ini
```

El inventario identifica la instancia EC2, `group_vars` contiene los parámetros de configuración, el template genera el archivo HCL de Vault y el playbook instala y configura el servicio. El handler permite reiniciar Vault cuando cambia su configuración.

Antes de ejecutar Ansible se debe actualizar la IP del servidor en el inventario y comprobar que la llave SSH esté disponible.

```bash
ansible vault -i ansible/inventario-aws.ini -m ping
ansible-playbook -i ansible/inventario-aws.ini ansible/instalar-vault.yml
```

Para comprobar la **idempotencia**, se ejecutó nuevamente el mismo playbook. Los resultados registrados fueron:

| Ejecución | Cambios | Fallos |
|---|---:|---:|
| Configuración corregida | 3 | 0 |
| Segunda ejecución | 0 | 0 |

El resultado `changed=0` demuestra que Ansible no modifica un servidor que ya está configurado correctamente.

---

## Configuración y secretos con Vault

Vault se ejecuta en una instancia EC2 externa al clúster, utiliza almacenamiento en disco (`file`) y tiene su interfaz web habilitada.

La configuración incluye:

- Tres llaves de desellado con un umbral de dos.
- Motor de secretos KV v2.
- Política `ci-readonly` para CI/CD.
- Token independiente para el pipeline con TTL solicitado de 168 horas.
- Interfaz web para administración y comprobación de permisos.

Después de reiniciar la instancia EC2 o el servicio, Vault puede volver a quedar sellado. Para realizar tareas administrativas en este laboratorio se utilizó un túnel SSH, evitando enviar las llaves de desellado por HTTP público. Una vez desellado, `vault status` muestra:

```text
Initialized    true
Sealed         false
Storage Type   file
```

La interfaz se habilitó en el puerto `8200`. Se comprobó el acceso a través del navegador y la diferencia entre el token administrativo y el token limitado del pipeline.

**Consideración de seguridad:** el endpoint público usado por GitHub Actions en el laboratorio utiliza HTTP sin TLS. Es una limitación de esta implementación académica; no debe utilizarse así en producción. La conexión del pipeline debe protegerse con TLS antes de usar credenciales reales en un entorno productivo.

---

## KV Secret Engine

Se configuró un motor de secretos KV versión 2, habilitado una sola vez mediante:

```bash
vault secrets enable -path=secret kv-v2
```

Las credenciales de Docker Hub se almacenan en la ruta lógica:

```text
secret/online-boutique/dockerhub
```

Los campos utilizados son `username` y `token`. La ruta de lectura de la API KV v2 es `secret/data/online-boutique/dockerhub`.

Durante las primeras pruebas el campo `token` estaba vacío. Se corrigió almacenando un token válido de Docker Hub con permisos de lectura y escritura. La actualización produjo la versión 2 del secreto y se comprobó que el token contenía 36 caracteres, sin mostrar su valor en los logs.

---

## Política de mínimo privilegio

Se creó el archivo `ansible/politicas/ci-readonly.hcl` con la política específica del pipeline:

```hcl
path "secret/data/online-boutique/*" {
  capabilities = ["read"]
}
```

La política se registra con:

```bash
vault policy write ci-readonly ansible/politicas/ci-readonly.hcl
```

El token de GitHub Actions se genera con dicha política y una vigencia limitada:

```bash
vault token create -policy=ci-readonly -ttl=168h -display-name=github-actions -field=token
```

El token permite leer los secretos requeridos, pero no escribirlos ni realizar operaciones administrativas. Las pruebas de operaciones no autorizadas devolvieron:

```text
403 permission denied
```

Esto demuestra el principio de mínimo privilegio. El token administrativo se utiliza únicamente para gestionar Vault, no para ejecutar CI/CD.

---

## Integración de Vault con GitHub Actions

El workflow independiente de Vault y el pipeline principal de CI utilizan `hashicorp/vault-action@v3` para recuperar las credenciales de Docker Hub.

Fragmento utilizado en `fase2-ci.yml`:

```yaml
- name: Leer credenciales de Docker Hub desde Vault
  uses: hashicorp/vault-action@v3
  with:
    url: ${{ vars.VAULT_ADDR }}
    token: ${{ secrets.VAULT_TOKEN }}
    exportEnv: true
    secrets: |
      secret/data/online-boutique/dockerhub username | DOCKERHUB_USERNAME ;
      secret/data/online-boutique/dockerhub token | DOCKERHUB_TOKEN

- name: Login to Docker Hub
  uses: docker/login-action@v3
  with:
    username: ${{ env.DOCKERHUB_USERNAME }}
    password: ${{ env.DOCKERHUB_TOKEN }}
```

La dirección del servidor se configura como la variable `VAULT_ADDR` de GitHub Actions. El token de lectura de Vault se almacena como el secreto `VAULT_TOKEN`. Los datos de Docker Hub se recuperan durante la ejecución y no se incluyen directamente en el código fuente.

El workflow `vault-demo.yml` valida que las credenciales no estén vacías y registra únicamente información no sensible:

```bash
set -e
test -n "$DOCKERHUB_USERNAME"
test -n "$DOCKERHUB_TOKEN"
echo "Usuario de Docker Hub: ***"
echo "El token mide ${#DOCKERHUB_TOKEN} caracteres"
```

La ejecución exitosa número 8 del workflow `Fase III - Vault Demo` confirmó:

```text
Usuario de Docker Hub: ***
El token mide 36 caracteres
Login Succeeded!
```

Posteriormente se incorporó la misma lectura de secretos a los 12 jobs del pipeline principal de CI. La ejecución número 9 terminó en verde y activó el despliegue con Helm.

---

# Cómo levantar el proyecto

## 1. Clonar el repositorio

```bash
git clone https://github.com/AlanKenway4/Proyecto_Integrador_DevOps.git
cd Proyecto_Integrador_DevOps
```

Requisitos: Git, Docker Desktop activo, Terraform, Kind, kubectl, Helm, Ansible, Vault CLI, acceso al laboratorio de AWS Academy, credenciales vigentes de AWS y una cuenta de Docker Hub. En el entorno utilizado, la administración de AWS y Vault se realiza desde WSL; el runner de despliegue se ejecuta en Windows.

## 2. Crear o verificar Kubernetes

Desde PowerShell de Windows, con Docker Desktop activo y desde la raíz del repositorio, ejecutar si el clúster todavía no existe y se dispone de la configuración local de Terraform:

```powershell
cd terraform_local
terraform init
terraform plan
terraform apply
cd ..
```

Si el clúster ya existe, no es necesario recrearlo. Verificar el contexto y los nodos:

```powershell
kubectl config use-context kind-online-boutique
kubectl cluster-info
kubectl get nodes
```

El nodo `online-boutique-control-plane` debe aparecer en estado `Ready`.

## 3. Crear o actualizar la infraestructura de Vault

Iniciar el laboratorio de AWS Academy, actualizar las credenciales temporales de AWS en WSL (`~/.aws/credentials`) y verificar la autenticación:

```bash
chmod 600 ~/.aws/credentials
aws sts get-caller-identity
```

Desde la raíz del proyecto, con la llave SSH requerida por Terraform disponible:

```bash
cd terraform_fase3
terraform init
terraform validate
terraform plan
terraform apply
terraform output
```

Si la instancia ya existe y únicamente cambió su IP, utilizar en su lugar:

```bash
terraform apply -refresh-only
terraform output
```

Guardar la IP actual que aparece en `vault_public_ip` y la URL en `vault_url`.

## 4. Configurar Vault con Ansible

Desde la carpeta `terraform_fase3`, regresar a la raíz del proyecto:

```bash
cd ..
```

Actualizar la IP de `ansible/inventario-aws.ini` si es necesario. A continuación, ejecutar:

```bash
ansible vault -i ansible/inventario-aws.ini -m ping
ansible-playbook -i ansible/inventario-aws.ini ansible/instalar-vault.yml
```

Para comprobar la idempotencia, repetir el playbook y verificar `changed=0` cuando la configuración ya se encuentre aplicada.

## 5. Establecer una conexión administrativa segura a Vault

Desde WSL, obtener la IP actual de Terraform y abrir un túnel SSH al servidor:

```bash
VAULT_IP=$(terraform -chdir=terraform_fase3 output -raw vault_public_ip)
ssh -fN -o ExitOnForwardFailure=yes -i ~/.ssh/fase3-vault \
  -L 18201:127.0.0.1:8200 "ubuntu@$VAULT_IP"
export VAULT_ADDR=http://127.0.0.1:18201
vault status
```

Verificar la huella del servidor SSH antes de aceptar una conexión nueva. Si el puerto local `18201` está ocupado, seleccionar otro puerto libre y actualizar `VAULT_ADDR` en la terminal.

## 6. Inicializar o desellar Vault

Solo si el servidor aún no está inicializado (`Initialized false`), ejecutar una vez:

```bash
vault operator init -key-shares=3 -key-threshold=2
```

Guardar las llaves y el token administrativo en un lugar seguro, fuera del repositorio. Si el servidor ya está inicializado y sellado, no repetir la inicialización.

Para desellar Vault, ejecutar el siguiente comando dos veces e introducir una llave diferente en cada ocasión:

```bash
vault operator unseal
vault operator unseal
vault status
```

El estado esperado es `Initialized true` y `Sealed false`.

## 7. Configurar los secretos y la política

Autenticarse en la CLI con un token administrativo válido, mediante el prompt de `vault login`, sin exponer el token en comandos, capturas o archivos del repositorio.

```bash
vault login
vault secrets list
```

Si todavía no existe el motor `secret/`, habilitarlo una sola vez:

```bash
vault secrets enable -path=secret kv-v2
```

Generar un Personal Access Token de Docker Hub con permisos de lectura y escritura. Introducirlo desde el prompt oculto de la terminal:

```bash
read -rsp "Token de Docker Hub: " DOCKERHUB_TOKEN
printf '\n'
if [ -n "$DOCKERHUB_TOKEN" ]; then
  vault kv put secret/online-boutique/dockerhub \
    username=alankenway4 token="$DOCKERHUB_TOKEN"
else
  echo "Error: no se introdujo un token. No se modificó el secreto."
fi
unset DOCKERHUB_TOKEN
```

Verificar que el campo contiene información, sin imprimir el token:

```bash
set -o pipefail
vault kv get -field=token secret/online-boutique/dockerhub | wc -c
```

El resultado debe ser mayor que cero. Registrar la política y generar un token de CI con tiempo de vida limitado:

```bash
vault policy write ci-readonly ansible/politicas/ci-readonly.hcl
vault token create -policy=ci-readonly -ttl=168h -display-name=github-actions -field=token
```

Conservar el valor generado de forma segura y no publicarlo en el repositorio ni en las evidencias.

## 8. Configurar GitHub Actions

En `Settings → Secrets and variables → Actions` del repositorio, configurar:

| Tipo | Nombre | Valor |
|---|---|---|
| Repository variable | `VAULT_ADDR` | URL accesible del servidor Vault, según el output `vault_url` de Terraform |
| Repository secret | `VAULT_TOKEN` | Token de Vault asociado a la política `ci-readonly` |

Actualizar la URL cuando cambie la IP de EC2 y renovar el token de lectura cuando expire. La URL del túnel SSH local no debe colocarse en GitHub, ya que el runner alojado por GitHub no puede acceder al localhost de la computadora.

## 9. Iniciar el runner self-hosted

En GitHub, verificar `Settings → Actions → Runners`. El runner debe estar registrado en el repositorio con las etiquetas predeterminadas `self-hosted`, `Windows` y `X64`.

En el entorno utilizado, iniciar una ventana de PowerShell de Windows y ejecutar:

```powershell
cd C:\actions-runner
.\run.cmd
```

El mensaje `Listening for Jobs` confirma que está disponible para recibir ejecuciones. Mantener esta ventana abierta durante el despliegue. Si el runner ya no está registrado en GitHub, registrarlo nuevamente con un token de configuración vigente siguiendo las instrucciones de `New self-hosted runner` del repositorio.

## 10. Ejecutar GitHub Actions

1. Abrir [Fase III - Vault Demo](https://github.com/AlanKenway4/Proyecto_Integrador_DevOps/actions/workflows/vault-demo.yml).
2. Seleccionar `Run workflow` en `main` y comprobar `Login Succeeded!`.
3. Abrir [Fase II - CI Docker](https://github.com/AlanKenway4/Proyecto_Integrador_DevOps/actions/workflows/fase2-ci.yml) y ejecutarlo en `main` si no se activó previamente mediante un push.
4. Verificar que los 12 jobs de construcción y publicación terminen correctamente.
5. Revisar [Fase II - CD Kubernetes Helm](https://github.com/AlanKenway4/Proyecto_Integrador_DevOps/actions/workflows/fase2-cd.yml), que se activa automáticamente al terminar CI.

Mantener Vault disponible durante CI y el runner local y Docker Desktop activos durante CD. El CD puede descargar las imágenes ya publicadas sin consultar nuevamente Vault, siempre que las imágenes sean accesibles en Docker Hub.

## 11. Verificar el despliegue y acceder a Online Boutique

Desde otra ventana de PowerShell, sin cerrar el runner:

```powershell
kubectl config current-context
kubectl get nodes
kubectl get pods
kubectl get svc
```

Para verificar Helm y los nombres de las imágenes desplegadas:

```powershell
helm status online-boutique --namespace default
kubectl get deployments -o custom-columns=NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image
```

Si `helm` no está en el PATH, utilizar la ruta del ejecutable configurada en `fase2-cd.yml`.

Para acceder al frontend:

```powershell
kubectl port-forward svc/frontend 8080:80
```

Mantener esta terminal abierta y visitar [http://localhost:8080](http://localhost:8080).

Para comprobar el flujo funcional: consultar un producto, agregarlo al carrito, revisar el costo de envío, seleccionar la moneda y completar una compra con los datos de prueba de la aplicación. No utilizar datos bancarios reales.

---

# Resultados

El 30 de noviembre de 2026 se completó satisfactoriamente la integración de Vault con Docker Hub y el despliegue de Online Boutique mediante CI/CD.

| Indicador | Resultado medido | Evidencia |
|---|---|---|
| Idempotencia de Ansible | `changed=0`, `failed=0` | Segunda ejecución del playbook |
| Acceso no autorizado a Vault | HTTP `403` | Pruebas de la política `ci-readonly` |
| Validación de Vault | 11 segundos | Vault Demo #8 — Success |
| Construcción y publicación de imágenes | 12 de 12 jobs exitosos | CI Docker #9 — Success |
| Tiempo de integración continua | 2 minutos y 27 segundos | CI Docker #9 |
| Tiempo efectivo del despliegue | 1 minuto y 7 segundos | Registro del runner: 22:27:29–22:28:36 UTC |
| Estado del despliegue | Success | CD Kubernetes Helm #8 |
| Nodos de Kubernetes | 1 nodo `Ready` | `kubectl get nodes` |
| Pods del despliegue | 12 de 12 en `Running`, todos con `READY 1/1` | `kubectl get pods` |
| Prueba funcional | Compra simulada completada | Confirmación de pedido en Online Boutique |

El tiempo total de CD mostrado por GitHub fue de 1 hora, 15 minutos y 44 segundos, incluyendo la espera hasta que el runner local volvió a estar disponible. El tiempo efectivo del job fue de 67 segundos. No se realizó una medición comparable del proceso manual, por lo que no se atribuye un porcentaje de ahorro de tiempo sin evidencia.

Las 12 imágenes propias fueron construidas en CI. El despliegue validado contiene 11 pods de componentes de Online Boutique y un pod de Redis. La imagen de `shoppingassistantservice` también se construyó, pero ese componente no aparece habilitado en el despliegue observado; por ello no se confunde el número de imágenes con el número de pods.

### Beneficios prometidos y logrados

| Beneficio propuesto | Resultado obtenido |
|---|---|
| Infraestructura reproducible | Clúster Kind administrado con Terraform y servidor Vault en EC2 |
| Reducción de tareas manuales | Construcción y publicación automática de 12 imágenes y despliegue mediante Helm |
| Configuración consistente | Aprovisionamiento con Ansible y segunda ejecución sin cambios |
| Centralización de secretos | Credenciales de Docker Hub almacenadas en Vault y recuperadas durante CI |
| Acceso limitado | Política de solo lectura y pruebas de rechazo HTTP 403 |
| Disponibilidad de la aplicación | 12 pods en ejecución y acceso al frontend desde el navegador |
| Validación funcional | Catálogo, carrito, moneda, costos de envío y pedido simulado completado |

### Evidencias de las ejecuciones

- [Vault Demo — GitHub Actions](https://github.com/AlanKenway4/Proyecto_Integrador_DevOps/actions/workflows/vault-demo.yml): ejecución #8, autenticación exitosa con Docker Hub.
- [CI Docker — GitHub Actions](https://github.com/AlanKenway4/Proyecto_Integrador_DevOps/actions/workflows/fase2-ci.yml): ejecución #9, commit `5318f13`, 12 jobs exitosos.
- [CD Kubernetes Helm — GitHub Actions](https://github.com/AlanKenway4/Proyecto_Integrador_DevOps/actions/workflows/fase2-cd.yml): ejecución #8, despliegue exitoso.

Las capturas de la infraestructura, las pruebas y la aplicación se documentan en el portafolio de evidencias del proyecto.

---

# Retos y lecciones aprendidas

## Credenciales temporales de AWS

AWS Academy utiliza credenciales temporales. Cuando expiraron, Terraform y AWS CLI dejaron de poder autenticarse. La solución fue obtener credenciales nuevas del laboratorio, actualizar `~/.aws/credentials` y verificar la conexión mediante `aws sts get-caller-identity`.

## Cambio de IP pública de EC2

Al reiniciar el laboratorio, la instancia recibió una IP pública distinta. Terraform conservaba la IP anterior en su estado. Se corrigió mediante `terraform apply -refresh-only` y `terraform output`. Después se actualizó la IP del inventario de Ansible cuando correspondía y la variable `VAULT_ADDR` de GitHub Actions.

## Vault sellado después de reiniciar EC2

El servidor regresaba al estado `Sealed true` al reiniciar. Para recuperar el servicio se utilizaron dos de las tres llaves de desellado, realizando las operaciones administrativas mediante un túnel SSH. Se verificó `Sealed false` antes de volver a ejecutar el pipeline.

## Error de configuración inicial de Vault

En una de las primeras ejecuciones, el template de Ansible generó el valor booleano `True`, no válido para esa configuración HCL. Esto impidió que Vault iniciara. Se corrigió el template para generar el booleano válido y se ejecutó nuevamente el playbook. La segunda ejecución sin cambios (`changed=0`) confirmó la idempotencia.

## Permisos del token de Vault

Se comprobó que el token de CI podía leer el secreto autorizado, pero no modificarlo ni realizar operaciones administrativas. Las respuestas HTTP `403` permitieron demostrar que la política de mínimo privilegio funcionaba.

## LoadBalancer en Kubernetes local

Durante la Fase II, el servicio externo del frontend permanecía pendiente debido a que el entorno local no proporcionaba un balanceador de carga externo. Se ajustó la configuración de Helm para utilizar un servicio interno y se accedió al frontend mediante port forwarding.

## Integración de Vault con Docker Hub

El workflow podía comunicarse con Vault, pero el login de Docker Hub devolvía el error `Password required`. Después de revisar el workflow y consultar el secreto directamente desde Vault se comprobó que el usuario estaba almacenado, pero el campo `token` tenía una longitud de cero caracteres.

La solución fue almacenar un token válido de Docker Hub, verificar su longitud sin exponerlo, renovar el token de lectura de Vault y utilizar las variables de entorno exportadas por `vault-action`. La ejecución #8 de Vault Demo terminó correctamente y mostró `Login Succeeded!`.

## Migración de GHCR a Docker Hub

Durante la Fase II inicial se publicaron imágenes en GHCR. Para cumplir con la integración final solicitada, se modificó `fase2-ci.yml` para recuperar las credenciales desde Vault y publicar las imágenes en Docker Hub. También se cambió `helm-chart/values.yaml` para descargar las imágenes desde `docker.io/alankenway4`.

Se validó el chart con `helm lint` (0 charts fallidos) y se revisaron las imágenes generadas por `helm template` antes de realizar el push. El CI #9 terminó correctamente con 12 construcciones exitosas.

## Runner self-hosted eliminado por inactividad

El CD permaneció en estado `Queued` porque el runner local no estaba disponible. Al intentar iniciarlo, GitHub indicó que su registro había sido eliminado por inactividad. Se eliminó la configuración local obsoleta y se registró nuevamente el runner de Windows, sin reinstalar sus componentes.

Después de ejecutar `run.cmd`, el runner recibió automáticamente el job pendiente. El despliegue finalizó con `Job deploy completed with result: Succeeded` y se comprobó que los 12 pods estuvieran en estado `Running`.

## Validación de la aplicación

Después del despliegue se abrió Online Boutique mediante `kubectl port-forward svc/frontend 8080:80`. Se comprobó el catálogo, la visualización de productos, las recomendaciones, la conversión de moneda, el carrito, el cálculo del envío y el procesamiento simulado de un pedido.

La aplicación mostró el mensaje `Your order is complete!`, junto con un número de confirmación, número de seguimiento y total pagado. La prueba confirmó el flujo de compra simulado después del despliegue automatizado.

---

# Conclusión

El proyecto permitió aplicar las herramientas de la metodología DevOps dentro de un flujo de integración y despliegue continuo funcional. Terraform permitió administrar la infraestructura, Ansible automatizó la configuración de Vault, GitHub Actions construyó y publicó las 12 imágenes en Docker Hub y Helm realizó el despliegue sobre Kubernetes.

Se lograron los beneficios propuestos de automatización, configuración reproducible y centralización de secretos con permisos limitados. La validación final demostró que la aplicación podía ejecutarse y completar una compra simulada después del despliegue. La solución sigue siendo un entorno académico local y conserva limitaciones de seguridad y disponibilidad que deberán atenderse antes de utilizarla en producción.

### Mejoras futuras

- Habilitar TLS en Vault para cifrar la comunicación entre GitHub Actions y el servidor.
- Implementar Auto Unseal mediante un servicio de gestión de llaves.
- Sustituir el token estático del pipeline por autenticación AppRole u OIDC/JWT con credenciales de corta duración.
- Migrar el clúster Kind a un servicio Kubernetes administrado en la nube.
- Establecer monitoreo, observabilidad y alertas de disponibilidad.
- Medir el tiempo del proceso manual bajo condiciones comparables para cuantificar el beneficio de la automatización.

---

## Autor

**Ángel Alain Velez Bello**

Proyecto Integrador de la Metodología DevOps — Universidad Tecmilenio.

Repositorio base: [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo). Se conserva la licencia [Apache 2.0](LICENSE) del proyecto original.
