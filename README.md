# World Cup Score Widget para OBS

Widget gratis y local para mostrar resultados del Mundial 2026 en OBS como Browser Source.

## Uso rápido

1. En OBS, agrega `+` -> `Browser`.
2. Activa `Local file`.
3. Selecciona `index.html`.
4. Usa tamaño recomendado `430 x 120` para esquina de stream.

La API usada es `https://worldcup26.ir/get/games`, del proyecto open source:
https://github.com/rezarahiminia/worldcup2026

## Parámetros útiles

Puedes agregar parámetros al final de la ruta/URL.

Mostrar partido exacto:

```text
index.html?match=79
```

Mostrar partido de un equipo:

```text
index.html?team=Argentina
```

Elegir modo:

```text
index.html?mode=live
index.html?mode=next
index.html?mode=latest
```

El modo por defecto es el formato chico para stream, con banderas y goleadores en líneas separadas.

Volver al formato ancho anterior:

```text
index.html?full=1
```

Modo compacto:

```text
index.html?compact=1
```

Ocultar goleadores:

```text
index.html?scorers=0
```

Cambiar frecuencia de actualización, mínimo 15 segundos:

```text
index.html?interval=30
```

Modo manual si la API falla o quieres controlar tú:

```text
index.html?home=Argentina&away=Brasil&hs=1&as=0&status=LIVE&stage=Final
```

## Notas

- El fondo es transparente para stream.
- El widget elige en este orden por defecto: partido en vivo, próximo partido, último finalizado.
- La API permite CORS (`Access-Control-Allow-Origin: *`) y cachea por 30 segundos.
