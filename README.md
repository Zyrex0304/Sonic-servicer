<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sonic Service</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #fff;
      color: #000;
    }

    header {
      background: #000;
      color: #fff;
      padding: 20px;
      text-align: center;
    }

    nav {
      background: #111;
      display: flex;
      justify-content: center;
      padding: 10px 0;
    }

    nav a {
      color: #fff;
      text-decoration: none;
      margin: 0 20px;
      font-weight: bold;
    }

    nav a:hover {
      color: #ccc;
    }

    section {
      padding: 40px 20px;
      max-width: 1000px;
      margin: auto;
    }

    .produkte {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .produkt {
      border: 1px solid #000;
      padding: 20px;
      text-align: center;
    }

    footer {
      background: #000;
      color: #fff;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
    }

    @media (max-width: 600px) {
      nav {
        flex-direction: column;
      }
      nav a {
        margin: 10px 0;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>Sonic Service</h1>
    <p>Ihr Partner für professionelle Online-Produkte</p>
  </header>

  <nav>
    <a href="#produkte">Produkte</a>
    <a href="#kontakt">Kontakt</a>
  </nav>

  <section id="produkte">
    <h2>Unsere Produkte</h2>
    <div class="produkte">
      <div class="produkt">
        <h3>Produkt 1</h3>
        <p>Beschreibung von Produkt 1.</p>
      </div>
      <div class="produkt">
        <h3>Produkt 2</h3>
        <p>Beschreibung von Produkt 2.</p>
      </div>
      <div class="produkt">
        <h3>Produkt 3</h3>
        <p>Beschreibung von Produkt 3.</p>
      </div>
    </div>
  </section>

  <section id="kontakt">
    <h2>Kontakt</h2>
    <p>Sie erreichen uns per E-Mail unter <strong>info@sonicservice.de</strong></p>
    <p>Oder nutzen Sie unser Kontaktformular (kommt bald!).</p>
  </section>

  <footer>
    <p>&copy; 2025 Sonic Service – Alle Rechte vorbehalten</p>
  </footer>

</body>
</html>
