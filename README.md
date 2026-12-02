# JOIKAWA

Página de Joikawa, tatuador. Es una página estática en GitHub Pages: no necesita servidor ni suscripción. Entra en inglés y tiene un botón EN / ES para verla en español.

## Qué hay en este repositorio

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La página completa: diseño, portafolio, flash, flashbook, merch, reservas, idiomas y el panel. |
| `data/site.json` | Tatuajes, flashes, flashbook, merch y ajustes. Lo actualiza el panel. |
| `img/` | Fotos nuevas que se suben desde el panel y las fotos de portada. |
| `t1.jpg` … `t20.jpg`, `f1.jpg` … `f11.jpg` | Las fotos originales. Siguen en uso: no las borres a mano. |
| `og.jpg` | La imagen que aparece al compartir el enlace por WhatsApp o Instagram. |
| `favicon.svg`, `apple-touch-icon.png` | Los íconos de la pestaña y del celular. |

No hace falta editar estos archivos: todo se maneja desde el panel.

## Abrir el panel

Entra a la dirección de la página y agrega `#panel` al final:

```
https://negociodigitall.github.io/Joikawa/#panel
```

También está el enlace **Studio panel** al final de la página.

## Conectar un celular o computadora (una sola vez por dispositivo)

1. Entra a <https://github.com/settings/personal-access-tokens/new> con la cuenta dueña del repositorio.
2. **Token name:** `Panel Joikawa`. **Expiration:** la fecha más lejana que deje elegir.
3. **Repository access:** *Only select repositories* y marca `Joikawa`.
4. **Permissions → Contents:** *Read and write*. Si ves un botón *Add permissions*, tócalo y elige *Contents*.
5. Toca **Generate token** y copia la clave (empieza con `github_pat_`).
6. En el panel, pega la clave y toca **Conectar**.

La clave queda guardada solo en ese navegador. Si se pierde un celular, borra la clave en GitHub (en la misma página de claves) y crea otra.

## Qué se puede hacer desde el panel

- **Tatuajes:** subir foto, nombre, zona del cuerpo y estilos. Los estilos crean los filtros del portafolio solos.
- **Flashes:** foto, nombre, precio, tamaño y estado (Disponible, Apartado o Tatuado). El estado se cambia con un toque desde la lista.
- **Flashbook:** los dibujos originales en blanco y negro. Puedes subir hasta 12 fotos a la vez; cada una se vuelve un dibujo con su código (FB-01, FB-02…). El nombre es opcional.
- **Merch:** hasta 4 fotos, precio, tallas y estado (Disponible, Agotado o Próximamente). Sin tallas para espejos u otros productos.
- **Ajustes:** WhatsApp, Instagram, correo, fotos de portada, foto de *Sobre mí* y todos los textos en inglés y en español (portada, agenda, cinta, *Sobre mí*, estadísticas, explicación del flashbook y descripción de merch).

Las flechas ↑ ↓ cambian el orden en la página. Lo nuevo aparece primero. Los cambios se ven en la página en 1 o 2 minutos, y cada cambio queda en el historial de GitHub por si hay que recuperar algo.
