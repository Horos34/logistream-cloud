# Partie 1 — Déploiement des microservices LogiStream sur GKE

## 1.1 — Créer le cluster GKE

```
# Créer un cluster GKE Autopilot (nodes gérés automatiquement par GCP)
gcloud container clusters create-auto logistream-cluster \
--region=europe-west9 \
--project=$(gcloud config get-value project)

# Configurer kubectl pour pointer sur ce cluster
gcloud container clusters get-credentials logistream-cluster \
--region=europe-west9

# Vérifier la connexion au cluster
kubectl nodes # Commande pour lister les nodes

# Créer un namespace dédié à LogiStream (bonne pratique : 1 namespace par
application)
kubectl create namespace logistream

# Vérifier la création du namespace
kubectl get namespaces
```


## 1.2 — ConfigMap : configuration centralisée des services
Créez k8s/configmap.yaml  :

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: logistream-config
  namespace: logistream
data:
  # Configuration applicative (non sensible)
  APP_ENV: "production"
  LOG_LEVEL: "info"
  KAFKA_BOOTSTRAP_SERVERS: "kafka-cluster-kafkabootstrap.logistream.svc.cluster.local:9092"
  KAFKA_TOPIC_POSITIONS: "truck-positions"
  KAFKA_TOPIC_ALERTS: "delivery-alerts"
  GPS_UPDATE_INTERVAL_MS: "10000"
  # TODO : ajouter MAX_TRUCKS avec la valeur "1000"
  MAX_TRUCKS: "1000"

```

## 1.3 — Secret : credentials de base de données
Créez k8s/secret.yaml  :
apiVersion: v1kind: Secretmetadata:  name: logistream-secrets  namespace: logistream
