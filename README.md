# Mini Projet DevOps – CI/CD et Docker

Projet DevOps simple utilisant **Node.js**, **Docker**, et **GitHub Actions**, avec monitoring via **Prometheus** et **Grafana**.

---

## Description

Cette application est une **API Node.js simple**, conteneurisée avec Docker et automatisée grâce à un pipeline **CI/CD GitHub Actions**.

L’objectif est de démontrer les bonnes pratiques DevOps :  

- Gestion du code avec **GitHub**  
- Conteneurisation avec **Docker**  
- Automatisation du pipeline avec **GitHub Actions**  
- Monitoring avec **Prometheus** et **Grafana**  

---

## Technologies utilisées

- Node.js  
- Docker & Docker Hub  
- GitHub Actions (CI/CD)  
- Prometheus  
- Grafana  

---

## Lancer l'application

1. Construire l’image Docker :  
```bash
docker build -t hachem74/mini-projet-devops .
