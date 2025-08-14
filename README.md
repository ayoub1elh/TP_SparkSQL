# 🚀 Analyse des Incidents avec Spark SQL

Ce projet montre comment analyser des incidents industriels avec **Apache Spark SQL** en Java. Développement et tests en local, déploiement possible sur un cluster Spark (Docker).

---

## � Présentation

- **Objectif :** Traiter un fichier CSV (`incidents.csv`) listant les incidents d’une entreprise.
- **Fonctionnalités :**
  - Compter les incidents par service.
  - Trouver les 2 années avec le plus d’incidents.

---

## 📦 Format des données

Exemple de `incidents.csv` :

```csv
Id,titre,description,service,date
1,Panne serveur,Serveur crashé,IT,2023-03-15
2,Fuite d'eau,Canalisation percée,Maintenance,2022-06-20
3,Erreur SAP,Transaction échouée,IT,2023-08-09
...
```

---

## �️ Structure du projet

```
TP_SparkSQL/
├── src/
│   └── main/java/ServiceIncidents.java
├── incidents.csv
├── pom.xml
```

---

## ⚙️ Technologies

- Java 11+
- Apache Spark 3.5.5
- Spark SQL
- Maven

---

## 🎯 Résultats attendus

- **Incidents par service :**  
  ![Incidents par service](images/1.png)

- **Top 2 années avec le plus d’incidents :**  
  ![Top années](images/2.png)
