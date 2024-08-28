
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Design Tool</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>My Design Tool</h1>
        <nav>
            <ul>
                <li><a href="#features">Features</a></li>
                <li><a href="#pricing">Pricing</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>
    <main>
        <section id="hero">
            <h2>Welcome to My Design Tool</h2>
            <p>Create stunning graphics with ease.</p>
            <button id="getStarted">Get Started</button>
        </section>
        <section id="features">
            <h2>Features</h2>
            <div class="feature">
                <h3>Easy to Use</h3>
                <p>Our tool is intuitive and user-friendly.</p>
            </div>
            <div class="feature">
                <h3>High-Quality Designs</h3>
                <p>Create professional designs with high-quality assets.</p>
            </div>
            <div class="feature">
                <h3>Customizable Templates</h3>
                <p>Choose from a variety of templates and customize them as needed.</p>
            </div>
        </section>
        <section id="pricing">
            <h2>Pricing</h2>
            <div class="pricing-option">
                <h3>Free Plan</h3>
                <p>Basic features with limited access.</p>
            </div>
            <div class="pricing-option">
                <h3>Pro Plan</h3>
                <p>Advanced features and unlimited access.</p>
            </div>
        </section>
        <section id="contact">
            <h2>Contact Us</h2>
            <form id="contactForm">
                <label for="name">Name:</label>
                <input type="text" id="name" name="name" required>
                <label for="email">Email:</label>
                <input type="email" id="email" name="email" required>
                <label for="message">Message:</label>
                <textarea id="message" name="message" required></textarea>
                <button type="submit">Send</button>
            </form>
        </section>
    </main>
    <footer>
        <p>&copy; 2024 My Design Tool</p>
    </footer>
    <script src="script.js"></script>
</body>
</html>