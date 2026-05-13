from flask import Flask, render_template_string

app = Flask(__name__)

html_code = '''
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern Landing Page</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: #f5f7ff;
            color: #222;
        }

        header {
            width: 100%;
            background: white;
            padding: 20px 50px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
            position: fixed;
            top: 0;
            z-index: 1000;
        }

        .logo {
            font-size: 28px;
            font-weight: bold;
            color: #2563eb;
        }

        nav a {
            margin-left: 25px;
            text-decoration: none;
            color: #333;
            font-weight: 500;
            transition: 0.3s;
        }

        nav a:hover {
            color: #2563eb;
        }

        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 120px 80px;
            gap: 50px;
        }

        .hero-text {
            flex: 1;
        }

        .hero-text h1 {
            font-size: 60px;
            margin-bottom: 20px;
            line-height: 1.2;
        }

        .hero-text p {
            font-size: 18px;
            color: #555;
            margin-bottom: 30px;
            line-height: 1.7;
        }

        .btn {
            padding: 15px 35px;
            background: #2563eb;
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 16px;
            cursor: pointer;
            transition: 0.3s;
        }

        .btn:hover {
            background: #1e4fd1;
        }

        .hero-image {
            flex: 1;
        }

        .hero-image img {
            width: 100%;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .features {
            padding: 100px 80px;
            background: white;
            text-align: center;
        }

        .features h2 {
            font-size: 40px;
            margin-bottom: 20px;
        }

        .feature-boxes {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }

        .feature {
            background: #f8faff;
            padding: 40px 25px;
            border-radius: 20px;
            transition: 0.3s;
        }

        .feature:hover {
            transform: translateY(-10px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.08);
        }

        .feature h3 {
            margin-bottom: 15px;
            color: #2563eb;
        }

        .cta {
            background: linear-gradient(135deg, #2563eb, #7c3aed);
            color: white;
            text-align: center;
            padding: 100px 20px;
        }

        .cta h2 {
            font-size: 48px;
            margin-bottom: 20px;
        }

        footer {
            background: #111827;
            color: #aaa;
            text-align: center;
            padding: 30px;
        }

        @media(max-width: 900px) {
            .hero {
                flex-direction: column;
                text-align: center;
                padding: 150px 30px 80px;
            }

            .hero-text h1 {
                font-size: 42px;
            }

            header {
                padding: 20px;
            }

            nav {
                display: none;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">BrandName</div>

        <nav>
            <a href="#home">Home</a>
            <a href="#features">Features</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <section class="hero" id="home">
        <div class="hero-text">
            <h1>Create Stunning Websites Easily</h1>

            <p>
                Build your online presence with a modern and responsive
                landing page design using Python Flask.
            </p>

            <button class="btn">Get Started</button>
        </div>

        <div class="hero-image">
            <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?q=80&w=1200&auto=format&fit=crop" alt="Website Image">
        </div>
    </section>

    <section class="features" id="features">
        <h2>Our Features</h2>

        <div class="feature-boxes">
            <div class="feature">
                <h3>Modern Design</h3>
                <p>Beautiful UI design for your business website.</p>
            </div>

            <div class="feature">
                <h3>Responsive Layout</h3>
                <p>Works perfectly on mobile, tablet, and desktop.</p>
            </div>

            <div class="feature">
                <h3>Fast Performance</h3>
                <p>Optimized and lightweight website experience.</p>
            </div>
        </div>
    </section>

    <section class="cta">
        <h2>Ready To Grow Your Brand?</h2>
        <br>
        <button class="btn">Contact Us</button>
    </section>

    <footer id="contact">
        <p>© 2026 BrandName. All Rights Reserved.</p>
    </footer>

</body>
</html>
'''

@app.route('/')
def home():
    return render_template_string(html_code)

if __name__ == '__main__':
    app.run(debug=True)
