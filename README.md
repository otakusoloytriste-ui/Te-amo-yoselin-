# Te-amo-yoselin-
Flores para mí princesa 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Para ti 🌼</title>
<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: linear-gradient(#fffbe6, #ffe066);
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  overflow: hidden;
}

.slide {
  text-align: center;
  font-size: 2em;
  position: absolute;
  opacity: 0;
  transition: opacity 1s;
}

.active {
  opacity: 1;
}

.flower {
  font-size: 3em;
}
</style>
</head>
<body>

<div class="slide active">Hola 🌼</div>
<div class="slide">Esto es para ti</div>
<div class="slide flower">🌼🌼🌼🌼🌼</div>
<div class="slide">Porque sí…</div>
<div class="slide">Y porque me importas 💛</div>

<script>
let slides = document.querySelectorAll('.slide');
let index = 0;

setInterval(() => {
  slides[index].classList.remove('active');
  index = (index + 1) % slides.length;
  slides[index].classList.add('active');
}, 2000);
</script>

</body>
</html>
