  # lecteur-plaques


<!DOCTYPE html>

<html lang="fr">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Lecteur de plaques</title>

<script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>

<style>

body {

  font-family: Arial, sans-serif;

  background: #111827;

  color: white;

  padding: 18px;

  max-width: 500px;

  margin: auto;

}

h1 { text-align: center; }

input, button {

  box-sizing: border-box;

  width: 100%;

  padding: 14px;

  margin: 7px 0;

  border: none;

  border-radius: 9px;

  font-size: 16px;

}

input { background: white; color: black; }

button {

  background: #2563eb;

  color: white;

  font-weight: bold;

}

.camera { background: #059669; }

.stop { background: #dc2626; }

.card {

  background: #263449;

  padding: 14px;

  border-radius: 9px;

  margin-top: 10px;

}

video {

  width: 100%;

  border-radius: 10px;

  margin-top: 10px;

}

</style>

</head>

<body>

<h1>🚗 Lecteur de plaques</h1>

<h3>Ajouter un véhicule</h3>

<input id="plaque" placeholder="Plaque (AA-123-AA)">

<input id="nom" placeholder="Nom">

<input id="prenom" placeholder="Prénom">

<button onclick="ajouter()">Enregistrer</button>

<h3>📷 Scanner une plaque</h3>

<button class="camera" onclick="demarrerCamera()">Ouvrir la caméra</button>

<video id="video" autoplay playsinline muted></video>

<button class="camera" onclick="scanner()">Photographier et reconnaître</button>

<button class="stop" onclick="arreterCamera()">Fermer la caméra</button>

<p id="status">Caméra inactive.</p>

<h3>Plaque reconnue</h3>

<input id="recherche" placeholder="Plaque détectée">

<button onclick="rechercher()">Rechercher dans ma base</button>

<div id="result"></div>

<h3>Mes véhicules enregistrés</h3>

<div id="liste"></div>

<script>

let vehicules = JSON.parse(

  localStorage.getItem("vehicules") || "[]"

);

let stream = null;

function normaliser(p) {

  return p.toUpperCase().replace(/[^A-Z0-9]/g, "");

}

function sauvegarder() {

  localStorage.setItem("vehicules", JSON.stringify(vehicules));

  afficher();

}

function ajouter() {

  const plaque = normaliser(document.getElementById("plaque").value);

  const nom = document.getElementById("nom").value.trim();

  const prenom = document.getElementById("prenom").value.trim();

  if (!plaque || !nom || !prenom) {

    alert("Remplis les trois champs.");

    return;

  }

  if (vehicules.some(v => v.plaque === plaque)) {

    alert("Cette plaque existe déjà.");

    return;

  }

  vehicules.push({ plaque, nom, prenom });

  sauvegarder();

  document.getElementById("plaque").value = "";

  document.getElementById("nom").value = "";

  document.getElementById("prenom").value = "";

  alert("Véhicule enregistré !");

}

async function demarrerCamera() {

  const video = document.getElementById("video");

  try {

    if (!navigator.mediaDevices?.getUserMedia) {

      throw new Error("Utilise une page HTTPS pour la caméra.");

    }

    stream = await navigator.mediaDevices.getUserMedia({

      video: { facingMode: { ideal: "environment" } },

      audio: false

    });

    video.srcObject = stream;

    await video.play();

    document.getElementById("status").textContent =

      "Caméra activée. Vise la plaque.";

  } catch (e) {

    document.getElementById("status").textContent =

      "Erreur caméra : " + e.message;

  }

}

function arreterCamera() {

  if (stream) {

    stream.getTracks().forEach(track => track.stop());

    stream = null;

  }

  document.getElementById("video").srcObject = null;

  document.getElementById("status").textContent = "Caméra inactive.";

}

async function scanner() {

  const video = document.getElementById("video");

  const canvas = document.createElement("canvas");

  if (!stream || !video.videoWidth) {

    alert("Ouvre d'abord la caméra.");

    return;

  }

  canvas.width = video.videoWidth;

  canvas.height = video.videoHeight;

  canvas.getContext("2d").drawImage(video, 0, 0);

  const status = document.getElementById("status");

  status.textContent = "Lecture de la plaque en cours...";

  try {

    const result = await Tesseract.recognize(canvas, "eng", {

      logger: m => {

        if (m.status === "recognizing text") {

          status.textContent =

            "Reconnaissance : " + Math.round(m.progress * 100) + "%";

        }

      }

    });

    const texte = result.data.text.toUpperCase();

    const match = texte.match(

      /[A-Z]{2}[\s-]*[0-9]{3}[\s-]*[A-Z]{2}/

    );

    if (!match) {

      status.textContent = "Plaque non reconnue. Réessaie.";

      return;

    }

    const plaque = normaliser(match[0]);

    document.getElementById("recherche").value = plaque;

    status.textContent = "Plaque détectée : " + plaque;

    rechercher();

  } catch (e) {

    status.textContent = "Erreur de lecture : " + e.message;

  }

}

function rechercher() {

  const plaque = normaliser(document.getElementById("recherche").value);

  const v = vehicules.find(item => item.plaque === plaque);

  const result = document.getElementById("result");

  result.replaceChildren();

  const card = document.createElement("div");

  card.className = "card";

  card.textContent = v

    ? "Plaque : " + v.plaque + " | Nom : " + v.nom + " | Prénom : " + v.prenom

    : "Aucun véhicule correspondant dans ta base.";

  result.appendChild(card);

}

function supprimer(plaque) {

  if (!confirm("Supprimer ce véhicule ?")) return;

  vehicules = vehicules.filter(v => v.plaque !== plaque);

  sauvegarder();

}

function afficher() {

  const liste = document.getElementById("liste");

  liste.replaceChildren();

  vehicules.forEach(v => {

    const card = document.createElement("div");

    card.className = "card";

    const info = document.createElement("p");

    info.textContent = v.plaque + " — " + v.prenom + " " + v.nom;

    const btn = document.createElement("button");

    btn.className = "stop";

    btn.textContent = "Supprimer";

    btn.onclick = () => supprimer(v.plaque);

    card.append(info, btn);

    liste.appendChild(card);

  });

}

afficher();

</script>

</body>

</html>