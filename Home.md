Welcome to the Serama wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sri Lankan Clothing Collection</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Georgia', serif;
    }

    body {
      background: #fdfaf4;
      color: #1a1a1a;
      overflow-x: hidden;
    }

    /* Header space at top */
    .header-space {
      height: 100px;
      display: flex;
      justify-content: center;
      align-items: center;
      position: relative; /* Ensure it stays above slider */
      z-index: 10;
      background: #fdfaf4; /* Match body background */
    }

    .page-title {
      font-size: 3rem;
      color: #2b1e18;
      text-align: center;
      padding: 20px;
    }

    /* EDITED: Full-width slider container */
    .slider-container {
      width: 100vw;
      margin-left: calc(-50vw + 50%);
      height: 0;
      padding-bottom: 40%; /* Adjust height ratio as needed */
      position: relative;
      overflow: hidden;
      left: 0;
    }

    .slider {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
    }

    .slides {
      display: flex;
      width: 500%; /* 5 slides */
      height: 100%;
      animation: slide 20s infinite;
    }

    .slide {
      flex: 1 0 20%;
      height: 100%;
      position: relative;
    }

    /* EDITED: Full-width images */
    .slide img {
      width: 100vw;
      height: 100%;
      object-fit: cover;
      object-position: center;
    }

    /* Slide animation */
    @keyframes slide {
      0%, 15% { transform: translateX(0%); }
      20%, 35% { transform: translateX(-20%); }
      40%, 55% { transform: translateX(-40%); }
      60%, 75% { transform: translateX(-60%); }
      80%, 95% { transform: translateX(-80%); }
      100% { transform: translateX(-80%); }
    }

    /* Dot navigation */
    .slider-dots {
      position: absolute;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      gap: 10px;
      z-index: 10;
    }

    .dot {
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background: rgba(255,255,255,0.5);
      cursor: pointer;
      transition: all 0.3s ease;
    }

    .dot.active {
      background: #fff;
      transform: scale(1.2);
    }

    /* Rest of your existing styles */
    .border-frame {
      border: 20px solid transparent;
      padding: 1rem;
      border-image: url('https://upload.wikimedia.org/wikipedia/commons/3/3a/Kolam_border_1.png') 30 round;
      max-width: 1200px;
      margin: 2rem auto;
      background: white;
    }

    h1 {
      text-align: center;
      font-size: 3rem;
      margin: 2rem 0 1.5rem;
      color: #2b1e18;
      border-bottom: 10px double #c2a76f;
      padding-bottom: 1rem;
      max-width: 700px;
      margin-left: auto;
      margin-right: auto;
    }

    .product-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 2rem;
      padding: 2rem 0;
    }

    .product-card {
      background: #fffdf7;
      border-radius: 12px;
      box-shadow: 0 6px 18px rgba(0,0,0,0.1);
      padding: 1rem;
      transition: all 0.3s ease;
      cursor: pointer;
      border: 2px solid #c2a76f;
    }

    .product-card:hover {
      transform: translateY(-6px);
      box-shadow: 0 12px 24px rgba(0,0,0,0.15);
    }

    .product-image-container {
      width: 100%;
      height: 260px;
      background: white;
      border-radius: 8px;
      margin-bottom: 1rem;
      position: relative;
      overflow: hidden;
    }

    .product-image {
      width: 100%;
      height: 100%;
      object-fit: contain;
    }

    .product-hover-image {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      object-fit: contain;
      background: white;
      opacity: 0;
      transition: opacity 0.3s ease;
    }

    .product-card:hover .product-hover-image {
      opacity: 1;
    }

    .product-name {
      font-size: 1.2rem;
      font-weight: 600;
      color: #4a3e36;
      margin-bottom: 0.3rem;
    }

    .product-price {
      font-size: 1rem;
      color: #895c4a;
    }

    .cursor-circle {
      width: 20px;
      height: 20px;
      background-color: #c2a76f;
      border-radius: 50%;
      position: fixed;
      pointer-events: none;
      transform: translate(-50%, -50%);
      transition: transform 0.1s ease;
      z-index: 9999;
    }

    @media (max-width: 768px) {
      .header-space {
        height: 80px;
      }
      .page-title {
        font-size: 2rem;
      }
      .slider-container {
        padding-bottom: 60%; /* Taller on mobile */
      }
    }
  </style>
