![header](https://capsule-render.vercel.app/api?type=cylinder&color=0:16213e,100:0f3460&height=180&text=Application%20de%20Gestion%20d’un%20Système%20de%20Distribution%20d’Eau&fontSize=20&fontColor=ffffff&desc=Base%20de%20Données%20|%20Microsoft%20Access%20|%20Merise%20|%20Gestion%20Technique&descSize=15&descAlignY=75)

<p align="center">

<img src="https://img.shields.io/badge/Microsoft%20Access-SGBDR-A4373A?style=for-the-badge&logo=microsoft-access&logoColor=white"/>

<img src="https://img.shields.io/badge/Méthode-Merise-0078D7?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Domaine-Distribution%20d'eau-1E90FF?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Base%20de%20Données-Relationnelle-success?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Statut-Terminé-success?style=for-the-badge"/>

</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

<p align="center">
  <a href="#">
    <img src="https://img.shields.io/badge/🇫🇷%20Français-2d6a4f?style=for-the-badge" alt="Version Française"/>
  </a>

  <a href="README_EN.md">
    <img src="https://img.shields.io/badge/🇬🇧%20English-1d3557?style=for-the-badge" alt="English Version"/>
  </a>
</p>

# Résumé

*La gestion efficace des infrastructures de distribution d'eau constitue un enjeu majeur pour les services techniques chargés de l'approvisionnement des populations. Une organisation rigoureuse des informations relatives aux installations, aux réseaux, aux compteurs, aux consommations et aux opérations de maintenance est indispensable pour assurer un suivi fiable du système.*

*Ce projet porte sur la conception et l'implémentation d'une base de données relationnelle dédiée à la gestion d'un réseau de distribution d'eau. L'étude suit la démarche Merise en passant du Modèle Conceptuel de Données (MCD) au Modèle Logique de Données (MLD), avant l'implémentation opérationnelle sous Microsoft Access.*

*L'application développée permet la gestion des clients, des consommations, des installations, des sections du réseau, des compteurs, des réparations ainsi que la production d'états et d'indicateurs d'aide à la décision.*

### 🚀 Principales réalisations

✔ Conception complète du Modèle Conceptuel de Données (MCD)

✔ Transformation du MCD en Modèle Logique de Données (MLD)

✔ Implémentation de la base sous Microsoft Access

✔ Gestion des installations et infrastructures hydrauliques

✔ Gestion des clients et des compteurs

✔ Enregistrement des consommations annuelles

✔ Gestion des réparations et opérations de maintenance

✔ Création de formulaires interactifs

✔ Production d'états d'impression et de facturation

✔ Mise en place de tableaux de bord et indicateurs

**Compétences mobilisées :** Base de données relationnelles, Merise, Microsoft Access, modélisation des données, conception d'application, gestion de réseau hydraulique, formulaires, requêtes, macros et reporting.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 📌 Contexte

Les réseaux de distribution d'eau reposent sur un ensemble d'équipements techniques interconnectés comprenant des installations, des sections de canalisation, des nœuds, des compteurs et des clients.

La gestion de ces infrastructures nécessite une organisation rigoureuse des données afin d'assurer le suivi des consommations, la maintenance du réseau et la facturation des abonnés.

Dans ce contexte, la mise en place d'une base de données relationnelle constitue une solution efficace pour centraliser les informations et faciliter la prise de décision.

> 💡 **Problématique**
>
> Comment concevoir une base de données permettant de gérer efficacement les infrastructures, les abonnés, les consommations et les opérations de maintenance d'un réseau de distribution d'eau ?

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 🎯 Objectifs

### Objectif général

Concevoir et implémenter une application de gestion d'un système de distribution d'eau basée sur une base de données relationnelle.

### Objectifs spécifiques

- Identifier les entités et relations du système.
- Construire le Modèle Conceptuel de Données (MCD).
- Élaborer le Modèle Logique de Données (MLD).
- Implémenter la base de données sous Microsoft Access.
- Développer les formulaires de gestion.
- Automatiser les opérations via des requêtes et macros.
- Produire des états de suivi et de facturation.
- Faciliter l'analyse des consommations et de la maintenance.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 🗂️ Données

<table>

<tr>

<td width="35%" valign="top">

<h3 align="center">Entités principales</h3>

| Entité | Description |
|----------|------------|
| Installation | Sources et infrastructures |
| Noeud | Point du réseau |
| Section | Segment de canalisation |
| Compteur | Compteur client |
| Client | Abonné du réseau |
| Consommation | Consommation annuelle |
| Réparation | Maintenance du réseau |

</td>

<td width="65%" valign="top">

<h3 align="center">Variables principales</h3>

| Variable | Description |
|-----------|------------|
| `idInst` | Identifiant installation |
| `idN` | Identifiant nœud |
| `idS` | Identifiant section |
| `idCompt` | Identifiant compteur |
| `adresseClient` | Adresse client |
| `nomClient` | Nom client |
| `Quantite` | Consommation annuelle |
| `Annee` | Année de consommation |
| `TypePane` | Type de panne |
| `DateRep` | Date de réparation |

</td>

</tr>

</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 🔬 Méthodologie

```text
Analyse du système réel
        │
        ▼
Identification des entités
et associations
        │
        ▼
Construction du
Dictionnaire de Données
        │
        ▼
Modèle Conceptuel
de Données (MCD)
        │
        ▼
Transformation vers
le Modèle Logique (MLD)
        │
        ▼
Création des tables
sous Microsoft Access
        │
        ▼
Définition des relations
        │
        ▼
Création des requêtes
        │
        ▼
Développement des formulaires
        │
        ▼
Création des états
et macros
        │
        ▼
Application finale
```

### Étapes réalisées

#### 1. Modélisation conceptuelle

Identification des entités, attributs et associations du système de distribution d'eau.

#### 2. Conception logique

Transformation du MCD en schéma relationnel compatible avec Microsoft Access.

#### 3. Implémentation

Création des tables, relations et contraintes d'intégrité.

#### 4. Développement applicatif

Conception des formulaires de gestion et de consultation.

#### 5. Reporting

Mise en place des états et fonctionnalités d'impression.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 🛠️ Stack technique

<p align="center">

<img src="https://img.shields.io/badge/Microsoft%20Access-Base%20de%20données-A4373A?style=flat-square"/>

<img src="https://img.shields.io/badge/Merise-Modélisation-0078D7?style=flat-square"/>

<img src="https://img.shields.io/badge/MCD-Conception-success?style=flat-square"/>

<img src="https://img.shields.io/badge/MLD-Base%20relationnelle-success?style=flat-square"/>

<img src="https://img.shields.io/badge/Requêtes-Analyse-1E90FF?style=flat-square"/>

<img src="https://img.shields.io/badge/Formulaires-Interface-1E90FF?style=flat-square"/>

<img src="https://img.shields.io/badge/États-Impression-1E90FF?style=flat-square"/>

<img src="https://img.shields.io/badge/Macros-Automatisation-1E90FF?style=flat-square"/>

</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 📊 Fonctionnalités de l'application

<table>

<tr>

<td width="50%" valign="top">

<h3>Gestion opérationnelle</h3>

- Gestion des clients
- Gestion des compteurs
- Gestion des installations
- Gestion des sections
- Gestion des réparations
- Gestion des consommations

</td>

<td width="50%" valign="top">

<h3>Analyse et reporting</h3>

- Tableau de bord
- Requêtes statistiques
- Analyse croisée
- Visualisation des données
- Impression des factures
- États récapitulatifs

</td>

</tr>

</table>

## Captures d'écran

### Representation du Modèle Conceptuel de Données (MCD)

![mcd](img/mcd.png)

### Le Modèle Logique de Données (MLD)

![mld](img/mld.png)

### Les rélations

![relation](img/relation.png)

### La page de connexion

![login](img/login.png)

### La page d'acceuil

![accueil](img/accueil.png)

### Quelques fonctionnalités

![Quelques fonctionnalités](img/fntes.png)

### Page des indicateurs et d'analyse

![alt text](img/image.png)

### L'aperçue du reçu de paiement

![Aperçu du reçu](img/recu.png)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 💡 Fonctionnalités analytiques

### Gestion des consommations

L'application permet l'enregistrement et le suivi des consommations annuelles des abonnés.

### Maintenance du réseau

Les opérations de réparation et les types de pannes peuvent être enregistrés afin d'assurer le suivi du réseau.

### Recherche avancée

Les formulaires intègrent des fonctionnalités de filtrage et de recherche sur plusieurs critères.

### Facturation

Les états permettent l'impression de factures individuelles ainsi que la génération de listes récapitulatives.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 🌍 Applications potentielles

Cette solution peut être adaptée pour :

- Les sociétés de distribution d'eau.
- Les offices nationaux de l'eau.
- Les collectivités territoriales.
- Les projets hydrauliques ruraux.
- Les réseaux communautaires d'eau potable.
- Les entreprises de gestion des infrastructures.
- Les systèmes de facturation des services publics.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# ⚠️ Limites

> [!WARNING]
>
> Le projet a été réalisé dans un cadre pédagogique et certaines fonctionnalités peuvent évoluer dans une version opérationnelle.

> [!WARNING]
>
> Les tableaux de bord et analyses avancées restent dépendants de la qualité des données saisies.

> [!WARNING]
>
> Certaines fonctionnalités de visualisation ne sont pas disponibles dans toutes les sections de l'application.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 🧠 Compétences développées

| Domaine | Compétences |
|----------|------------|
| Base de données | Modélisation relationnelle |
| Merise | MCD, MLD |
| Microsoft Access | Tables, relations |
| SQL | Requêtes |
| Développement | Formulaires et états |
| Automatisation | Macros |
| Analyse | Indicateurs et reporting |
| Gestion des données | Administration de base |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 👥 Réalisé par

<table align="center">

<tr>

<td align="center">

<b>YAMEOGO Saïdou</b><br/>
<sub>Licence Analyse Statistique</sub><br/>

</td>

</tr>

</table>

## Encadrement

<table align="center">

<tr>

<td align="center">

<b>ZEMBA René</b><br/>
<sub>Ingénieur Statisticien Économiste</sub><br/>
<sub>Enseignant</sub>

</td>

</tr>

</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 📄 Lire le rapport

<p align="center">

![alt text](img/image-1.png)

</p>

<p align="center">

<a href="docs/rapport.pdf">

<img src="https://img.shields.io/badge/Lire%20le%20rapport-PDF-red?style=for-the-badge&logo=adobeacrobatreader&logoColor=white"/>

</a>

</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 📚 Références bibliographiques

- Merise : Méthode de conception des systèmes d'information.
- Microsoft Access Documentation.
- Elmasri, R., & Navathe, S. *Fundamentals of Database Systems.*
- Date, C. J. *An Introduction to Database Systems.*
- Cours de Bases de Données Relationnelles.
- Documentation Microsoft SQL et Access.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

<p align="center">
<sub>
Projet réalisé dans le cadre du cours de Base de Données — ISSP · Université Joseph Ki-Zerbo · Burkina Faso 🇧🇫
</sub>
</p>

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:16213e,100:0f3460&height=100&section=footer)