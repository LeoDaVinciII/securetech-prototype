<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Security & Automation Services – Prototype</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-50 text-gray-800">

  <!-- Header -->
  <header class="bg-white shadow sticky top-0 z-50">
    <div class="max-w-7xl mx-auto px-4 py-4 flex justify-between items-center">
      <h1 class="text-xl font-bold text-blue-600">SecureTech</h1>
      <nav class="hidden md:flex space-x-6 font-medium">
        <a href="#services" class="hover:text-blue-600">Services</a>
        <a href="#about" class="hover:text-blue-600">About</a>
        <a href="#contact" class="hover:text-blue-600">Contact</a>
        <a href="#dashboard" class="hover:text-blue-600">Dashboard</a>
      </nav>
      <button class="md:hidden px-3 py-2 border rounded">Menu</button>
    </div>
  </header>

  <!-- Hero -->
  <section class="bg-blue-600 text-white py-20">
    <div class="max-w-7xl mx-auto px-4 text-center">
      <h2 class="text-3xl md:text-5xl font-bold mb-4">Security & Automation Solutions</h2>
      <p class="mb-6">CCTV • Gate Motors • Electric Fences • Intercoms • Garage Doors</p>
      <button class="bg-white text-blue-600 px-6 py-3 rounded font-semibold">Request a Quote</button>
    </div>
  </section>

  <!-- Services -->
  <section id="services" class="py-16">
    <div class="max-w-7xl mx-auto px-4">
      <h3 class="text-2xl font-bold text-center mb-10">Our Services</h3>
      <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <div class="bg-white p-6 rounded shadow">CCTV Installation & Repair</div>
        <div class="bg-white p-6 rounded shadow">Electric Fence Systems</div>
        <div class="bg-white p-6 rounded shadow">Gate Motors</div>
        <div class="bg-white p-6 rounded shadow">Garage Doors & Motors</div>
        <div class="bg-white p-6 rounded shadow">Intercom Systems</div>
        <div class="bg-white p-6 rounded shadow">Welding & Minor Fabrication</div>
      </div>
    </div>
  </section>

  <!-- About -->
  <section id="about" class="bg-gray-100 py-16">
    <div class="max-w-5xl mx-auto px-4 text-center">
      <h3 class="text-2xl font-bold mb-4">Why Choose Us</h3>
      <p>Professional technicians, fast response, and reliable installations for homes and businesses.</p>
    </div>
  </section>

  <!-- Dashboard Preview -->
  <section id="dashboard" class="py-16">
    <div class="max-w-7xl mx-auto px-4">
      <h3 class="text-2xl font-bold mb-6 text-center">Backend Dashboard Preview</h3>
      <div class="grid md:grid-cols-3 gap-6">
        <div class="bg-white p-6 rounded shadow">
          <h4 class="font-semibold">Admin</h4>
          <p>Manage jobs, users, and quotes</p>
        </div>
        <div class="bg-white p-6 rounded shadow">
          <h4 class="font-semibold">Technician</h4>
          <p>View assigned jobs & update status</p>
        </div>
        <div class="bg-white p-6 rounded shadow">
          <h4 class="font-semibold">Customer</h4>
          <p>Track job progress & invoices</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="bg-blue-600 text-white py-16">
    <div class="max-w-4xl mx-auto px-4 text-center">
      <h3 class="text-2xl font-bold mb-4">Get in Touch</h3>
      <form class="grid gap-4">
        <input type="text" placeholder="Name" class="p-3 rounded text-black" />
        <input type="email" placeholder="Email" class="p-3 rounded text-black" />
        <textarea placeholder="Service needed" class="p-3 rounded text-black"></textarea>
        <button class="bg-white text-blue-600 px-6 py-3 rounded font-semibold">Send</button>
      </form>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-gray-900 text-gray-300 py-6 text-center">
    <p>© 2025 SecureTech Services – Prototype Template</p>
  </footer>

</body>
</html>
