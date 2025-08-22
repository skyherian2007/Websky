# Websky

     nano index.html

     <!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VyNxSky Website</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="overlay">
  <h1>Welcome To Website VyNxSky</h1>
  <p>Selamat datang di website keren dengan foto full layar.</p>
  <div class="buttons">
    <a href="#about" class="btn">About</a>
    <a href="#gallery" class="btn">Gallery</a>
    <a href="#contact" class="btn">Contact</a>
  </div>
</div>

<section id="about">
  <h2>About VyNxSky</h2>
  <p>Kami membuat website ini dengan tampilan modern dan interaktif. Semua bisa diakses dengan mudah dari HP atau laptop.</p>
</section>

<section id="gallery">
  <h2>Gallery</h2>
  <div class="gallery-container">
    <img src="https://raw.githubusercontent.com/NdikzDatabase/Database/main/Database/1755612729218-tdft7y.jpg" alt="Foto 1">
    <img src="https://raw.githubusercontent.com/NdikzDatabase/Database/main/Database/1755612697709-w04mvm.jpg" alt="Foto 2">
    <img src="https://raw.githubusercontent.com/NdikzDatabase/Database/main/Database/1755612711971-5jl9vx.jpg" alt="Foto 3">
  </div>
</section>

<section id="contact">
  <h2>Contact</h2>
  <p>Email:
skyherian2007@gmail.com</p>
  <p>Phone: +6285211069474</p>
</section>

</body>
</html>

    nano style.css

body {
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
    background: url('https://raw.githubusercontent.com/NdikzDatabase/Database/main/Database/1755612729218-tdft7y.jpg') no-repeat center center fixed;
    background-size: cover;
    color: white;
}

.overlay {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background-color: rgba(0,0,0,0.5);
    text-align: center;
}

.overlay h1 {
    font-size: 60px;
    margin: 0;
    text-shadow: 2px 2px 10px rgba(0,0,0,0.7);
}

.overlay p {
    font-size: 24px;
    margin: 15px 0;
    text-shadow: 1px 1px 5px rgba(0,0,0,0.7);
}

.buttons {
    margin-top: 20px;
}

.btn {
    text-decoration: none;
    color: white;
    background-color: #00796b;
    padding: 10px 20px;
    margin: 5px;
    border-radius: 8px;
    transition: background-color 0.3s, transform 0.3s;
}

.btn:hover {
    background-color: #004d40;
    transform: scale(1.1);
}

section {
    padding: 80px 20px;
    background-color: rgba(0,0,0,0.7);
    text-align: center;
}

section h2 {
    font-size: 40px;
    margin-bottom: 20px;
}

section p {
    font-size: 20px;
    max-width: 700px;
    margin: auto;
}

.gallery-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 15px;
}

.gallery-container img {
    width: 200px;
    height: 200px;
    object-fit: cover;
    border-radius: 15px;
    transition: transform 0.3s;
}

.gallery-container img:hover {
    transform: scale(1.05);
}
