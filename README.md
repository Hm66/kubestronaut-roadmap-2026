# 🚀 Kubestronaut Roadmap 2026 - Guide Pro CKA/CKAD/CKS

**Guide pratique complet pour les certifications Kubernetes 2026 (v1.33+)**  
*Préparation optimale en 6 semaines pour votre collègue - Labs récents + Simulateurs exam-like*

[![CKA](https://img.shields.io/badge/CKA-Passed-brightgreen)](https://www.cncf.io/certification/cka/) 
[![CKAD](https://img.shields.io/badge/CKAD-Passed-brightgreen)](https://www.cncf.io/certification/ckad/)
[![CKS](https://img.shields.io/badge/CKS-Passed-brightgreen)](https://www.cncf.io/certification/cks/)

## 🎯 Parcours Kubestronaut (Séquence Optimale)

Semaine 1-2 : CKA (Admin) → Semaine 3-4 : CKAD (Dev) → Semaine 5-6 : CKS (Sec)
Routine : 2h labs quotidiens + 1h docs.k8s.io + 1 exam simulé/semaine


**Prérequis** : Linux CLI, YAML, Docker, networking TCP/IP  
**Setup local** : `kind create cluster`, `minikube start --nodes=3`, Play with K8s

---

## 📋 CKA - Certified Kubernetes Administrator (19% score)

**Focus 2026** : Troubleshooting (30%), Workloads (19%), Networking (16%)

### 🛠️ Repos Pratiques (Triés par pertinence 2026)

| Repo | Couverture | Points Forts |
|------|------------|--------------|
| [collabnix/kubelabs](https://github.com/collabnix/kubelabs) | 500+ labs | Pods/Services/Ingress/RBAC |
| [techiescamp/kubernetes-learning-path](https://github.com/techiescamp/kubernetes-learning-path) | Roadmap CKA | Kubeadm HA, etcd backup |
| [Cloud-Native-Islamabad/CKA-Guide-2025](https://github.com/Cloud-Native-Islamabad/Certified-Kubernetes-Administrator-CKA-Guide-2025) | Guide 2025 | v1.33 upgrades, CNI debug |
| [sailor-sh/CK-X](https://github.com/sailor-sh/CK-X) | **Simulateur timed** | Exam-like 2h sessions |

### 📚 Curriculum + Labs Clés

```yaml
Cluster Architecture (19%):
├── kubeadm init/join/upgrade v1.33
├── etcd backup/restore → techiescamp labs
└── control plane HA → CKA-Guide-2025

Workloads & Scheduling (19%):
├── DaemonSets + Static Pods
├── Taints/Tolerations + nodeSelector
└── kubectl top describe → kubelabs

Troubleshooting (30%):
├── kubelet --fail-swap-on=false
├── journalctl -u kubelet -f
└── CK-X scenarios timed
🚀 CKAD - Certified Kubernetes Application Developer (19%)
Focus 2026 : Pod Design (20%), Observability (18%), Multi-container (15%)

🛠️ Repos Pratiques (2025+)
| Repo                       | Couverture       | Points Forts             |
| -------------------------- | ---------------- | ------------------------ |
| spetres/CKAD-Exercises     | Curriculum 2025  | YAML templates réels     |
| dgkanatsios/CKAD-exercises | Classique validé | 13% Core Concepts        |
| techwithmohamed/CKAD       | Guide 2025       | Helm3+, probes v1.33     |
| Abder88/CKAD               | Labs structurés  | Multi-container patterns |


 CKS - Certified Kubernetes Security Specialist (17%)
Prérequis : CKA obligatoire
Focus 2026 : Runtime Security (20%), Supply Chain (20%)

🛠️ Repos CKS (2026 Ready)

| Repo                       | Couverture         | Points Forts        |
| -------------------------- | ------------------ | ------------------- |
| walidshaari/CKS            | Curriculum complet | Falco/Trivy labs    |
| sailor-sh/CK-X             | Simulateur CKS     | Timed seccomp scans |
| madhuakula/kubernetes-goat | Vuln lab           | Exploit real-world  |
| bmuschko/cks-crash-course  | Cours pratique     | OPA/Kyverno         |

✅ Hardening Checklist CIS 1.9+
# Cluster Hardening (15%)
kube-bench run --benchmark cis-1.9
kubectl apply -f auditpolicy.yaml

# Runtime Security (20%)
falco install --set falco.kube-mon.customRules=/rules/
seccomp default + RuntimeClass

# Supply Chain (20%)
trivy image --scanners vuln,config myapp:latest
kyverno apply policy/ --namespace=default
🖥️ Environnement Pratique & Simulateurs
# Local Setup (Recommandé)
kind create cluster --config kind-multi.yaml
minikube start --driver=docker --nodes=3
kubectl config use-context kind-cks

# Exam Simulator
docker run -it --rm -p 8080:80 sailor-sh/ck-x cka 120m

