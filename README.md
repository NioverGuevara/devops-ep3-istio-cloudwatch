# EP3 DOY0101 — EKS, Istio, Kiali y CloudWatch

- **Integrantes:** Alexander Rojas — Niover Guevara
- **Asignatura:** DOY0101 — Ingeniería DevOps (Duoc UC)
- **Docente:** Patricio Javier Escobar Maldonado

## Descripción
Despliegue de la aplicación Bookinfo en Amazon EKS con malla de servicios Istio,
observabilidad de la malla con Kiali + Prometheus y observabilidad de
infraestructura con AWS CloudWatch Container Insights, en AWS Academy Learner Lab.

## Arquitectura de observabilidad
- **Kiali + Prometheus (malla, capa L7):** topología del tráfico, latencias y
  tasas de error entre microservicios.
- **CloudWatch Container Insights (infraestructura):** CPU y memoria de nodos y
  pods, y logs de contenedores (Fluent Bit).

## Estructura del repositorio
- `cluster/cluster-ep3.yaml`: configuración del clúster EKS (eksctl, rol LabRole).
- `manifests/bookinfo.yaml`: microservicios de Bookinfo.
- `manifests/bookinfo-gateway.yaml`: Gateway y VirtualService de Istio.
- `manifests/kiali-service.yaml`: Service tipo LoadBalancer para Kiali.
- `docs/Informe_EP3_Rojas_Guevara.pdf`: informe con evidencias.

## Cómo reproducirlo
```bash
# 1. Crear el clúster
eksctl create cluster -f cluster/cluster-ep3.yaml

# 2. Instalar Istio y activar la inyección de sidecars
istioctl install --set profile=demo -y
kubectl label namespace default istio-injection=enabled

# 3. Desplegar Bookinfo y exponerlo
kubectl apply -f manifests/bookinfo.yaml
kubectl apply -f manifests/bookinfo-gateway.yaml

# 4. Instalar Prometheus y Kiali (addons de Istio) y exponer Kiali
kubectl apply -f samples/addons/prometheus.yaml
kubectl apply -f samples/addons/kiali.yaml
kubectl apply -f manifests/kiali-service.yaml
```
Los addons de Istio vienen en la carpeta `samples/addons` de la distribución de Istio.

## Limpieza de recursos
```bash
kubectl delete svc kiali -n istio-system
istioctl uninstall --purge -y
eksctl delete cluster -f cluster/cluster-ep3.yaml --wait
```
Verificación: `aws eks list-clusters`, `aws elb describe-load-balancers` y
`aws ec2 describe-instances` deben retornar listas vacías.

## Nota
Reemplazar `<ACCOUNT_ID>` en `cluster/cluster-ep3.yaml` por el ID de la cuenta del Learner Lab (rol LabRole).