</head>
<body>
  <div class="cursor-circle" id="cursor"></div>

  <!-- Header space at top -->
  <div class="header-space">
    <h1 class="page-title">Serama Fasions</h1>
  </div>

  <!-- EDITED: Full-width Hero Image Slider -->
  <div class="slider-container">
    <div class="slider">
      <div class="slides">
        <div class="slide"><img src="C:\Users\dewmini\Pictures\Screenshots\Screenshot 2025-07-17 114144.png" alt="Sri Lankan Fashion"></div>
        <div class="slide"><img src="C:\Users\dewmini\Pictures\Screenshots\Screenshot 2025-07-17 114159.png" alt="Traditional Sri Lankan Textiles"></div>
        <div class="slide"><img src="C:\Users\dewmini\Pictures\Screenshots\Screenshot 2025-07-17 114144.png" alt="Sri Lankan Culture"></div>
        <div class="slide"><img src="C:\Users\dewmini\Pictures\Screenshots\Screenshot 2025-07-17 114240.png" alt="Handmade Textiles"></div>
        <div class="slide"><img src="C:\Users\dewmini\Pictures\Screenshots\Screenshot 2025-07-17 114159.png" alt="Traditional Designs"></div>
      </div>
    </div>
    <div class="slider-dots">
      <div class="dot active" data-slide="0"></div>
      <div class="dot" data-slide="1"></div>
      <div class="dot" data-slide="2"></div>
      <div class="dot" data-slide="3"></div>
      <div class="dot" data-slide="4"></div>
    </div>
  </div>

  <!-- Rest of your content -->
  <div class="border-frame">
    <h1>Our Products</h1>
    <div class="product-grid">
      <!-- Your product cards remain unchanged -->
      <div class="product-card">
        <div class="product-image-container">
          <img src="C:\Users\dewmini\Pictures\Screenshots\Screenshot 2025-07-17 100104.png" alt="Handloom Saree - Blue Elegance" class="product-image">
          <img src="C:\Users\dewmini\Pictures\Screenshots\Screenshot 2025-07-17 100118.png" alt="Handloom Saree alternate view" class="product-hover-image">
        </div>
        <div class="product-name">Handloom Saree - Blue Elegance</div>
        <div class="product-price">Rs. 5,500</div>
      </div>

      <div class="product-card">
        <div class="product-image-container">
          <img src="C:\Users\dewmini\Pictures\Screenshots\Screenshot 2025-07-17 100330.png" alt="Kurta Shirt - Coconut White" class="product-image">
        </div>
        <div class="product-name">Kurta Shirt - Coconut White</div>
        <div class="product-price">Rs. 2,900</div>
      </div>

      <div class="product-card">
        <div class="product-image-container">
          <img src="C:\Users\dewmini\Pictures\Screenshots\Screenshot 2025-07-17 100340.png" alt="Unisex Sarong - Crimson Woven" class="product-image">
        </div>
        <div class="product-name">Unisex Sarong - Crimson Woven</div>
        <div class="product-price">Rs. 3,200</div>
      </div>

      <div class="product-card">
        <div class="product-image-container">
          <img src="C:\Users\dewmini\Pictures\Screenshots\Screenshot 2025-07-17 100350.png" alt="Cultural Wrap Top - Sunset Red" class="product-image">
        </div>
        <div class="product-name">Cultural Wrap Top - Sunset Red</div>
        <div class="product-price">Rs. 2,500</div>
      </div>
    </div>
  </div>

  <script>
    // Smooth cursor animation
    const cursor = document.getElementById('cursor');
    document.addEventListener('mousemove', e => {
      cursor.style.left = e.pageX + 'px';
      cursor.style.top = e.pageY + 'px';
    });

    // Slider dot navigation
    const dots = document.querySelectorAll('.dot');
    dots.forEach(dot => {
      dot.addEventListener('click', function() {
        const slideIndex = parseInt(this.getAttribute('data-slide'));
        document.querySelector('.slides').style.transform = translateX(-${slideIndex * 20}%);
        
        dots.forEach(d => d.classList.remove('active'));
        this.classList.add('active');
      });
    });
  </script>
</body>
</html>