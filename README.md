Tienda Electrónica - Demo (React + Tailwind)
============================================

Contenido:
- src/App.jsx         (componente principal con la tienda)
- src/main.jsx
- index.html
- src/index.css       (Tailwind)
- package.json
- tailwind.config.cjs
- postcss.config.cjs

Instrucciones rápidas para ejecutar localmente:
1. Asegúrate de tener Node.js (v16+) y npm instalados.
2. Descomprime el ZIP y entra en la carpeta:
   cd tienda-electronica
3. Instala dependencias:
   npm install
4. Ejecuta en modo desarrollo:
   npm run dev
5. Abre la URL que te indique Vite (normalmente http://localhost:5173).

Nota:
- El "backend" está simulado mediante localStorage. Para producción, integra un backend real y una pasarela de pagos (Stripe/PayPal).
- Contraseña admin por defecto: admin123 (sustituir en producción).
