<div align="center">

# 🛡️ Kubernetes : brèche simulée & confinement Zero-Trust

**Un attaquant entre dans un pod. Kubernetes contient la brèche, la détecte et se répare.**

![Kubernetes](https://img.shields.io/badge/Kubernetes-Minikube-326CE5?logo=kubernetes&logoColor=white)
![Calico](https://img.shields.io/badge/CNI-Calico-F28C28)
![Falco](https://img.shields.io/badge/Runtime-Falco-00AEC7)
![Trivy](https://img.shields.io/badge/Scan-Trivy-1904DA)
![DevSecOps](https://img.shields.io/badge/Th%C3%A8me-DevSecOps-1F5F73)

[🌐 Guide pas à pas (site)]([[https://ilyas-bou-laabd.github.io/k8s-security-lab/index.html/](https://ilyas-bou-laabd.github.io/k8s-security-lab/index.html)](https://ilyas-bou-laabd.github.io/k8s-security-lab/)) · [📊 Présentation](presentation/kubernetes-orchestration.pptx) · [📁 Manifestes YAML](yaml/)

</div>

---

## 📖 Sommaire

- [Le projet en bref](#projet)
- [Ce que le projet prouve](#prouve)
- [Architecture du lab](#architecture)
- [Structure du dépôt](#structure)
- [Démarrage rapide](#demarrage)
- [Les trois phases](#phases)
- [Limites et honnêteté](#limites)
- [Pistes d’amélioration](#ameliorations)
- [Équipe](#equipe)

<a id="projet"></a>

## 🎯 Le projet en bref

On **simule** une faille critique (exécution de code à distance) dans le pod frontal d’une application, puis on démontre, étape par étape, comment l’architecture **Kubernetes + DevSecOps** :

1. **limite** ce que l’attaquant peut faire (non-root, aucun token, capacités retirées) ;
2. **bloque** le mouvement latéral vers la base de données (NetworkPolicies) ;
3. **protège** les secrets (le frontend n’a jamais accès au mot de passe PostgreSQL) ;
4. **détecte** l’intrusion en temps réel (Falco) ;
5. **répare** automatiquement la charge de travail (ReplicaSet) sans perdre les données (PVC).

Le tout est raconté comme une **kill chain** complète :

```mermaid
flowchart LR
    A["Accès initial<br/>shell dans le pod"] --> B["Escalade<br/>de privilèges"]
    B --> C["Mouvement latéral<br/>vers PostgreSQL"]
    C --> D["Détection<br/>Falco"]
    D --> E["Éradication<br/>pod remplacé"]
```

> Le principe : on compare un frontend **vulnérable** (root, token monté, réseau ouvert) à un frontend **durci**, dans le même cluster, avec les mêmes attaques.

<a id="prouve"></a>

## ✅ Ce que le projet prouve

| Couche de défense | Contrôle Kubernetes | Attaque bloquée |
|---|---|---|
| Utilisateur du conteneur | `runAsNonRoot`, `runAsUser: 1000` | Installer des outils, écrire dans `/root` |
| Privilèges | `allowPrivilegeEscalation: false`, `capabilities: drop ALL` | Devenir root, détourner des capacités Linux |
| Système de fichiers | `readOnlyRootFilesystem: true` | Modifier le système du conteneur |
| API Kubernetes | `automountServiceAccountToken: false` + RBAC | Voler un token et lister les pods |
| Découverte | `enableServiceLinks: false` | Trouver la base via les variables d’environnement |
| Réseau | `NetworkPolicy` (default-deny) | Joindre PostgreSQL, ouvrir un reverse shell |
| Détection | Falco | Rester invisible après l’ouverture d’un shell |
| Résilience | Deployment, ReplicaSet, PVC | Perdre le service ou les données |
| Supply chain | Image `nginx-unprivileged` + Trivy | Déployer une image ou une config à risque |

Ces couches illustrent la **défense en profondeur**, le **réseau Zero-Trust** et l’**infrastructure immuable**.

<a id="architecture"></a>

## 🏗️ Architecture du lab

```mermaid
flowchart TB
    ATT(("Attaquant<br/>simulé"))
    subgraph NS["namespace demo"]
        FV["frontend-vulnerable<br/>root · token monté"]
        FH["frontend-hardened ×2<br/>UID 1000 · sans token"]
        API["api<br/>pod légitime"]
        PG[("PostgreSQL<br/>+ PVC")]
    end
    FALCO["Falco<br/>namespace falco"]

    ATT -.->|kubectl exec| FV
    ATT -.->|kubectl exec| FH
    API -->|"5432 autorisé"| PG
    FV -.->|"ouvert avant NetworkPolicies"| PG
    FH -.->|"bloqué par NetworkPolicy"| PG
    FALCO -.->|surveille| FH
```

| Composant | Rôle |
|---|---|
| `frontend-vulnerable` | Le « avant » : root, token monté, RBAC trop large |
| `frontend-hardened` | Le « après » : non-root, sans token, 2 replicas |
| `api` | Seul pod autorisé à parler à la base (preuve que le trafic légitime passe) |
| `postgres` + PVC | Les « données sensibles », stockées sur un volume persistant |
| `NetworkPolicies` | `default-deny-all`, puis autorisations minimales |

<a id="structure"></a>

## 📁 Structure du dépôt

```text
k8s-security-lab/
├── README.md                          ← vous êtes ici
├── index.html                         ← site GitHub Pages (guide pas à pas)
├── .gitignore
├── yaml/                              ← manifestes Kubernetes, à appliquer dans l’ordre
│   ├── 01-namespace-postgres-api.yaml     namespace, PostgreSQL, secret, PVC, pod api
│   ├── 02-frontend-VULNERABLE.yaml        frontend mal configuré (avant)
│   ├── 03-frontend-HARDENED.yaml          frontend durci (après)
│   └── 04-networkpolicies.yaml            règles réseau Zero-Trust
├── presentation/
│   └── kubernetes-orchestration.pptx  ← support de soutenance
└── docs/
    └── screenshots/                   ← vos captures d’écran (attaquant | défenseur)
```

<a id="demarrage"></a>

## 🚀 Démarrage rapide

> Le guide complet, avec l’installation des outils et le dépannage, est sur le **[site du projet](https://ilyas-bou-laabd.github.io/k8s-security-lab/)**.

**Prérequis :** Docker, `minikube`, `kubectl`, `helm`, `trivy` · 2 CPU et 8 Go de RAM minimum (4 CPU et 16 Go recommandés) · 20 Go de disque libre.

```bash
# 1. Récupérer le projet
git clone https://github.com/Ilyas-Bou-Laabd/k8s-security-lab.git
cd k8s-security-lab/yaml

# 2. Cluster avec Calico (indispensable pour les NetworkPolicies)
minikube start --driver=docker --cni=calico --cpus=4 --memory=6g
kubectl get pods -A                      # attendre que calico soit Running

# 3. Construire le lab
kubectl apply -f 01-namespace-postgres-api.yaml
kubectl apply -f 02-frontend-VULNERABLE.yaml
kubectl apply -f 03-frontend-HARDENED.yaml
kubectl wait --for=condition=ready pod -l app=postgres -n demo --timeout=120s
kubectl exec -n demo deploy/api -- psql -h postgres-service -U postgres \
  -c "CREATE TABLE clients(id serial, name text); INSERT INTO clients(name) VALUES ('Alice'),('Bob');"

# 4. Détection (terminal SOC)
helm repo add falcosecurity https://falcosecurity.github.io/charts && helm repo update
helm install falco falcosecurity/falco -n falco --create-namespace \
  --set tty=true --set driver.kind=modern_ebpf
kubectl logs -n falco -l app.kubernetes.io/name=falco -f
```

Ensuite : Phase 1 sur le pod vulnérable, `kubectl apply -f 04-networkpolicies.yaml`, puis Phases 2 et 3 (détails sur le site).

**Tout supprimer et recommencer :**

```bash
helm uninstall falco -n falco && kubectl delete namespace falco demo   # reset rapide
minikube delete                                                        # reset complet
```

<a id="phases"></a>

## 🎬 Les trois phases

| Phase | Rôle | Ce qu’on montre |
|---|---|---|
| **1 · La brèche** | 🔴 Red Team | Shell dans le pod vulnérable : `id` = root, token lisible, base joignable |
| **2 · Le confinement** | 🏛️ Architecte Cloud | Sur le pod durci : permission refusée, pas de token, timeout vers la base et vers l’extérieur |
| **3 · Détection et réparation** | 🔵 Blue Team / SOC | Alerte Falco, suppression du pod, ReplicaSet qui recrée un pod propre, données intactes |

Résultats attendus sur le pod durci :

| Attaque | Résultat |
|---|---|
| `id` | `uid=1000`, pas root |
| `touch /root/pwned` | `Permission denied` |
| `cat …/serviceaccount/token` | `No such file` |
| `curl` vers l’API Kubernetes | `403 Forbidden` ou échec |
| `nc -zv -w 3 postgres-service 5432` | timeout |
| `nc -zv -w 3 8.8.8.8 4444` | timeout |

<!--
Captures d'écran : placez vos images dans docs/screenshots/ puis décommentez ce bloc.

| Attaquant (bloqué) | Défenseur (Falco / cluster) |
|---|---|
| ![Phase 2](docs/screenshots/phase2-attaquant.png) | ![Falco](docs/screenshots/phase3-falco.png) |
-->

<a id="limites"></a>

## ⚖️ Limites et honnêteté

- **C’est une simulation.** `kubectl exec` remplace une vraie faille RCE : on part du principe que l’attaquant a déjà un shell.
- **La suppression du pod est manuelle** dans ce lab. Elle peut être automatisée avec Falco Talon.
- **Le ReplicaSet recrée un pod même sans attaque.** L’intérêt sécurité est que le nouveau pod vient d’une image propre et scannée, sans les modifications de l’attaquant.
- **Falco est exigeant sur Minikube** (accès au noyau) : testez-le avant la démonstration.
- Le niveau d’alerte par défaut de Falco est `Notice` ; passer en `CRITICAL` demande une règle personnalisée.

<a id="ameliorations"></a>

## 🔭 Pistes d’amélioration

- Réponse automatique aux alertes avec **Falco Talon**.
- **Pod Security Admission** (profil `restricted`) pour refuser les pods non conformes dès l’admission.
- Corriger les remarques de Trivy : limites de ressources (CPU/mémoire) et `runAsUser` supérieur à 10000.
- Épingler les images par **digest** et signer les images.
- Ajouter une PodDisruptionBudget et des sondes de santé.

<a id="equipe"></a>

## 👥 Équipe

| Rôle | Phase | Nom |
|---|---|---|
| 🔴 Red Team | Phase 1 · La brèche | _Prénom Nom_ |
| 🏛️ Architecte Cloud | Phase 2 · Le confinement | _Prénom Nom_ |
| 🔵 Blue Team / SOC | Phase 3 · Détection et réparation | _Prénom Nom_ |

---

<div align="center">

⚠️ **Projet pédagogique** : à exécuter uniquement sur votre propre cluster local (Minikube).

</div>
