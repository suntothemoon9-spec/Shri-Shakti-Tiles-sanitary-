<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shri Shakti Tiles & Sanitary | Najafgarh, New Delhi</title>
    <style>
        /* General Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f4f4f4;
            color: #333;
            line-height: 1.6;
        }

        /* Header & Navigation */
        header {
            background-color: #1a1a1a;
            color: #fff;
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: auto;
        }

        .nav-wrapper {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: #f39c12; /* Gold/Orange accent */
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 20px;
        }

        nav ul li a {
            color: #fff;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav ul li a:hover {
            color: #f39c12;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1600585154340-be6161a56a0c?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80') center/cover;
            height: 60vh;
            display: flex;
            align-items: center;
            text-align: center;
            color: #fff;
        }

        .hero-content h1 {
            font-size: 3rem;
            margin-bottom: 20px;
        }

        .hero-content p {
            font-size: 1.2rem;
            margin-bottom: 30px;
        }

        .btn {
            display: inline-block;
            background-color: #f39c12;
            color: #fff;
            padding: 12px 30px;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            transition: background 0.3s;
        }

        .btn:hover {
            background-color: #e67e22;
        }

        /* About & Services Section */
        .section-title {
            text-align: center;
            margin: 40px 0;
            font-size: 2rem;
            color: #1a1a1a;
        }

        .services {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }

        .service-card {
            background: #fff;
            padding: 30px;
            border-radius: 8px;
            text-align: center;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }

        .service-card h3 {
            color: #f39c12;
            margin-bottom: 15px;
        }

        /* Contact Section */
        .contact-section {
            background-color: #1a1a1a;
            color: #fff;
            padding: 50px 0;
        }

        .contact-info {
            text-align: center;
            margin-bottom: 30px;
        }

        .contact-info p {
            font-size: 1.2rem;
            margin: 10px 0;
        }

        .contact-info a {
            color: #f39c12;
            text-decoration: none;
        }

        /* Footer */
        footer {
            background-color: #111;
            color: #aaa;
            text-align: center;
            padding: 15px 0;
            font-size: 0.9rem;
        }

        /* Mobile Responsive */
        @media (max-width: 768px) {
            .nav-wrapper {
                flex-direction: column;
                gap: 10px;
            }
            .hero-content h1 {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>

    <!-- Header / Navigation -->
    <header>
        <div class="container nav-wrapper">
            <div class="logo">Shri Shakti Tiles & Sanitary</div>
            <nav>
                <ul>
                    <li><a href="#home">Home</a></li>
                    <li><a href="#services">Products</a></li>
                    <li><a href="#contact">Contact Us</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container hero-content">
            <h1>Premium Tiles & Sanitary Ware</h1>
            <p>Transform Your Space with Shri Shakti Tiles Sanitary</p>
            <a href="tel:8802744027" class="btn">Call Us: 8802744027</a>
        </div>
    </section>

    <!-- Products / Services Section -->
    <section class="container" id="services">
        <h2 class="section-title">What We Offer</h2>
        <div class="services">
            <div class="service-card">
                <h3>Floor & Wall Tiles</h3>
                <p>Wide range of ceramic, vitrified, and designer tiles for your living room, kitchen, and bathroom.</p>
            </div>
            <div class="service-card">
                <h3>Sanitary Ware</h3>
                <p>Premium wash basins, toilets, and bathroom fittings from top brands to match your needs.</p>
            </div>
            <div class="service-card">
                <h3>Designer Tiles</h3>
                <p>Beautiful religious and customized designer tiles to add a unique touch to your home.</p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact-section" id="contact">
        <div class="container contact-info">
            <h2 class="section-title" style="color: #fff;">Visit Our Showroom</h2>
            <p><strong>Owner:</strong> Manish Kumar</p>
            <p><strong>Address:</strong> Plot No 42a, Ns Block, Near Ranaji Mandir Rd, Ranaji Enclave, Masudabad, Najafgarh, New Delhi, Delhi, 110043</p>
            <p><strong>Phone:</strong> <a href="tel:8802744027">8802744027</a></p>
            
            <!-- Google Maps Directions Link -->
            <a href="https://maps.google.com/?q=Plot+No+42a,+Ns+Block,+Near,+Ranaji+Mandir+Rd,+Ranaji+Enclave,+Masudabad,+Najafgarh,+New+Delhi,+Delhi,+110043" target="_blank" class="btn" style="margin-top: 20px;">Get Directions</a>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            &copy; 2023 Shri Shakti Tiles & Sanitary. All Rights Reserved. | Owner: Manish Kumar
        </div>
    </footer>

</body>
</html>
