# Historia del jazz

Timeline interactivo de *Historia del jazz*, de Ted Gioia: del ragtime y Nueva Orleans al bebop, el free y la fusión. Con las influencias entre géneros y escenas, y los discos y canciones que cita, con portada y vídeo.

Es una de las webs de [libros](https://volteret4.github.io/libros/).

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/jazz/)

## Instalación

Es una web estática, sin dependencias ni compilación.

```bash
git clone --depth 1 https://github.com/volteret4/jazz.git && cd jazz
```

```bash
python3 -m http.server 8000
```

Se abre en <http://localhost:8000>. También funciona con doble clic en `index.html`, pero así YouTube no deja reproducir los vídeos dentro de la página.

## Uso

**Versión pública:** <https://volteret4.github.io/jazz/>. La copia local se usa igual.

- **Timeline**: los géneros o escenas en el tiempo. El desplegable de menciones añade una fila por artista citado.
- **Mapa de influencias**: qué viene de qué.
- **Capítulos**: el contenido del libro, capítulo a capítulo.
- **Portadas**: rejilla con todos los discos; al pulsar uno sale su ficha, con el artista, los enlaces y los vídeos.

★ marca los discos clave.
