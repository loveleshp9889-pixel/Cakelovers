<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Cakelovers | Fresh Cakes Online</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>

<header class="header">
  <h1>🎂 Cakelovers</h1>
  <p>Freshly Baked • Made with Love • Cash on Delivery</p>
  <button class="cart-btn" onclick="openCart()">🛒 Cart (<span id="cart-count">0</span>)</button>
</header>

<section class="hero">
  <h2>Delicious Cakes for Every Occasion</h2>
  <p>Order now and get sweetness delivered to your door</p>
</section>

<main class="products" id="products"></main>

<!-- CART -->
<div class="cart" id="cart">
  <h2>Your Order</h2>
  <div id="cart-items"></div>

  <input id="name" placeholder="Your Name" />
  <input id="phone" placeholder="Phone Number" />
  <textarea id="address" placeholder="Delivery Address"></textarea>

  <button onclick="placeOrder()">Place Order (Cash on Delivery)</button>
  <button class="close" onclick="closeCart()">Close</button>
</div>

<script src="script.js"></script>
</body>
</html>
const products = [
  { id: 1, name: "Chocolate Cake", price: 500, img: "https://images.unsplash.com/photo-1606890737304-57a1ca8a5b62" },
  { id: 2, name: "Vanilla Cake", price: 450, img: "https://images.unsplash.com/photo-1542826438-bd32f43d626f" },
  { id: 3, name: "Red Velvet Cake", price: 600, img: "https://images.unsplash.com/photo-1614707267537-b85aaf00c4b7" },
  { id: 4, name: "Black Forest Cake", price: 550, img: "https://images.unsplash.com/photo-1578985545062-69928b1d9587" },
  { id: 5, name: "Strawberry Cake", price: 480, img: "https://images.unsplash.com/photo-1589302168068-964664d93dc0" },
  { id: 6, name: "Butterscotch Cake", price: 520, img: "https://images.unsplash.com/photo-1604413191066-4dd20bedf486" },
  { id: 7, name: "Pineapple Cake", price: 460, img: "https://images.unsplash.com/photo-1599785209707-28c6d1d2f7b5" },
  { id: 8, name: "Blueberry Cake", price: 580, img: "https://images.unsplash.com/photo-1612197528440-6c6d3d1f5b16" },
  { id: 9, name: "Mango Cake", price: 500, img: "https://images.unsplash.com/photo-1606313564200-e75d5e30476c" },
  { id: 10, name: "Custom Cake", price: 700, img: "https://images.unsplash.com/photo-1601979031925-424e53b6caaa" }
];

let cart = [];

const productsDiv = document.getElementById("products");

products.forEach(p => {
  const div = document.createElement("div");
  div.className = "product";
  div.innerHTML = `
    <img src="${p.img}" alt="${p.name}">
    <div class="product-content">
      <h3>${p.name}</h3>
      <p>₹${p.price}</p>
      <button onclick="addToCart(${p.id})">Add to Cart</button>
    </div>
  `;
  productsDiv.appendChild(div);
});

function addToCart(id) {
  const product = products.find(p => p.id === id);
  cart.push(product);
  document.getElementById("cart-count").innerText = cart.length;
}

function openCart() {
  document.getElementById("cart").style.display = "block";
  renderCart();
}

function closeCart() {
  document.getElementById("cart").style.display = "none";
}

function renderCart() {
  const cartItems = document.getElementById("cart-items");
  cartItems.innerHTML = "";
  let total = 0;

  cart.forEach(item => {
    total += item.price;
    cartItems.innerHTML += `<p>${item.name} - ₹${item.price}</p>`;
  });

  cartItems.innerHTML += `<strong>Total: ₹${total}</strong>`;
}

function placeOrder() {
  if (!name.value || !phone.value || !address.value) {
    alert("Please fill all details");
    return;
  }
  alert("🎉 Thank you for ordering from Cakelovers!");
  cart = [];
  closeCart();
  document.getElementById("cart-count").innerText = 0;
}
