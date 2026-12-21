# Spare-parts-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LODHI AC PARTS | Premium AC Spare Parts</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #181818;
    color: white;
}

header {
    background: #090909;
    padding: 22px 5%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
    border-bottom: 2px solid #aaa;
}

.logo {
    font-size: 25px;
    font-weight: bold;
    color: #d0d0d0;
}

.logo span {
    color: white;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 8px;
    font-size: 14px;
}

nav a:hover {
    color: #bbb;
}

.hero {
    text-align: center;
    padding: 75px 15px;
    background: linear-gradient(135deg, #333, #080808);
}

.hero h1 {
    font-size: 38px;
    margin-bottom: 15px;
}

.hero h1 span {
    color: #c2c2c2;
}

.hero p {
    color: #ddd;
    margin-bottom: 25px;
}

.btn {
    display: inline-block;
    background: #c5c5c5;
    color: #111;
    padding: 12px 23px;
    border-radius: 5px;
    text-decoration: none;
    font-weight: bold;
}

.btn:hover {
    background: white;
}

.section {
    padding: 45px 5%;
}

.section h2 {
    text-align: center;
    margin-bottom: 25px;
    font-size: 28px;
}

.controls {
    display: flex;
    justify-content: center;
    gap: 12px;
    flex-wrap: wrap;
    margin-bottom: 25px;
}

.controls input,
.controls select {
    padding: 12px;
    background: #292929;
    color: white;
    border: 1px solid #777;
    border-radius: 5px;
    min-width: 210px;
}

.product-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
    gap: 20px;
}

.product {
    background: #292929;
    border: 1px solid #555;
    border-radius: 9px;
    padding: 17px;
    text-align: center;
    transition: 0.3s;
}

.product:hover {
    transform: translateY(-5px);
    border-color: #ccc;
}

