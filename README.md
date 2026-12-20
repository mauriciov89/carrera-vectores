# Carrera de vectores — versión independiente

Juego de carrera de vectores en papel cuadriculado. Una pantalla principal (laptop o TV) muestra la pista y cada jugador mueve desde su celular. **No hace falta ninguna cuenta**: escanean el QR, escriben su nombre y listo.

Todo el juego está en un solo archivo: `index.html`.

## Cómo funciona la conexión

- La pantalla principal crea una sala con un código de 4 letras y un QR.
- Cada celular se conecta **directo** a la pantalla principal con [PeerJS](https://peerjs.com) (WebRTC). PeerJS usa un servidor público y gratuito solo para presentar a los dispositivos; los movimientos viajan directo entre ellos.
- La pantalla principal lleva la partida, así que debe quedarse abierta.
- **Funciona mejor si todos están en la misma red Wi-Fi.** Con datos móviles suele funcionar, pero algunas redes de celular bloquean las conexiones directas; si un celular no logra entrar, pásalo al Wi-Fi.

## Publicarlo (gratis)

El QR apunta a la dirección donde esté publicada la página, así que necesitas subirla a internet. Dos opciones:

### Opción A: GitHub Pages

1. Crea una cuenta en <https://github.com> si no tienes.
2. Crea un repositorio nuevo, público, por ejemplo `carrera-vectores`.
3. En el repositorio pulsa **Add file → Upload files** y sube `index.html`.
4. Ve a **Settings → Pages**. En *Branch* elige `main` y la carpeta `/ (root)`, y pulsa **Save**.
5. En uno o dos minutos la página queda en `https://TU-USUARIO.github.io/carrera-vectores/`.

### Opción B: Netlify

1. Entra a <https://app.netlify.com/drop>.
2. Arrastra la carpeta que contiene `index.html`.
3. Netlify te da una dirección; crea una cuenta gratuita para que no caduque.

## Jugar

1. En la laptop o TV abre la página y, en **Jugar con celulares**, pulsa **Crear sala**.
2. Cada jugador escanea el QR con la cámara del celular, escribe su nombre y pulsa **Unirse**.
3. En la pantalla principal elige la pista, si quieres agrega computadoras, y pulsa **Empezar partida en línea**.
4. En su turno, cada celular muestra los 9 movimientos posibles.

Si un celular se desconecta en su turno, la pantalla principal puede mover por él tocando la pista. Si alguien recarga la página, vuelve a su lugar en la partida.

## Probarlo sin publicar

Puedes abrir `index.html` directamente en el navegador para jugar en un solo dispositivo. El modo con celulares necesita que la página esté publicada, porque el QR tiene que llevar a una dirección de internet.
