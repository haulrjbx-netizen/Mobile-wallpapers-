<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>خلفيات طبيعة</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    background: #111;
    color: #fff;
    text-align: center;
}

h1 {
    padding: 15px;
}

.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
    gap: 10px;
    padding: 10px;
}

.gallery img {
    width: 100%;
    height: 250px;
    object-fit: cover;
    border-radius: 10px;
    transition: 0.3s;
    cursor: pointer;
}

.gallery img:hover {
    transform: scale(1.05);
}

</style>
</head>

<body>

<h1>🌿 خلفيات طبيعة</h1>

<div class="gallery" id="gallery"></div>

<script>
const gallery = document.getElementById("gallery");

// توليد 500 صورة طبيعة تلقائي
for(let i = 1; i <= 500; i++) {
    let img = document.createElement("img");

    img.src = `https://source.unsplash.com/400x800/?nature&sig=${i}`;
    
    img.onclick = () => {
        window.open(img.src, "_blank");
    };

    gallery.appendChild(img);
}
</script>

</body>
</html>
