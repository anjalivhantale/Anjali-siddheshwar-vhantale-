<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Milk Products</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background-color: #f5f5f5;
        }

        header {
            background-color: #2e86c1;
            color: white;
            padding: 20px;
            text-align: center;
        }

        nav {
            background-color: #1b4f72;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white;
            margin: 15px;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            text-decoration: underline;
        }

        .container {
            padding: 20px;
        }

        .products {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
        }

        .card {
            background-color: white;
            width: 200px;
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
            text-align: center;
        }

        .card img {
            width: 100%;
            height: 120px;
        }

        footer {
            background-color: #1b4f72;
            color: white;
            text-align: center;
            padding: 10px;
            margin-top: 20px;
        }
    </style>
</head>

<body>

<header>
    <h1>Fresh Milk Products</h1>
    <p>Pure • Healthy • Fresh</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">Products</a>
    <a href="#">About</a>
    <a href="#">Contact</a>
</nav>

<div class="container">
    <h2>Our Products</h2>

    <div class="products">
        <div class="card">
            <img src="https://via.placeholder.com/150" alt="Milk">
            <h3>Milk</h3>
            <p>Fresh cow milk</p>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150" alt="Butter">
            <h3>Butter</h3>
            <p>Pure dairy butter</p>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150" alt="Cheese">
            <h3>Cheese</h3>
            <p>Delicious cheese</p>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/150" alt="Curd">
            <h3>Curd</h3>
            <p>Healthy curd</p>
        </div>
    </div>
</div>

<footer>
    <p>© 2026 Milk Products Website</p>
</footer>

</body>
</html>
