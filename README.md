<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Meu Site — Empresa Exemplo</title>
  <meta name="description" content="Site completo de exemplo: serviços, portfólio e contato." />
  <!-- Tailwind Play CDN (rápido pra protótipo) -->
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    /* Pequenas customizações */
    :root{--accent:#06b6d4}
    .gradient-hero{background:linear-gradient(120deg, rgba(6,182,212,0.08), rgba(79,70,229,0.05));}
  </style>
</head>
<body class="antialiased text-slate-800 bg-white">
  <!-- NAVBAR -->
  <header class="bg-white/60 backdrop-blur sticky top-0 z-40 border-b">
    <div class="max-w-6xl mx-auto flex items-center justify-between p-4">
      <a href="#home" class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-sky-400 to-indigo-600 flex items-center justify-center text-white font-bold">ME</div>
        <div>
          <div class="font-semibold">Meu Site</div>
          <div class="text-xs text-slate-500">Soluções digitais</div>
        </div>
      </a>

      <nav class="hidden md:flex gap-6 items-center text-sm">
        <a href="#about" class="hover:text-sky-600">Sobre</a>
        <a href="#services" class="hover:text-sky-600">Serviços</a>
        <a href="#portfolio" class="hover:text-sky-600">Portfólio</a>
        <a href="#pricing" class="hover:text-sky-600">Preços</a>
        <a href="#contact" class="text-white bg-sky-600 px-4 py-2 rounded-lg shadow hover:opacity-95">Contato</a>
      </nav>

      <!-- Mobile menu button -->
      <button id="menuBtn" class="md:hidden p-2 rounded-lg ring-1 ring-slate-200">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/></svg>
      </button>
    </div>

    <!-- Mobile menu -->
    <div id="mobileMenu" class="md:hidden hidden border-t">
      <div class="flex flex-col p-4 gap-2">
        <a href="#about" class="py-2">Sobre</a>
        <a href="#services" class="py-2">Serviços</a>
        <a href="#portfolio" class="py-2">Portfólio</a>
        <a href="#pricing" class="py-2">Preços</a>
        <a href="#contact" class="py-2 text-white bg-sky-600 px-4 py-2 rounded-lg text-center">Contato</a>
      </div>
    </div>
  </header>

  <!-- HERO -->
  <main id="home" class="gradient-hero">
    <section class="max-w-6xl mx-auto px-6 py-20 flex flex-col md:flex-row items-center gap-12">
      <div class="flex-1">
        <h1 class="text-4xl md:text-5xl font-extrabold leading-tight">Criamos produtos digitais que encantam e vendem</h1>
        <p class="mt-4 text-slate-600 max-w-xl">Sites, lojas online, aplicações e design com foco em resultados. Entregamos rápido, com código limpo e suporte contínuo.</p>

        <div class="mt-6 flex gap-4">
          <a href="#contact" class="inline-block bg-sky-600 text-white px-5 py-3 rounded-lg shadow">Solicitar orçamento</a>
          <a href="#portfolio" class="inline-block px-5 py-3 rounded-lg ring-1 ring-slate-200">Ver portfólio</a>
        </div>

        <ul class="mt-8 grid grid-cols-2 gap-4 text-sm text-slate-500">
          <li>✅ Entregas em HTML/CSS/JS, React ou Wordpress</li>
          <li>✅ SEO básico e otimização de performance</li>
          <li>✅ Integração com pagamentos e formulários</li>
          <li>✅ Hospedagem e deploy (opcional)</li>
        </ul>
      </div>

      <div class="flex-1">
        <div class="w-full rounded-2xl p-6 ring-1 ring-slate-100 bg-white shadow">
          <!-- Mockup card -->
          <img alt="mockup" src="https://via.placeholder.com/720x420.png?text=Seu+site+/+portf%C3%B3lio" class="w-full rounded-lg mb-4"/>
          <div class="text-sm text-slate-500">Exemplo de layout responsivo — adaptável para desktop e mobile.</div>
        </div>
      </div>
    </section>

    <!-- ABOUT -->
    <section id="about" class="max-w-6xl mx-auto px-6 py-16">
      <div class="grid md:grid-cols-2 gap-8 items-center">
        <div>
          <h2 class="text-2xl font-bold">Quem somos</h2>
          <p class="mt-4 text-slate-600">Somos uma equipe de designers e desenvolvedores focados em transformar ideias em produtos digitais. Trabalhamos com startups, PMEs e profissionais liberais.</p>
          <ul class="mt-4 space-y-2 text-slate-500">
            <li>• Design centrado no usuário (UX/UI)</li>
            <li>• Desenvolvimento moderno (React / Next.js / HTML/CSS)</li>
            <li>• Otimização para conversão e SEO</li>
          </ul>
        </div>
        <div>
          <div class="grid grid-cols-2 gap-4">
            <div class="p-4 rounded-lg ring-1 ring-slate-100">
              <div class="font-semibold">+5 anos</div>
              <div class="text-sm text-slate-500">de experiência</div>
            </div>
            <div class="p-4 rounded-lg ring-1 ring-slate-100">
              <div class="font-semibold">120+</div>
              <div class="text-sm text-slate-500">projetos entregues</div>
            </div>
            <div class="p-4 rounded-lg ring-1 ring-slate-100">
              <div class="font-semibold">99%</div>
              <div class="text-sm text-slate-500">satisfação</div>
            </div>
            <div class="p-4 rounded-lg ring-1 ring-slate-100">
              <div class="font-semibold">Suporte</div>
              <div class="text-sm text-slate-500">2 meses grátis</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- SERVICES -->
    <section id="services" class="max-w-6xl mx-auto px-6 py-12">
      <h3 class="text-xl font-bold">Serviços</h3>
      <div class="mt-6 grid md:grid-cols-3 gap-6">
        <article class="p-6 rounded-xl ring-1 ring-slate-100">
          <h4 class="font-semibold">Sites institucionais</h4>
          <p class="mt-2 text-sm text-slate-500">Layouts estáticos e dinâmicos com CMS opcional.</p>
        </article>
        <article class="p-6 rounded-xl ring-1 ring-slate-100">
          <h4 class="font-semibold">Lojas online</h4>
          <p class="mt-2 text-sm text-slate-500">Integração com gateways de pagamento, carrinho e gestão de produtos.</p>
        </article>
        <article class="p-6 rounded-xl ring-1 ring-slate-100">
          <h4 class="font-semibold">Aplicações web</h4>
          <p class="mt-2 text-sm text-slate-500">Sistemas sob medida, dashboards e automações.</p>
        </article>
      </div>
    </section>

    <!-- PORTFOLIO -->
    <section id="portfolio" class="max-w-6xl mx-auto px-6 py-12">
      <h3 class="text-xl font-bold">Portfólio</h3>
      <div class="mt-6 grid md:grid-cols-3 gap-6">
        <!-- Repetir cards de projeto -->
        <div class="group relative rounded-lg overflow-hidden">
          <img src="https://via.placeholder.com/600x360.png?text=Projeto+1" alt="Projeto 1" class="w-full h-44 object-cover"/>
          <div class="p-4 bg-white">
            <div class="font-semibold">Projeto 1</div>
            <div class="text-sm text-slate-500">Site institucional para empresa X.</div>
          </div>
        </div>
        <div class="group relative rounded-lg overflow-hidden">
          <img src="https://via.placeholder.com/600x360.png?text=Projeto+2" alt="Projeto 2" class="w-full h-44 object-cover"/>
          <div class="p-4 bg-white">
            <div class="font-semibold">Projeto 2</div>
            <div class="text-sm text-slate-500">E-commerce de produtos artesanais.</div>
          </div>
        </div>
        <div class="group relative rounded-lg overflow-hidden">
          <img src="https://via.placeholder.com/600x360.png?text=Projeto+3" alt="Projeto 3" class="w-full h-44 object-cover"/>
          <div class="p-4 bg-white">
            <div class="font-semibold">Projeto 3</div>
            <div class="text-sm text-slate-500">Dashboard interno para gestão de vendas.</div>
          </div>
        </div>
      </div>
    </section>

    <!-- PRICING -->
    <section id="pricing" class="max-w-6xl mx-auto px-6 py-12">
      <h3 class="text-xl font-bold">Planos</h3>
      <div class="mt-6 grid md:grid-cols-3 gap-6">
        <div class="p-6 rounded-xl ring-1 ring-slate-100 text-center">
          <div class="font-bold text-2xl">Starter</div>
          <div class="mt-2 text-slate-600">Rápido e econômico</div>
          <div class="mt-4 font-semibold">R$ 999</div>
          <ul class="mt-4 text-sm text-slate-500 space-y-2">
            <li>• Site até 5 páginas</li>
            <li>• Layout responsivo</li>
            <li>• SEO básico</li>
          </ul>
          <div class="mt-6"><a href="#contact" class="inline-block px-4 py-2 bg-sky-600 text-white rounded-lg">Contratar</a></div>
        </div>

        <div class="p-6 rounded-xl ring-1 ring-slate-100 text-center">
          <div class="font-bold text-2xl">Business</div>
          <div class="mt-2 text-slate-600">O mais popular</div>
          <div class="mt-4 font-semibold">R$ 2.999</div>
          <ul class="mt-4 text-sm text-slate-500 space-y-2">
            <li>• Loja com até 50 produtos</li>
            <li>• Integração de pagamento</li>
            <li>• 1 mês de suporte</li>
          </ul>
          <div class="mt-6"><a href="#contact" class="inline-block px-4 py-2 bg-sky-600 text-white rounded-lg">Contratar</a></div>
        </div>

        <div class="p-6 rounded-xl ring-1 ring-slate-100 text-center">
          <div class="font-bold text-2xl">Premium</div>
          <div class="mt-2 text-slate-600">Solução completa</div>
          <div class="mt-4 font-semibold">R$ 6.999</div>
          <ul class="mt-4 text-sm text-slate-500 space-y-2">
            <li>• Projeto sob medida</li>
            <li>• Integrações avançadas</li>
            <li>• Suporte 3 meses</li>
          </ul>
          <div class="mt-6"><a href="#contact" class="inline-block px-4 py-2 bg-sky-600 text-white rounded-lg">Contratar</a></div>
        </div>
      </div>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="max-w-6xl mx-auto px-6 py-16">
      <h3 class="text-xl font-bold">Fale conosco</h3>
      <div class="mt-6 grid md:grid-cols-2 gap-8">
        <form id="contactForm" class="space-y-4" action="mailto:seuemail@exemplo.com" method="post" enctype="text/plain">
          <div>
            <label class="text-sm">Nome</label>
            <input name="Nome" required class="w-full mt-1 px-4 py-3 ring-1 ring-slate-100 rounded-lg" />
          </div>
          <div>
            <label class="text-sm">E-mail</label>
            <input name="Email" type="email" required class="w-full mt-1 px-4 py-3 ring-1 ring-slate-100 rounded-lg" />
          </div>
          <div>
            <label class="text-sm">Mensagem</label>
            <textarea name="Mensagem" required rows="5" class="w-full mt-1 px-4 py-3 ring-1 ring-slate-100 rounded-lg"></textarea>
          </div>
          <div>
            <button type="submit" class="bg-sky-600 text-white px-5 py-3 rounded-lg">Enviar mensagem</button>
          </div>
        </form>

        <div class="p-6 rounded-xl ring-1 ring-slate-100">
          <h4 class="font-semibold">Informações</h4>
          <p class="mt-2 text-sm text-slate-500">Email: <a href="mailto:seuemail@exemplo.com" class="text-sky-600">seuemail@exemplo.com</a></p>
          <p class="mt-2 text-sm text-slate-500">Telefone: <a href="tel:+5511999999999" class="text-sky-600">(11) 99999-9999</a></p>
          <div class="mt-4">
            <p class="text-sm text-slate-500">Endereço (opcional)</p>
            <p class="text-sm text-slate-500">Rua Exemplo, 123 — São Paulo, SP</p>
          </div>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="border-t">
      <div class="max-w-6xl mx-auto px-6 py-8 flex flex-col md:flex-row items-center justify-between gap-4 text-sm text-slate-500">
        <div>© <span id="year"></span> Meu Site — Todos os direitos reservados.</div>
        <div class="flex gap-4">
          <a href="#" aria-label="Twitter">Twitter</a>
          <a href="#" aria-label="LinkedIn">LinkedIn</a>
          <a href="#" aria-label="Instagram">Instagram</a>
        </div>
      </div>
    </footer>
  </main>

  <script>
    // Year
    document.getElementById('year').textContent = new Date().getFullYear();

    // Mobile menu toggle
    const menuBtn = document.getElementById('menuBtn');
    const mobileMenu = document.getElementById('mobileMenu');
    menuBtn.addEventListener('click', ()=> mobileMenu.classList.toggle('hidden'));

    // Simple form validation (client-side) - enhance as needed
    const form = document.getElementById('contactForm');
    form.addEventListener('submit', function(e){
      // For better workflow, you can integrate with Formspree, Netlify forms or back-end.
      // Here we keep default mailto behavior as fallback. Show friendly message.
      alert('Obrigado! Sua mensagem será aberta no seu cliente de email (ou enviada por mailto).');
    });
  </script>
</body>
</html>
