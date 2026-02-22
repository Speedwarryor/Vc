# Vcconst heart = document.createElement("div");
heart.innerHTML = "❤️";  // Sets the content to a heart emoji
heart.className = "heart";
heart.style.left = Math.random() * 100 + "vw";
heart.style.fontSize = (Math.random() * 20 + 15) + "px";
document.body.appendChild(heart);
