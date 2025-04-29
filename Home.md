
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Blog de Fotografía</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    /* Estilos personalizados */
    .hidden { display: none; }
    .fade-in { opacity: 0; transition: opacity 1s; }
    .fade-in.visible { opacity: 1; }
    .zoom { transition: transform 0.3s; }
    .zoom:hover { transform: scale(1.1); }
    .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.8); z-index: 1000; overflow-y: auto; }
    .modal-content { background: white; padding: 20px; max-width: 800px; margin: 50px auto; border-radius: 8px; }
    .typing { display: inline-block; white-space: nowrap; overflow: hidden; border-right: 3px solid; }
    .dark-mode { background: #1a202c; color: #e2e8f0; }
    .dark-mode .bg-white { background: #2d3748; }
    .dark-mode .text-gray-800 { color: #e2e8f0; }
    .truncate { display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden; }
  </style>
</head>
<body class="bg-gray-100 font-sans">
  <!-- Barra de Navegación -->
  <nav id="navbar" class="bg-white shadow p-4 sticky top-0 z-50">
    <div class="container mx-auto flex justify-between items-center">
      <a href="#" class="text-2xl font-bold text-gray-800">Blog de Fotografía</a>
      <div class="md:hidden">
        <button id="menu-toggle" class="text-gray-800">☰</button>
      </div>
      <ul id="nav-links" class="hidden md:flex space-x-6">
        <li><a href="#home" class="text-gray-600 hover:text-gray-800 smooth-scroll">Inicio</a></li>
        <li><a href="#posts" class="text-gray-600 hover:text-gray-800 smooth-scroll">Publicaciones</a></li>
        <li><a href="#contact" class="text-gray-600 hover:text-gray-800 smooth-scroll">Contacto</a></li>
      </ul>
      <button id="dark-mode-toggle" class="text-gray-800">🌙</button>
    </div>
  </nav>

  <!-- Sección Principal -->
  <section id="home" class="h-screen bg-cover bg-center flex items-center" style="background-image: url('https://source.unsplash.com/random/1920x1080?photography')">
    <div class="container mx-auto text-center text-white">
      <h1 class="text-5xl font-bold mb-4">Explora el Arte de la Fotografía</h1>
      <p id="hero-text" class="text-xl typing">Consejos, Viajes y Reseñas</p>
    </div>
  </section>

  <!-- Sección de Publicaciones -->
  <section id="posts" class="py-16 bg-white">
    <div class="container mx-auto">
      <h2 class="text-3xl font-bold text-center mb-8">Últimas Publicaciones</h2>
      <div class="flex justify-center mb-6">
        <button class="filter-btn px-4 py-2 bg-gray-200 mx-2 rounded" data-filter="all">Todas</button>
        <button class="filter-btn px-4 py-2 bg-gray-200 mx-2 rounded" data-filter="travel">Viajes</button>
        <button class="filter-btn px-4 py-2 bg-gray-200 mx-2 rounded" data-filter="tips">Consejos</button>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <article class="post travel bg-gray-50 p-4 rounded shadow fade-in">
          <img src="https://source.unsplash.com/random/400x300?travel" alt="Viajes" class="w-full rounded zoom">
          <h3 class="text-xl font-bold mt-4 post-title cursor-pointer">Fotografiando la Patagonia</h3>
          <p class="text-gray-600 post-date"></p>
          <p class="mt-2 truncate">Descubre cómo capturar los paisajes épicos de la Patagonia con tu cámara. Consejos sobre lentes, exposición y más...</p>
          <button class="read-more text-blue-600 mt-2">Leer más</button>
        </article>
        <article class="post tips bg-gray-50 p-4 rounded shadow fade-in">
          <img src="https://source.unsplash.com/random/400x300?camera" alt="Consejos" class="w-full rounded zoom">
          <h3 class="text-xl font-bold mt-4 post-title cursor-pointer">5 Consejos para Principiantes</h3>
          <p class="text-gray-600 post-date"></p>
          <p class="mt-2 truncate">Aprende los fundamentos de la fotografía, desde la composición hasta el uso del modo manual...</p>
          <button class="read-more text-blue-600 mt-2">Leer más</button>
        </article>
        <article class="post travel bg-gray-50 p-4 rounded shadow fade-in">
          <img src="https://source.unsplash.com/random/400x300?landscape" alt="Viajes" class="w-full rounded zoom">
          <h3 class="text-xl font-bold mt-4 post-title cursor-pointer">Atardeceres en Santorini</h3>
          <p class="text-gray-600 post-date"></p>
          <p class="mt-2 truncate">Cómo capturar los icónicos atardeceres de Santorini con técnicas de larga exposición...</p>
          <button class="read-more text-blue-600 mt-2">Leer más</button>
        </article>
      </div>
    </div>
  </section>

  <!-- Sección de Contacto -->
  <section id="contact" class="py-16 bg-gray-100">
    <div class="container mx-auto">
      <h2 class="text-3xl font-bold text-center mb-8">Contáctanos</h2>
      <div class="max-w-lg mx-auto">
        <div id="form-message" class="hidden mb-4 p-4 bg-green-100 text-green-800 rounded"></div>
        <div>
          <div class="mb-4">
            <label for="name" class="block text-gray-700">Nombre</label>
            <input type="text" id="name" class="w-full p-2 border rounded">
          </div>
          <div class="mb-4">
            <label for="email" class="block text-gray-700">Correo</label>
            <input type="email" id="email" class="w-full p-2 border rounded">
          </div>
          <div class="mb-4">
            <label for="comment" class="block text-gray-700">Comentario</label>
            <textarea id="comment" class="w-full p-2 border rounded" rows="4"></textarea>
          </div>
          <button id="submit-form" class="w-full bg-blue-600 text-white p-2 rounded hover:bg-blue-700">Enviar</button>
        </div>
      </div>
    </div>
  </section>

  <!-- Pie de Página -->
  <footer class="bg-white py-4">
    <div class="container mx-auto text-center">
      <p>© <span id="year"></span> Blog de Fotografía. Todos los derechos reservados.</p>
    </div>
  </footer>

  <!-- Botón Subir Arriba -->
  <button id="scroll-top" class="fixed bottom-4 right-4 bg-blue-600 text-white p-3 rounded-full hidden">↑</button>

  <!-- Modal para Publicaciones -->
  <div id="post-modal" class="modal flex items-center justify-center">
    <div class="modal-content relative">
      <span id="close-modal" class="absolute top-2 right-2 text-gray-800 text-2xl cursor-pointer">×</span>
      <h3 id="modal-title" class="text-2xl font-bold mb-4"></h3>
      <img id="modal-image" src="" alt="Post Image" class="w-full rounded mb-4">
      <p id="modal-content" class="text-gray-600"></p>
    </div>
  </div>

  <script>
    // 1. Navegación Suave
    document.querySelectorAll('.smooth-scroll').forEach(anchor => {
      anchor.addEventListener('click', function(e) {
        e.preventDefault();
        document.querySelector(this.getAttribute('href')).scrollIntoView({ behavior: 'smooth' });
      });
    });

    // 2. Menú Hamburguesa
    const menuToggle = document.getElementById('menu-toggle');
    const navLinks = document.getElementById('nav-links');
    menuToggle.addEventListener('click', () => {
      navLinks.classList.toggle('hidden');
    });

    // 3. Botón Subir Arriba
    const scrollTop = document.getElementById('scroll-top');
    window.addEventListener('scroll', () => {
      if (window.scrollY > 300) {
        scrollTop.classList.remove('hidden');
      } else {
        scrollTop.classList.add('hidden');
      }
    });
    scrollTop.addEventListener('click', () => {
      window.scrollTo({ top: 0, behavior: 'smooth' });
    });

    // 4. Animación de Texto Hero
    const heroText = document.getElementById('hero-text');
    const text = heroText.textContent;
    heroText.textContent = '';
    let i = 0;
    function type() {
      if (i < text.length) {
        heroText.textContent += text.charAt(i);
        i++;
        setTimeout(type, 100);
      } else {
        heroText.style.borderRight = 'none';
      }
    }
    setTimeout(type, 500);

    // 5. Desvanecimiento al Desplazar
    const fadeIns = document.querySelectorAll('.fade-in');
    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
        }
      });
    }, { threshold: 0.1 });
    fadeIns.forEach(item => observer.observe(item));

    // 6. Zoom en Imágenes (Manejado vía CSS)

    // 7. Filtro de Categorías
    const filterButtons = document.querySelectorAll('.filter-btn');
    const posts = document.querySelectorAll('.post');
    filterButtons.forEach(button => {
      button.addEventListener('click', () => {
        const filter = button.dataset.filter;
        posts.forEach(post => {
          if (filter === 'all' || post.classList.contains(filter)) {
            post.style.display = 'block';
          } else {
            post.style.display = 'none';
          }
        });
      });
    });

    // 8. Leer Más Toggle
    const readMoreButtons = document.querySelectorAll('.read-more');
    readMoreButtons.forEach(button => {
      button.addEventListener('click', () => {
        const content = button.previousElementSibling;
        content.classList.toggle('truncate');
        button.textContent = content.classList.contains('truncate') ? 'Leer más' : 'Leer menos';
      });
    });

    // 9. Modal para Publicaciones
    const modal = document.getElementById('post-modal');
    const modalTitle = document.getElementById('modal-title');
    const modalImage = document.getElementById('modal-image');
    const modalContent = document.getElementById('modal-content');
    document.querySelectorAll('.post-title').forEach(title => {
      title.addEventListener('click', () => {
        const post = title.closest('.post');
        modalTitle.textContent = title.textContent;
        modalImage.src = post.querySelector('img').src;
        modalContent.textContent = post.querySelector('p:not(.post-date)').textContent;
        modal.style.display = 'flex';
      });
    });

    // 10. Cerrar Modal
    document.getElementById('close-modal').addEventListener('click', () => {
      modal.style.display = 'none';
    });
    modal.addEventListener('click', (e) => {
      if (e.target === modal) {
        modal.style.display = 'none';
      }
    });

    // 11. Validación de Formulario
    const form = document.getElementById('submit-form');
    const formMessage = document.getElementById('form-message');
    form.addEventListener('click', (e) => {
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const email = document.getElementById('email').value.trim();
      const comment = document.getElementById('comment').value.trim();
      if (name === '' || email === '' || comment === '') {
        formMessage.textContent = 'Por favor, completa todos los campos.';
        formMessage.classList.remove('hidden', 'bg-green-100', 'text-green-800');
        formMessage.classList.add('bg-red-100', 'text-red-800');
      } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
        formMessage.textContent = 'Por favor, ingresa un correo válido.';
        formMessage.classList.remove('hidden', 'bg-green-100', 'text-green-800');
        formMessage.classList.add('bg-red-100', 'text-red-800');
      } else {
        // 12. Animación de Mensaje de Éxito
        formMessage.textContent = '¡Comentario enviado con éxito!';
        formMessage.classList.remove('hidden', 'bg-red-100', 'text-red-800');
        formMessage.classList.add('bg-green-100', 'text-green-800');
        document.getElementById('name').value = '';
        document.getElementById('email').value = '';
        document.getElementById('comment').value = '';
        formMessage.style.opacity = '0';
        formMessage.style.transition = 'opacity 1s';
        setTimeout(() => { formMessage.style.opacity = '1'; }, 100);
      }
    });

    // 13. Fecha Dinámica en Publicaciones
    const dateElements = document.querySelectorAll('.post-date');
    const today = new Date().toLocaleDateString('es-ES', { year: 'numeric', month: 'long', day: 'numeric' });
    dateElements.forEach(date => {
      date.textContent = `Publicado el ${today}`;
    });

    // 14. Barra de Navegación Fija (Manejado vía CSS)

    // 15. Modo Oscuro
    const darkModeToggle = document.getElementById('dark-mode-toggle');
    const body = document.body;
    if (localStorage.getItem('darkMode') === 'enabled') {
      body.classList.add('dark-mode');
      darkModeToggle.textContent = '☀️';
    }
    darkModeToggle.addEventListener('click', () => {
      body.classList.toggle('dark-mode');
      if (body.classList.contains('dark-mode')) {
        localStorage.setItem('darkMode', 'enabled');
        darkModeToggle.textContent = '☀️';
      } else {
        localStorage.setItem('darkMode', 'disabled');
        darkModeToggle.textContent = '🌙';
      }
    });
  </script>
</body>
</html>