.product-image {
    height: 130px;
    background: linear-gradient(135deg, #444, #171717);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 43px;
    border-radius: 6px;
    margin-bottom: 15px;
}

.product h3 {
    font-size: 17px;
    margin-bottom: 8px;
}

.product p {
    color: #bbb;
    font-size: 13px;
    margin-bottom: 14px;
}

.order {
    display: block;
    background: #bfbfbf;
    color: #111;
    padding: 10px;
    border-radius: 5px;
    text-decoration: none;
    font-weight: bold;
}

.order:hover {
    background: white;
}

.about {
    background: #242424;
    text-align: center;
    line-height: 1.8;
}

.about p {
    max-width: 700px;
    margin: auto;
    color: #ccc;
}

.contact {
    text-align: center;
}

.contact p {
    margin: 12px;
    color: #ddd;
}

footer {
    background: #080808;
    color: #aaa;
    text-align: center;
    padding: 22px;
    border-top: 1px solid #555;
}

@media(max-width:600px) {
    header {
        justify-content: center;
        text-align: center;
    }

    .hero h1 {
        font-size: 29px;
    }

    nav a {
        display: inline-block;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">LODHI <span>AC PARTS</span></div>

    <nav>
        <a href="#home">Home</a>
        <a href="#products">Products</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="hero" id="home">
    <h1>PREMIUM <span>LODHI AC PARTS</span></h1>
    <p>Quality Air Conditioner Spare Parts & Accessories</p>
    <a href="#products" class="btn">Explore Products</a>
</section>

<section class="section" id="products">
    <h2>Our AC Products</h2>

    <div class="controls">
        <input
            type="text"
            id="searchInput"
            placeholder="Search AC parts..."
        >

        <select id="categoryFilter">
            <option value="all">All Categories</option>
            <option value="Electrical">Electrical Parts</option>
            <option value="Cooling">Cooling Parts</option>
            <option value="Motor">Motor Parts</option>
            <option value="Accessories">Accessories</option>
        </select>
    </div>

    <p id="resultCount" style="text-align:center;margin-bottom:20px;color:#bbb;"></p>

    <div class="product-grid" id="productGrid"></div>
</section>

<section class="section about" id="about">
    <h2>About LODHI AC PARTS</h2>
    <p>
        Welcome to LODHI AC PARTS. We provide a range of air
        conditioner spare parts and accessories. Contact us on
        WhatsApp to ask about product availability and prices.
    </p>
</section>

<section class="section contact" id="contact">
    <h2>Contact Us</h2>
    <p>WhatsApp: 03190106880</p>
    <p>Pakistan</p>
    <a
        class="btn"
        href="https://wa.me/923190106880"
        target="_blank"
    >
        Contact on WhatsApp
    </a>
</section>

<footer>
    <p>© 2026 LODHI AC PARTS | All Rights Reserved</p>
</footer>

<script>
const whatsappNumber = "923190106880";

const products = [
    {name:"AC Compressor", category:"Cooling", icon:"❄️"},
    {name:"Condenser Coil", category:"Cooling", icon:"🌡️"},
    {name:"Evaporator Coil", category:"Cooling", icon:"❄️"},
    {name:"Expansion Valve", category:"Cooling", icon:"⚙️"},
    {name:"PCB Board", category:"Electrical", icon:"🔌"},
    {name:"Capacitor", category:"Electrical", icon:"🔋"},
    {name:"Contactor", category:"Electrical", icon:"⚡"},
    {name:"Relay", category:"Electrical", icon:"🔧"},
    {name:"Fuse", category:"Electrical", icon:"🔌"},
    {name:"Temperature Sensor", category:"Electrical", icon:"🌡️"},
    {name:"Display Board", category:"Electrical", icon:"📟"},
    {name:"Terminal Block", category:"Electrical", icon:"🔩"},
    {name:"Fan Motor", category:"Motor", icon:"⚙️"},
    {name:"Blower Motor", category:"Motor", icon:"🌀"},
    {name:"Fan Blade", category:"Motor", icon:"🌀"},
    {name:"Swing Motor", category:"Motor", icon:"⚙️"},
    {name:"AC Remote", category:"Accessories", icon:"🎛️"},
    {name:"Copper Pipe", category:"Accessories", icon:"🛠️"},
    {name:"Drain Pipe", category:"Accessories", icon:"〰️"},
    {name:"Pipe Insulation", category:"Accessories", icon:"🧰"},
    {name:"Air Filter", category:"Accessories", icon:"▤"},
    {name:"AC Brackets", category:"Accessories", icon:"🔩"},
    {name:"Copper Fittings", category:"Accessories", icon:"🔧"},
    {name:"Insulation Tape", category:"Accessories", icon:"📦"}
];

const grid = document.getElementById("productGrid");
const searchInput = document.getElementById("searchInput");
const categoryFilter = document.getElementById("categoryFilter");
const resultCount = document.getElementById("resultCount");

function displayProducts() {
    const search = searchInput.value.toLowerCase();
    const category = categoryFilter.value;

    const filtered = products.filter(product => {
        const matchesName = product.name.toLowerCase().includes(search);
        const matchesCategory =
            category === "all" || product.category === category;

        return matchesName && matchesCategory;
    });

    grid.innerHTML = "";

    resultCount.textContent = filtered.length + " products found";

    filtered.forEach(product => {
        const message = "Assalam o Alaikum, I want to know the price and availability of " + product.name;

        const card = document.createElement("div");
        card.className = "product";

        card.innerHTML = `
            <div class="product-image">${product.icon}</div>
            <h3>${product.name}</h3>
            <p>${product.category}</p>
            <a
                class="order"
                href="https://wa.me/${whatsappNumber}?text=${encodeURIComponent(message)}"
                target="_blank"
                rel="noopener"
            >
                Order on WhatsApp
            </a>
        `;

        grid.appendChild(card);
    });
}

searchInput.addEventListener("input", displayProducts);
categoryFilter.addEventListener("change", displayProducts);

displayProducts();
</script>

</body>
</html>
