<!DOCTYPE html>
<html>

<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Portafolio de David Jasso</title>
    <link rel="stylesheet" href="./style/main_stilos.css">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet"
        integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB" crossorigin="anonymous">
</head>

<body style="background-color:#121212">

    <section class="presentacion">
        <h1 class="titulo_presentacion">
            Hola, mi nombre es David Jasso
        </h1>
        <h2 class="subtitulo_presentacion">
            Ing. Sistemas computacionales
        </h2>
    </section>

    <section class="text-presentacion">
        <img class="img_escudo_ipn" src="./imagenes/escudos/ipn.jpg" alt="Foto de David Jasso">
        <img class="img_escudo_esime" src="./imagenes/escudos/esime.jpg" alt="Foto de David Jasso">
        <p class="descripcion_presentacion">
            Soy egresado de la carrera de Ingenieria en Sistemas Computacionales en la ESIME Culhuacan del Instituto
            Politecnico Nacional.
        </p>
        
        <p class="descripcion_presentacion">
            Me gusta programar en varios lenguajes, entre ellos Python, JavaScript y C++.
        </p>
        <p class="descripcion_presentacion">
            Tengo experiencia en desarrollo web y aplicaciones de escritorio. En mi tiempo libre, disfruto aprender
            nuevas tecnologias y trabajar en proyectos personales.
        </p>
    </section>

    <div class="container text-center">
        <div class="row">
            <div class="col">
                <section class="herramientas">
                    <h3>Herramientas y Tecnologias</h3>
                    <ul>
                        <li><img class="img_herramientas" src="./imagenes/imagenes herramientas/jupyter.png"
                                alt="Jupyter"><br>Jupyter</li>
                        <li><img class="img_herramientas" src="./imagenes/imagenes herramientas/anacnada.png"
                                alt="Anaconda"><br>Anaconda</li>
                        <li><img class="img_herramientas" src="./imagenes/imagenes herramientas/github.png"
                                alt="Git Hub"><br>Git Hub</li>
                        <li><img class="img_herramientas" src="./imagenes/imagenes herramientas/visual studio code.jpg"
                                alt="Studio Code"><br>Visual Studio Code</li>
                        <li><img class="img_herramientas" src="./imagenes/imagenes herramientas/visual studi.png"
                                alt="Visual Studio"><br>Visual Studio</li>
                        <li><img class="img_herramientas" src="./imagenes/imagenes herramientas/IPC.png"
                                alt="Informatica Power Center"><br>Informatica Power Center</li>
                        <li><img class="img_herramientas" src="./imagenes/imagenes herramientas/matlab.jpg"
                                alt="MatLab"><br>MatLab</li>
                        <li><img class="img_herramientas" src="./imagenes/imagenes herramientas/autocad.png"
                                alt="AutoCad"><br>AutoCad</li>
                        <li><img class="img_herramientas" src="./imagenes/imagenes herramientas/office.png"
                                alt="Office"><br>Office</li>
                        <li><img class="img_herramientas" src="./imagenes/imagenes herramientas/controlm.png"
                                alt="Control-M"><br>Control-M</li>
                    </ul>
                </section>
            </div>
            <div class="col-6">
                <section class="herramientas">
                    <h3>Lenguajes de Programacion</h3>
                    <ul>
                        <li><img class="img_lenguaje" src="./imagenes/img lenguajes/python.jpg" alt="Python"><br>Python
                        </li>
                        <li><img class="img_lenguaje" src="./imagenes/img lenguajes/JAVASCRIPT.png"
                                alt="JavaScript"><br>JavaScript</li>
                        <li><img class="img_lenguaje" src="./imagenes/img lenguajes/htmlcss.png"
                                alt="HTML/CSS"><br>HTML/CSS</li>
                        <li><img class="img_lenguaje" src="./imagenes/img lenguajes/git.png" alt="Git"><br>Git</li>
                        <li><img class="img_lenguaje" src="./imagenes/img lenguajes/sql.jpg" alt="SQL"><br>SQL</li>
                        <li><img class="img_lenguaje" src="./imagenes/img lenguajes/c++.png" alt="C++"><br>C++</li>
                    </ul>
                </section>
            </div>
            <div class="col">
                <section class="apreniendo">
                    <h3>Actualmente Aprendiendo</h3>
                    <ul>
                        <li><img class="img_aprendiendo" src="imagenes/aprendiendo/images.png"><br>c#</li>
                        <li><img class="img_aprendiendo" src="imagenes/aprendiendo/net.png"><br>.NET</li>
                        <li><img class="img_aprendiendo" src="imagenes/aprendiendo/front.png"><br>Front-end</li>
                    </ul>
                </section>
            </div>
        </div>
        <div class="row">
            <div class="col">
                <section class ="otras_herramientas">  
                <h3>Otras herramientas</h3>
                <div class="otras_herramientas">
                    <ul>
                        <li>Jira</li>
                        <li>Gemini</li>
                        <li>Google Colab</li>
                        <li>Copilot</li>
                    </ul>
                </div>
                </section>
            </div>
        </div>
        <div class="col">
            <section class="certificaciones">
                <h3>Certificaciones o cursos tomados</h3>
                <ul>
                    <li><a href="./certificaciones/Udemy.html" target="_blank">Certificaciones de diferentes plataformas
                            y UDEMY</a></li>
                    <li><a href="./certificaciones/linkeding.html" target="_blank">LinkedIn y Sololearn</a></li>
                </ul>
            </section>
        </div>
    </div>
    </div>

    
</body>
<script>
  setInterval(() => {
    fetch(window.location.href)
      .then(response => response.text())
      .then(html => {
        document.documentElement.innerHTML = html;
      })
      .catch(error => console.error('Error:', error));
  }, 20000); // cada 10 segundos
</script>
<footer>
    <section class="contacto">
        <h3>Redes Sociales</h3>
        <a href="https://www.linkedin.com/in/david-jasso-retana-a696aa29a"  target="_blank">
            <img class="sociallinklk" src="./imagenes/pie de pagina/LinkedIn-simbolo.png" alt="LinkedIn">
        </a>
        <a href="https://github.com/jasso00/pagina_web" target="_blank">
            <img class="sociallinkgit" src="./imagenes/pie de pagina/github-icon-filled-256.png" alt="GitHub">
        </a>
    </section>
</footer>

</html>
