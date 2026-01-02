# TP 26 : Microservice observable & résilient avec MySQL + Actuator + Profiles + Wait Strategy + Resilience4j + Multi-instances  
# Par: Rim EL ABBASSI
---

## Vue d’ensemble
Dans ce TP, nous allons construire deux microservices :  

1. **pricing-service**  
   - Petit service qui renvoie un prix.  
   - Peut simuler une panne volontaire pour tester la résilience du système.  

2. **book-service**  
   - Gère des livres (titre, auteur, stock) dans une base MySQL.  
   - Lorsqu’un livre est emprunté :  
     - Décrémente le stock en base.  
     - Appelle **pricing-service** pour récupérer un prix.  
     - Si **pricing-service** est indisponible, **book-service** continue avec un **fallback**.

Le tout sera déployé via **Docker Compose** avec :  
- Une base MySQL persistante (volume).  
- **pricing-service**.  
- 3 instances de **book-service**.  
- Une **wait strategy** pour éviter que book-service démarre avant MySQL.

---

## Ce que le lab produit à la fin
| Service | Port machine | Description |
|---------|--------------|-------------|
| pricing-service | 8082 | Renvoie un prix, peut simuler une panne |
| book-service instance 1 | 8081 | Service principal des livres |
| book-service instance 2 | 8083 | Deuxième instance pour la haute disponibilité |
| book-service instance 3 | 8084 | Troisième instance pour la haute disponibilité |
| mysql | 3306 | Base de données persistante avec volume |

---


<img width="1097" height="565" alt="image" src="https://github.com/user-attachments/assets/d3a15131-4302-4936-b191-7f835a586112" />

<img width="1108" height="561" alt="image" src="https://github.com/user-attachments/assets/764f275f-c116-4efb-84bd-5bd73d3efd14" />
