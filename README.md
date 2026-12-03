# Portfolio Profesional — Juan Ignacio Rosales

**Soporte Técnico IT Senior | Implementación de Soluciones con IA & Automatización**

Más de **11 años de experiencia** administrando infraestructura crítica y centros de monitoreo 24/7, combinados con el desarrollo ágil de aplicaciones web, sistemas locales (*local-first*) y flujos automatizados asistidos por Inteligencia Artificial.

- **Ubicación:** San Andrés de Giles, Buenos Aires, Argentina (Disponible 100% remoto o híbrido)
- **GitHub:** [github.com/Juanirosales](https://github.com/Juanirosales)
- **Email:** juanirosales20@gmail.com
- **WhatsApp:** [+54 9 2325-415779](https://wa.me/5492325415779)

---

## Perfil Profesional

- **Soporte Técnico e Infraestructura Crítica:** Supervisión de centros de monitoreo en operación continua 24/7, mantenimiento preventivo y correctivo de estaciones y servidores, diagnóstico de hardware/software, recuperación de sistemas (Windows, Linux, WinPE, Ventoy) y periféricos comerciales (impresoras térmicas).
- **Desarrollo Web & Sistemas Local-First:** Implementación de soluciones web full-stack en producción (Next.js, Tailwind CSS, Supabase con RLS, Netlify) y herramientas internas en red local con SQLite sin dependencia de la nube.
- **Inteligencia Artificial & Automatización:** Diseño de agentes y flujos automatizados con n8n, Make, Google Gemini API, bots de Telegram e integraciones con APIs y webhooks, junto con desarrollo acelerado por IA (Antigravity CLI, Cursor).
- **Docencia en Robótica y NTICx:** Formación de estudiantes en nivel primario y secundario, preparación para certificaciones externas UTN (Arduino, C++, LEGO Mindstorms EV3, mBlock) y mantenimiento de laboratorio IT.

---

## Proyectos Incluidos

### 1. Menú Giles — Plataforma Web de Pedidos Online (En Producción)
Plataforma gastronómica y directorio comercial activo en [menugiles.com.ar](https://menugiles.com.ar) con autenticación privada por comercio, pedidos automatizados por WhatsApp, soporte de comandas térmicas (Xprinter X58) y panel administrativo instalable como PWA.

- **Stack:** Next.js, Supabase, Netlify, WhatsApp API, PWA, Xprinter X58.
- **Acceso:** [menugiles.com.ar](https://menugiles.com.ar) *(código en repositorio privado)*.

![Vista principal de Menú Giles](assets/img/menugiles.png)

### 2. Sistema de Registro y Búsqueda de Incidentes (Intranet Multi-Terminal)
Aplicación local (*local-first*) diseñada para centros de monitoreo y control operativo sin dependencia de nube externa. Permite carga concurrente desde múltiples puestos en red LAN, normalización y búsqueda rápida de dominios/eventos históricos, estadísticas y exportación CSV.

- **Stack:** SQLite (Local-first), servidor web en red local, entorno multi-terminal.
- **Nota de privacidad:** La captura incluida en este portfolio corresponde a una instancia aislada con datos ficticios de demostración; no expone información real ni bases de datos operativas.

![Vista demo del sistema local de monitoreo](assets/img/sistema-monitoreo.png)

### 3. Armería Vibra — Plataforma Comercial Minorista, Mayorista y Admin
Aplicación web full-stack que unifica catálogo minorista público (ARS), canal mayorista protegido por roles/acceso (USD) y un único panel administrativo para gestión de stock único, precios, categorías y pedidos con políticas de seguridad a nivel de fila (RLS) en Supabase.

- **Stack:** Next.js (App Router), TypeScript, Tailwind CSS, Supabase (RLS), Netlify, GitHub.
- **Acceso:** [armeriavibra.com.ar](https://armeriavibra.com.ar) *(código en repositorio privado)*.

![Vista principal de Armería Vibra](assets/img/armeria-vibra.png)

### 4. Asistente Automatizado de Agenda y Productividad (IA)
Flujos automatizados que interpretan mensajes en lenguaje natural vía bot de Telegram utilizando Google Gemini API para crear eventos, validar conflictos de horario y consultar itinerarios en Google Calendar.

- **Stack:** n8n, Make, Google Gemini API, Telegram Bot, Google Calendar.

### 5. Robótica Educativa & Certificación UTN
Diseño y acompañamiento de prototipos de automatización y seguridad escolar (*"Acceso Escolar Seguro"*) con estudiantes de nivel secundario para certificaciones externas de la UTN.

- **Stack:** Arduino Uno/Mega, C++, mBlock, LEGO Mindstorms EV3, sensores PIR y actuadores.

---

## Estructura del Proyecto

```text
portfolio/
├── index.html                    # Landing page responsive (Tailwind CSS + JS vanilla, dark/light mode, filtros y lightbox)
├── netlify.toml                  # Configuración de publicación estática y headers de seguridad en Netlify
├── README.md                     # Documentación profesional del perfil y proyectos
├── .gitignore
└── assets/
    └── img/
        ├── menugiles.png         # Captura desktop (1280×800) de menugiles.com.ar
        ├── armeria-vibra.png     # Captura desktop (1280×800) de Armería Vibra
        └── sistema-monitoreo.png # Captura desktop (1280×800) en modo demo aislado
```

---

## Visualización Local y Despliegue

El sitio es 100% estático y no requiere pasos de compilación:

```bash
# Abrir directamente en el navegador o servir localmente:
python3 -m http.server 8080
```

Para desplegar en **Netlify**, basta con conectar este repositorio (rama `main`, directorio de publicación `.`) o ejecutar `npx netlify deploy --prod --dir=.`.
