<p align="center"><b>Español</b> · <a href="README.en.md">English</a></p>

<a href="https://virtuanista.github.io/isleta/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/hero-oscuro.webp">
    <img src="docs/hero-claro.webp" width="100%" alt="Captura de Isleta jugándose en el navegador">
  </picture>
</a>

<div align="center">

# Isleta

**Construye tu rincón en el mar: un juego acogedor de construir y decorar tu propia isla, en el navegador.**

[![Jugar](https://img.shields.io/badge/Jugar-en_el_navegador-2ea44f?style=flat-square)](https://virtuanista.github.io/isleta/)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-blue?style=flat-square)](LICENSE)
![Canvas 2D](https://img.shields.io/badge/Canvas_2D-e34c26?style=flat-square&logo=html5&logoColor=white)
![Web Audio](https://img.shields.io/badge/Web_Audio-ff6f00?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black)

</div>

Llegas a una isleta casi vacía y Marea, la tortuga guardiana, te ayuda a convertirla en el rincón más bonito del mar. Construyes casas y negocios, plantas naturaleza, decoras, cambias los suelos y completas misiones para ganar monedas y atraer vecinos.

## Jugar

- **En el navegador:** entra en **[virtuanista.github.io/isleta](https://virtuanista.github.io/isleta/)**. También funciona en el móvil.
- **Sin conexión:** descarga el repositorio y abre `index.html` con doble clic. No hace falta instalar nada.

La partida se guarda sola en el almacenamiento local del navegador, y puedes tener varias islas.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/capturas/titulo.jpg" width="100%" alt="Pantalla de título"><br><sub>Pantalla de título</sub></td>
    <td width="50%" align="center"><img src="docs/capturas/partida.jpg" width="100%" alt="Primera partida"><br><sub>Primera partida</sub></td>
  </tr>
</table>

## Controles

Se juega con ratón o con el dedo; el teclado añade atajos. La misma lista está en la ayuda del juego.

| Acción | Control |
| --- | --- |
| Colocar, cobrar o inspeccionar | Clic o toque |
| Mover la cámara · pintar suelo · recoger varias monedas | Arrastrar |
| Mover la cámara | WASD o flechas · Espacio + arrastrar mientras pintas |
| Zoom | Rueda, `+` / `-` o botones de zoom · pellizcar en el móvil |
| Cancelar la herramienta | Clic derecho |
| Girar el objeto | R · botón *Girar* |
| Mano · Mover · Vender | H · M · X (también 1 · 2 · 3) |
| Pincel 1×1 / 3×3 al pintar | B |
| Recoger todas las monedas | C |
| Deshacer | Ctrl + Z |
| Modo foto | P |
| Cerrar / cancelar | Esc |

## Características

- **Más de 40 elementos** para construir, en 5 categorías: viviendas, negocios, naturaleza, decoración y suelos.
- **Herramientas** para mover, rotar, cambiar los suelos y quitar elementos.
- **Personaliza tu isla**: avatar, nombre y estilo (Primavera, Tropical u Otoño).
- **Misiones** que te guían y te dan monedas y experiencia.
- **Ciclo de día y noche**, música y efectos.

## Cómo funciona

- **Ni una imagen ni un archivo de sonido**: la isla, los edificios y los personajes se dibujan con Canvas 2D en perspectiva isométrica, y la música y los efectos se sintetizan con Web Audio.
- **Sin dependencias ni compilación**: HTML, CSS y JavaScript a pelo.

| Archivo | Contenido |
| --- | --- |
| `js/data.js` | Catálogo |
| `js/draw.js` | Dibujo |
| `js/game.js` | Motor y guardado |
| `js/ui.js` | Interfaz |
| `js/audio.js` | Sonido |
| `js/main.js` | Arranque |
| `css/style.css` | Estilos |

## Ejecutar en local

No hay nada que instalar ni compilar:

```bash
git clone https://github.com/virtuanista/isleta.git
```

y abre `isleta/index.html` en el navegador. También puedes servir la carpeta con cualquier servidor estático.

## Créditos y licencia

Código, arte y sonido originales, publicados con licencia [MIT](LICENSE). La tipografía Fredoka (SIL Open Font License) se carga desde Google Fonts.

---

<div align="center">

Hecho por [Pepe Alvar](https://github.com/virtuanista)

</div>
