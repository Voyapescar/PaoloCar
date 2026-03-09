<h1 align="center">Paolo Rent a Car</h1>

<p align="center">
Modern Vehicle Rental Platform • Fleet Management • Online Booking
</p>

<div align="center">

<img src="https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react&logoColor=white"/>
<img src="https://img.shields.io/badge/Vite-7.x-646CFF?style=flat-square&logo=vite&logoColor=white"/>
<img src="https://img.shields.io/badge/TailwindCSS-3.4-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white"/>
<img src="https://img.shields.io/badge/Supabase-Backend-3ECF8E?style=flat-square&logo=supabase&logoColor=white"/>
<img src="https://img.shields.io/badge/Vercel-Deploy-000000?style=flat-square&logo=vercel&logoColor=white"/>
<img src="https://img.shields.io/badge/Cloudflare-DNS-F38020?style=flat-square&logo=cloudflare&logoColor=white"/>
<img src="https://img.shields.io/badge/Resend-Email-000000?style=flat-square"/>
<img src="https://img.shields.io/badge/Zoho-Mail-E42527?style=flat-square&logo=zoho&logoColor=white"/>

<br><br>

<a href="https://paolocar.cl"><strong>paolocar.cl</strong></a>

</div>

<br>

<div align="center">
<a href="#espanol">Español</a> • <a href="#english">English</a>
</div>

<hr>

<h2 align="center">Platform Preview</h2>

<div align="center">

<!-- Reemplaza estos links por screenshots reales -->

<img width="1415" height="952" alt="image" src="https://github.com/user-attachments/assets/d49852e7-db6b-40d5-b203-c6cd7d30faca" />


<br><br>

<img width="1346" height="945" alt="image" src="https://github.com/user-attachments/assets/95ad125b-be8a-4d80-bb8f-97b387152ed6" />


</div>

<hr>

<h2 id="espanol">Español</h2>

<h3>Descripción</h3>

<p>
<strong>Paolo Rent a Car</strong> es una plataforma full-stack para la gestión de flotas de vehículos y reservas online.
</p>

<p>
El sistema digitaliza el proceso completo de arriendo, permitiendo a los usuarios visualizar vehículos disponibles, enviar solicitudes de reserva y recibir confirmaciones automáticas por correo electrónico.
</p>

<p>
La plataforma incluye un panel administrativo que permite gestionar vehículos, imágenes y configuraciones del sitio sin necesidad de modificar el código.
</p>

<hr>

<h3>Características principales</h3>

<h4>Gestión de flota</h4>

<ul>
<li>CRUD completo de vehículos</li>
<li>Gestión de imágenes mediante Supabase Storage</li>
<li>Control de disponibilidad</li>
<li>Actualización dinámica del contenido</li>
</ul>

<h4>Sistema de reservas</h4>

<ul>
<li>Formulario de reserva validado</li>
<li>Selección de fechas mediante datepicker</li>
<li>Validación de datos en frontend y backend</li>
<li>Notificación automática al administrador</li>
</ul>

<h4>Notificaciones</h4>

<ul>
<li>Emails transaccionales mediante Resend</li>
<li>Recepción en Zoho Mail</li>
<li>Confirmación automática al cliente</li>
</ul>

<hr>

<h3>Arquitectura</h3>

<ul>
<li><strong>Frontend:</strong> React 19 + Vite</li>
<li><strong>UI:</strong> Tailwind CSS</li>
<li><strong>Animaciones:</strong> Framer Motion</li>
<li><strong>Routing:</strong> React Router DOM</li>
<li><strong>Backend:</strong> Supabase (PostgreSQL)</li>
<li><strong>Functions:</strong> Supabase Edge Functions (Deno)</li>
<li><strong>Storage:</strong> Supabase Storage</li>
<li><strong>Email:</strong> Resend</li>
<li><strong>Correo corporativo:</strong> Zoho Mail</li>
<li><strong>Hosting:</strong> Vercel</li>
<li><strong>DNS:</strong> Cloudflare</li>
</ul>

<hr>

<h3>Panel de administración</h3>

<ul>
<li>URL: <code>/admin</code></li>
<li>Autenticación mediante password</li>
<li>Sesión almacenada en <code>sessionStorage</code></li>
<li>Gestión de vehículos</li>
<li>Edición de configuraciones del sitio</li>
<li>Gestión de imágenes</li>
</ul>

<hr>

<h3>Flujo de envío de email</h3>

<ol>
<li>Usuario envía formulario en el sitio</li>
<li>Frontend valida y sanitiza datos</li>
<li>Solicitud POST hacia Edge Function</li>
<li>Edge Function aplica validaciones y rate limit</li>
<li>Llamada a API de Resend</li>
<li>Email entregado a Zoho Mail</li>
</ol>

<hr>

<h3>Seguridad</h3>

<ul>
<li>Validación y sanitización de inputs</li>
<li>Rate limiting en frontend</li>
<li>Rate limiting en Edge Functions</li>
<li>Validación de email, fecha y hora</li>
<li>Límite de payload</li>
<li>Secrets almacenados en variables de entorno</li>
</ul>

<hr>

<h3>Instalación</h3>

<h4>Clonar repositorio</h4>

<pre><code>
git clone https://github.com/Voyapescar/Paolo-car
cd Paolo-car
npm install
</code></pre>

<h4>Variables de entorno</h4>

<pre><code>
VITE_SUPABASE_URL=your_url
VITE_SUPABASE_ANON_KEY=your_key
VITE_ADMIN_PASSWORD=your_admin_password
</code></pre>

<h4>Ejecutar proyecto</h4>

<pre><code>
npm run dev
</code></pre>

<hr>

<h2 id="english">English</h2>

<h3>Overview</h3>

<p>
<strong>Paolo Rent a Car</strong> is a modern full-stack platform for vehicle rental management and online booking.
</p>

<p>
The system combines a React frontend with Supabase backend infrastructure and automated transactional email delivery.
</p>

<p>
Administrators can dynamically manage vehicles, images and site configuration without modifying the codebase.
</p>

<hr>

<h3>Tech Stack</h3>

<ul>
<li>React 19</li>
<li>Vite</li>
<li>Tailwind CSS</li>
<li>Framer Motion</li>
<li>React Router DOM</li>
<li>Supabase (PostgreSQL + Storage + Edge Functions)</li>
<li>Resend (Email Delivery)</li>
<li>Zoho Mail</li>
<li>Vercel Hosting</li>
<li>Cloudflare DNS</li>
</ul>

<hr>

<h3>License</h3>

<p>MIT License</p>

<hr>

<h3>Author</h3>

<p>
Cristóbal Valencia<br>
Software Developer
</p>
