# Rosa de partículas (dedicatoria web)

Abre `index.html` con la extensión **Live Server** de VS Code (clic derecho > Open with Live Server).

Qué editar (todo en `index.html`, bloque `CONFIGURA AQUÍ`, cerca del final):
- Clave: `dia` y `mes`
- Nombre / texto / firma: `para`, `mensaje`, `firma`
- Música: copia tu archivo (ej. `musica.mp3`) a esta carpeta y escribe `musica:"musica.mp3"`
- Color del tallo y las hojas: `colorFollaje:"#1faa4b"`. Color de la flor: `colorFlor:"#ff4fa0"`
- Textos de la pantalla de entrada ("Hay algo para ti"): busca `<div id="gate">` en `index.html`

No edites `rosa-datos.js` ni la carpeta `libs`.

Opciones de vista (bloque CONFIGURA AQUÍ de `index.html`):
- `anguloInicial`: 0 = de frente al abrir
- `giroAutomatico`, `esperaGiro`, `velocidadGiro`: giro solo (o desactivado)
- `soplarAlTocar`: false = tocar la rosa no la altera
- Botón "Frente" o doble toque: vuelve a la vista frontal
- `petalosCaen`, `cantidadPetalos`: pétalos que caen alrededor de la rosa
- `chispasAlTocar`: chispas que siguen el dedo o el mouse (no alteran la rosa)
