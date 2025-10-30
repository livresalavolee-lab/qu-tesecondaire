# qu-tesecondaire
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Réponse rapide</title>
  <style>
    body {
      background: linear-gradient(135deg, #111, #222); /* fond noir plus doux avec dégradé */
      color: #fff; /* texte blanc */
      font-family: Arial, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      text-align: center;
    }

    input {
      padding: 10px;
      font-size: 16px;
      margin-bottom: 10px;
      border: none;
      border-radius: 5px;
      width: 200px;
      text-align: center;
    }

    button {
      padding: 10px 20px;
      font-size: 16px;
      background-color: #4B0082; /* violet foncé */
      color: #fff; /* texte du bouton en blanc */
      border: none;
      border-radius: 5px;
      cursor: pointer;
      transition: background 0.3s;
    }

    button:hover {
      background-color: #6A0DAD; /* violet clair au survol */
    }

    #resultat {
      margin-top: 20px;
      font-size: 24px;
      font-weight: bold;
      min-height: 30px; /* pour éviter que le texte “sautille” */
    }
  </style>
</head>
<body>
  <input type="text" id="motInput" placeholder="Écris ici">
  <button onclick="verifierMot()">Valider</button>
  <p id="resultat"></p>

  <script>
    function verifierMot() {
      const mot = document.getElementById("motInput").value.toLowerCase();
      const resultat = document.getElementById("resultat");

      if(mot === "dance") {
        resultat.textContent = "Lolo";
      } else {
        resultat.textContent = "Mot non reconnu.";
      }
    }
  </script>
</body>
</html>
