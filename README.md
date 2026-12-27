# PulseWave

Aplicación web interactiva de **música online** y **visualización de ondas musicales en tiempo real** con apariencia estilo Spotify. Creada con HTML, CSS, JavaScript y Web Audio API (sin dependencias externas).

## App en vivo
- https://sampedranogt-glitch.github.io/pulsewave/

## Novedades v2
- **Música online real**:
  - **Canciones completas gratis** vía **Audius API** (tendencias, géneros y buscador en vivo con portadas reales y análisis de frecuencia CORS).
  - **Radios online 24/7** vía **Radio Browser API** (incluye estaciones verificadas precargadas y filtro por género y país, incluyendo *Guatemala*).
  - Mantiene las 6 pistas sintetizadas integradas, carga de archivos locales (`MP3`, `WAV`, `OGG`, `M4A`, `FLAC`), micrófono en vivo y stream por URL manual.
- **7 modos de visualización a 60 FPS**: *Ondas*, *Barras*, *Espejo*, *Radial*, *Osciloscopio*, *Nebulosa* y *Partículas*.
- **Ajustes avanzados de ondas**:
  - Sensibilidad, suavizado FFT, resolución FFT (`256`–`4096`), densidad/barras, grosor de línea, brillo (*glow*) y velocidad.
  - Interruptores: simetría/espejo, reflejo inferior, picos flotantes, pulso con graves, rastro suave (*trail*) y relleno de onda.
  - 6 paletas + **colores personalizados** y **5 presets de 1 clic** (*Spotify Chill*, *Bass Drop*, *Estudio Pro*, *Neón Nocturno*, *Minimalista*).
- **Ecualizador de audio real de 5 bandas** (`60 Hz`, `230 Hz`, `910 Hz`, `3.6 kHz`, `14 kHz`) con presets (*Plano*, *Bass Boost*, *Electrónica*, *Vocal*, *Rock*, *Lo-Fi*) conectado antes del analizador de ondas.
