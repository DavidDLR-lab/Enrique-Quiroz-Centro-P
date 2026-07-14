# Centro Velasteguí — sitio web

Sitio web estático del Centro Velasteguí, un centro de psicopatología y atención psicológica de orientación psicoanalítica que abrirá en la Pérez Guerrero y Versalles, Quito.

## Estructura

| Archivo | Página |
|---|---|
| `index.html` | Inicio |
| `modelo.html` | Cómo trabajamos (admisión, coadmisión, derivación, supervisión) |
| `areas.html` | Áreas de atención |
| `empresas.html` | Servicios para empresas, escuelas y municipios |
| `equipo.html` | Equipo |
| `contacto.html` | Contacto y solicitud de cita |
| `assets/style.css` | Hoja de estilos única |

HTML semántico, sin frameworks, sin dependencias externas salvo Google Fonts. Mobile-first, breakpoints en 768px y 1024px. Contraste AA verificado.

## Sistema de marca

Tokens definidos en `:root` de `assets/style.css`.

| Token | Hex | Uso |
|---|---|---|
| `--azul-profundo` | `#1E3A5C` | Color principal |
| `--azul-sereno` | `#4A7397` | Enlaces y hover |
| `--azul-bruma` | `#C7D5E0` | Fondos suaves |
| `--salvia` | `#8FA99B` | Acento único |
| `--arena` | `#E5DCCF` | Bordes y tarjetas |
| `--hueso` | `#F7F5F1` | Fondo por defecto |
| `--grafito` | `#22282E` | Texto de lectura |
| `--niebla` | `#6B7680` | Texto secundario |
| `--ambar` | `#C08A3E` | Solo alertas |

Tipografía: Lora (titulares) e Inter (cuerpo).

**Regla dura:** no se usa rojo ni ningún color de alarma. Parte de la consulta llega por ideación suicida y crisis; el color no debe activar al paciente antes de que se siente.

## Pendientes antes de publicar

- Teléfono, WhatsApp, correo y horarios (marcados con `<!-- PLACEHOLDER -->`).
- Conectar el formulario de contacto a un backend.
- Sustituir el logo temporal (Ψ) por la versión definitiva.
- Confirmar la razón social y el RUC.

Estado: borrador v0.1.
