<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Aryan Portfolio</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: Arial, sans-serif;
    }

    body{
      background:#0f172a;
      color:white;
    }

    header{
      background:#111827;
      padding:20px 10%;
      display:flex;
      justify-content:space-between;
      align-items:center;
    }

    header h1{
      color:#38bdf8;
    }

    nav a{
      color:white;
      text-decoration:none;
      margin-left:20px;
      transition:0.3s;
    }

    nav a:hover{
      color:#38bdf8;
    }

    .hero{
      height:90vh;
      display:flex;
      justify-content:center;
      align-items:center;
      text-align:center;
      flex-direction:column;
      padding:20px;
    }

    .hero h2{
      font-size:50px;
      margin-bottom:10px;
    }

    .hero span{
      color:#38bdf8;
    }

    .hero p{
      max-width:600px;
      margin-bottom:20px;
      line-height:1.6;
      color:#cbd5e1;
    }

    .btn{
      padding:12px 25px;
      background:#38bdf8;
      color:black;
      text-decoration:none;
      border-radius:8px;
      font-weight:bold;
      transition:0.3s;
    }

    .btn:hover{
      background:white;
    }

    section{
      padding:80px 10%;
    }

    .title{
      font-size:35px;
      margin-bottom:30px;
      color:#38bdf8;
      text-align:center;
    }

    .about p{
      text-align:center;
      max-width:700px;
      margin:auto;
      line-height:1.8;
      color:#cbd5e1;
    }

    .skills{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(150px,1fr));
      gap:20px;
      margin-top:40px;
    }

    .skill-box{
      background:#1e293b;
      padding:25px;
      text-align:center;
      border-radius:12px;
      transition:0.3s;
    }

    .skill-box:hover{
      transform:translateY(-5px);
      background:#334155;
    }

    footer{
      text-align:center;
      padding:20px;
      background:#111827;
      color:#94a3b8;
    }
  </style>
</head>

<body>

  <header>
    <h1>Aryan</h1>

    <nav>
      <a href="#">Home</a>
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero">
    <h2>Hello, I'm <span>Aryan</span></h2>

    <p>
      I am a beginner web developer and creator.
      I love coding, designing websites, and learning new technology.
    </p>

    <a href="#" class="btn">Hire Me</a>
  </section>

  <section id="about" class="about">
    <h2 class="title">About Me</h2>

    <p>
      I am passionate about HTML, CSS, JavaScript, and app development.
      My goal is to create amazing websites and apps with modern design.
    </p>
  </section>

  <section id="skills">
    <h2 class="title">My Skills</h2>

    <div class="skills">
      <div class="skill-box">HTML</div>
      <div class="skill-box">CSS</div>
      <div class="skill-box">JavaScript</div>
      <div class="skill-box">Python</div>
    </div>
  </section>

  <section id="contact">
    <h2 class="title">Contact</h2>

    <div class="about">
      <p>Email: yourmail@gmail.com</p>
      <p>Instagram: @yourusername</p>
    </div>
  </section>

  <footer>
    © 2026 Aryan Portfolio | All Rights Reserved
  </footer>

</body>
</html>
