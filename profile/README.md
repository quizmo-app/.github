<div align="center">

<img src="https://raw.githubusercontent.com/quizmo-app/.github/main/profile/assets/banner.svg" alt="Quizmo — quiz en direct pour vos cours" width="100%"/>

<br/>

[![React](https://img.shields.io/badge/React_19-6c2bd9?style=for-the-badge&logo=react&logoColor=white)](https://github.com/quizmo-app/quizmo_frontend)
[![TypeScript](https://img.shields.io/badge/TypeScript-ff4d6d?style=for-the-badge&logo=typescript&logoColor=white)](https://github.com/quizmo-app/quizmo_frontend)
[![Tailwind](https://img.shields.io/badge/Tailwind_v4-00a896?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://github.com/quizmo-app/quizmo_frontend)
[![FastAPI](https://img.shields.io/badge/FastAPI-1c1033?style=for-the-badge&logo=fastapi&logoColor=white)](https://github.com/quizmo-app/quizmo_backend)

**Importez un cours PDF. Insérez vos quiz. Lancez la séance.**

</div>

> [!WARNING]
> **Projet en cours de développement.** Quizmo n'est pas encore finalisé : certaines fonctionnalités sont incomplètes ou susceptibles de changer.

<br/>

## 🎬 Comment ça marche

<div align="center">
<img src="https://raw.githubusercontent.com/quizmo-app/.github/main/profile/assets/steps.svg" alt="1. Lancer, 2. Répondre, 3. Podium" width="100%"/>
</div>

<br/>

## ✨ Fonctionnalités

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>📄 Importer un cours</h3>
      Déposez votre PDF : Quizmo en génère les miniatures de pages et conserve les versions du cours.
    </td>
    <td width="33%" valign="top">
      <h3>🧩 Créer des quiz</h3>
      QCM (choix unique ou multiple) et questions libres, validés avant enregistrement.
    </td>
    <td width="33%" valign="top">
      <h3>📌 Insérer dans le cours</h3>
      Placez un quiz après la page de votre choix et réorganisez-les d'un geste.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>📺 Présenter en séance</h3>
      Mode plein écran : sommaire, navigation au clavier, QR code et code PIN pour rejoindre.
    </td>
    <td width="33%" valign="top">
      <h3>🏆 Classement &amp; podium</h3>
      Le classement s'anime en direct pour clore chaque séance.
    </td>
    <td width="33%" valign="top">
      <h3>🗂️ Gérer ses cours</h3>
      Tableau de bord clair : ouvrir, présenter, modifier, restaurer une version ou supprimer.
    </td>
  </tr>
</table>

<br/>

## 📦 Les dépôts

| | Dépôt | Rôle | Stack |
|---|---|---|---|
| 🖥️ | [**quizmo_frontend**](https://github.com/quizmo-app/quizmo_frontend) | Application web : tableau de bord enseignant et écran de séance | React 19 · TypeScript · Vite · Tailwind CSS v4 |
| ⚙️ | [**quizmo_backend**](https://github.com/quizmo-app/quizmo_backend) | API REST : cours, quiz, insertions, classement | FastAPI · Python 3.11+ · uv |

<br/>

## 🚀 Démarrage rapide

<details>
<summary><b>🖥️ Lancer le frontend</b> — aucun backend nécessaire en mode démo</summary>

<br/>

```bash
git clone https://github.com/quizmo-app/quizmo_frontend.git
cd quizmo_frontend
npm install
npm run dev
```

L'application est servie sur `http://localhost:5173`. Par défaut (`VITE_API_MODE=mock`), toutes les données viennent d'un faux back-end en mémoire : aucun appel réseau n'est émis.

</details>

<details>
<summary><b>⚙️ Lancer le backend</b></summary>

<br/>

```bash
git clone https://github.com/quizmo-app/quizmo_backend.git
cd quizmo_backend
uv sync
uv run fastapi dev app/main.py
```

L'API est servie sur `http://localhost:8000` ; la documentation interactive (Swagger) est disponible sur `http://localhost:8000/docs`.

</details>

<br/>

## 🎨 Identité visuelle

Quizmo emprunte le langage des quiz en direct : **aplats saturés, formes très arrondies, typographie épaisse** et gros chiffres lisibles depuis le fond d'une salle. Deux thèmes, deux contextes : le *tableau de bord* (clair) pour préparer, la *session live* (violet profond) pour projeter.

<div align="center">
<img src="https://raw.githubusercontent.com/quizmo-app/.github/main/profile/assets/palette.svg" alt="Palette Quizmo : brand, accent, success, danger, ink, surface" width="100%"/>
</div>

> [!WARNING]
> **Identité visuelle provisoire.** Les couleurs, les polices et le logo peuvent encore évoluer.

Titres en **Fredoka**, interface en **Poppins**. La charte complète se trouve dans le [dépôt frontend](https://github.com/quizmo-app/quizmo_frontend/blob/develop/docs/charte-graphique.md).

<br/>

<!--
## 👥 L'équipe
Ajoutez ici les membres, par exemple :
- [@mq2vin](https://github.com/mq2vin)
-->

<div align="center">

<sub>Projet étudiant · BUT Informatique · IUT de Montreuil</sub>

</div>
