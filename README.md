<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img alt="Emmanuel AHIABOR, ingénieur backend Java / Spring Boot" src="./assets/header-light.svg" width="100%">
</picture>

<p>
  <a href="https://e-ahiabor.pages.dev/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-e--ahiabor.pages.dev-6DB33F?style=flat-square&labelColor=161b22"></a>
  <a href="https://linkedin.com/in/koffi-emmanuel-ahiabor"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-koffi--emmanuel--ahiabor-0A66C2?style=flat-square&logo=linkedin&logoColor=white&labelColor=161b22"></a>
  <a href="https://x.com/manouking_02"><img alt="X" src="https://img.shields.io/badge/X-@manouking__02-e6edf3?style=flat-square&logo=x&logoColor=white&labelColor=161b22"></a>
  <img alt="Disponible" src="https://img.shields.io/badge/Disponible-freelance%20%26%20poste-DD0031?style=flat-square&labelColor=161b22">
</p>

Je conçois des API et des microservices **Java / Spring Boot**, et je construis l'interface **Angular** qui va avec quand le projet le demande. Je travaille surtout sur des sujets où une erreur coûte cher : paiements, isolation des données entre clients, données sensibles, messagerie à fort volume.

<br>

## En ce moment · Wirepick

Je suis le développeur backend principal du **portail unifié des services USSD, Voice, WhatsApp et SMS** de [Wirepick](https://wirepick.com/), utilisé par les équipes internes et par les clients.

```
 Angular (admin)  ─┐                                  ┌─  USSD     · statistiques, simulation de scénarios
                   ├──►  API Spring Boot (Java 17)  ──┼─  Voice    · campagnes TTS
 Angular (client) ─┘     JWT séparés · OTP            ├─  WhatsApp · campagnes
                         6 bases MySQL                └─  SMS      · messages par opérateur
```

<br>

## Projets choisis

<table>
<tr>
<td width="50%" valign="top">

### [togo-geo-spring-boot-starter](https://github.com/0xbignuel/togo-geo-spring-boot-starter)
<sub>OPEN SOURCE · MAVEN CENTRAL</sub>

Les régions, préfectures, communes et cantons du Togo dans une application Spring Boot. Une seule dépendance à ajouter : pas de base de données, pas de configuration, pas d'API externe.

```xml
<dependency>
  <groupId>io.github.emanou02</groupId>
  <artifactId>togo-geo-spring-boot-starter</artifactId>
  <version>0.2.0</version>
</dependency>
```

<sub>Java · Spring Boot 3 · Python (ingestion des données)</sub>

</td>
<td width="50%" valign="top">

### Upfund
<sub>FINTECH · FINANCEMENT PARTICIPATIF</sub>

Une plateforme de financement participatif pensée pour le Togo, avec les moyens de paiement locaux.

- Paiements par **FedaPay**. Un **verrou pessimiste** sur chaque contribution garantit qu'un webhook reçu deux fois n'est compté qu'une fois
- Le montant payé est comparé au montant attendu avant d'être crédité
- Les fonds sont débloqués **par jalons**, et une tâche planifiée lance les remboursements des campagnes expirées
- Les règles financières sont couvertes par des tests **JUnit**

<sub>Spring Boot · Spring Security · JPA · JUnit</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Rokastock
<sub>SAAS · GESTION DE STOCK MULTI-DÉPÔTS</sub>

- **Isolation stricte** de chaque dépôt : il est lu dans le compte de l'utilisateur, jamais dans un en-tête HTTP
- Une requête sans dépôt identifié **échoue** au lieu de tout renvoyer
- Le serveur recalcule chaque vente et **fige le prix** sur la ligne
- Chaque mouvement de stock est historisé, et un journal d'audit masque les champs sensibles

<sub>Spring Boot · Angular · JWT</sub>

</td>
<td width="50%" valign="top">

### [ANONYMIS](https://github.com/0xbignuel/ANONYMIS)
<sub>IA · DONNÉES SENSIBLES</sub>

Un moteur local qui détecte et masque les données sensibles (NER et expressions régulières) avant qu'un texte ne soit envoyé à un modèle d'IA.

### [encryptor](https://github.com/0xbignuel/encryptor)
<sub>SÉCURITÉ</sub>

Un chiffrement hybride **AES + RSA** en Java.

<sub>Python · NLP · Java</sub>

</td>
</tr>
</table>

<br>

## Stack

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=java,spring,angular,ts,postgres,mysql,redis,kafka,rabbitmq,docker,githubactions,react,py,fastapi&theme=dark&perline=14">
    <img alt="Java, Spring, Angular, TypeScript, PostgreSQL, MySQL, Redis, Kafka, RabbitMQ, Docker, GitHub Actions, React, Python, FastAPI" src="https://skillicons.dev/icons?i=java,spring,angular,ts,postgres,mysql,redis,kafka,rabbitmq,docker,githubactions,react,py,fastapi&theme=light&perline=14">
  </picture>
</p>

| | |
|---|---|
| **Backend** | Java 17+, Spring Boot, Spring Security / JWT, Spring Data JPA, Flyway |
| **Données & messagerie** | PostgreSQL, MySQL, Redis, Kafka, RabbitMQ |
| **Tests & livraison** | JUnit 5, Mockito, Testcontainers, Docker, CI/CD, Dokploy |
| **Frontend** | Angular, TypeScript, React, React Native |
| **Python** | FastAPI, Django, NLP |

<br>

## Parcours

| | |
|---|---|
| **2025 – aujourd'hui** | Développeur Full Stack · **Wirepick** |
| **2024 – aujourd'hui** | Créateur de contenu bénévole · **Oozons** : articles, tutoriels et webinaires |
| **2022 – 2025** | Licence Génie Logiciel · **IPNET Institute of Technology** · prix du *Meilleur projet* (2025) et de l'*Excellence académique* (2024) |
| **Certifications** | Introduction to Back-End Development (Coursera) · Agile & Predictive Project Management · Data Science Orientation (IBM) |

<br>

<p>
  <img height="165" alt="Statistiques GitHub" src="https://github-readme-stats.vercel.app/api?username=0xbignuel&show_icons=true&hide_border=true&bg_color=00000000&title_color=6DB33F&icon_color=6DB33F&text_color=8b949e&hide_title=false&count_private=true">
  <img height="165" alt="Langages principaux" src="https://github-readme-stats.vercel.app/api/top-langs/?username=0xbignuel&layout=compact&hide_border=true&bg_color=00000000&title_color=6DB33F&text_color=8b949e&langs_count=6">
</p>

<sub>Ouvert aux missions freelance et aux postes backend Java / Spring Boot. Le plus simple pour me joindre : [LinkedIn](https://linkedin.com/in/koffi-emmanuel-ahiabor).</sub>
