<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Product Landing Page</title>
    <style>
        /* Inline CSS for demo; move to external file in production */
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; color: #333; }
        header { background: #4CAF50; color: white; padding: 20px; text-align: center; }
        .hero { padding: 50px; text-align: center; background: #f4f4f4; }
        .features { display: flex; justify-content: space-around; padding: 50px; }
        .feature { flex: 1; margin: 0 10px; text-align: center; }
        footer { background: #333; color: white; text-align: center; padding: 20px; }
        button { background: #4CAF50; color: white; border: none; padding: 10px 20px; cursor: pointer; }
        button:hover { background: #45a049; }
    </style>
</head>
<body>
    <header>
        <h1>Welcome to Your Product</h1>
        <p>The best solution for your needs.</p>
    </header>
    
    <section class="hero">
        <h2>Transform Your Workflow</h2>
        <p>Discover how our tool can save you time and boost productivity.</p>
        <button onclick="alert('Sign up now!')">Get Started</button>
    </section>
    
    <section class="features">
        <div class="feature">
            <h3>Feature 1</h3>
            <p>Easy to use and reliable.</p>
        </div>
        <div class="feature">
            <h3>Feature 2</h3>
            <p>Scalable for any team size.</p>
        </div>
        <div class="feature">
            <h3>Feature 3</h3>
            <p>Secure and compliant.</p>
        </div>
    </section>
    
    <footer>
        <p>&copy; 2023 Your Company. All rights reserved.</p>
    </footer>
</body>
</html>
