# Otea — Tu observatorio del entorno

*Observar a distancia, descubrir qué ocurre alrededor.*

Otea reúne en una sola web lo que pasa a tu alrededor: el tiempo, los avisos oficiales, los trenes y las carreteras, los
terremotos, los incendios, los ríos y mucho más. Se centra en **España y Europa** y se instala en **tu propio equipo**,
así que tus lugares y tu historial se quedan contigo.

Aquí tienes la explicación del proyecto y lo necesario para instalarlo con Docker. El código fuente no está en este repositorio.

![Vista general de Otea con el tiempo y lo que ocurre cerca](capturas/panel.jpg)

## Qué puedes ver

| Tema | Qué incluye |
|---|---|
| **Tiempo** | Previsión comparando varios modelos, radar de lluvia, satélite, calidad del aire, polen, nieve y mar |
| **Historial** | El clima de tus lugares desde 1940, comparación entre años y récords |
| **Transporte** | Trenes de Renfe y FGC con sus retrasos, incidencias de carretera, cámaras de tráfico y aviones |
| **Alertas** | Avisos meteorológicos oficiales, terremotos, incendios, inundaciones y apagones, con la distancia a tus lugares |
| **Entorno** | Ríos y embalses, actividad solar, satélites, sol y luna |
| **Mapa** | Todo lo anterior en un mapa 2D o en un globo 3D |

## El mapa, capa a capa

Con un clic eliges qué información quieres ver sobre el mapa. Pulsa una imagen para ampliarla.

<table>
<tr><td width="50%"><a href="capturas/tiempo.jpg"><img src="capturas/tiempo.jpg" alt="Tiempo: Nubes, radar de lluvia, rayos, viento y avisos"></a><br><b>Tiempo</b><br>Nubes, radar de lluvia, rayos, viento y avisos</td><td width="50%"><a href="capturas/riesgos.jpg"><img src="capturas/riesgos.jpg" alt="Riesgos: Terremotos, incendios y avisos oficiales"></a><br><b>Riesgos</b><br>Terremotos, incendios y avisos oficiales</td></tr>
<tr><td width="50%"><a href="capturas/trenes.jpg"><img src="capturas/trenes.jpg" alt="Trenes: Trenes de Renfe en vivo, según su retraso"></a><br><b>Trenes</b><br>Trenes de Renfe en vivo, según su retraso</td><td width="50%"><a href="capturas/aviacion.jpg"><img src="capturas/aviacion.jpg" alt="Aviación: Aviones en vuelo y aeropuertos"></a><br><b>Aviación</b><br>Aviones en vuelo y aeropuertos</td></tr>
<tr><td width="50%"><a href="capturas/mar.jpg"><img src="capturas/mar.jpg" alt="Mar: Temperatura del agua, oleaje y boyas"></a><br><b>Mar</b><br>Temperatura del agua, oleaje y boyas</td><td width="50%"><a href="capturas/radio.jpg"><img src="capturas/radio.jpg" alt="Radio: Emisores de FM y nodos MeshCore"></a><br><b>Radio</b><br>Emisores de FM y nodos MeshCore</td></tr>
<tr><td width="50%"><a href="capturas/ciudad.jpg"><img src="capturas/ciudad.jpg" alt="Ciudad: Bicis compartidas y Cercanías"></a><br><b>Ciudad</b><br>Bicis compartidas y Cercanías</td><td width="50%"><a href="capturas/globo.jpg"><img src="capturas/globo.jpg" alt="Globo 3D: El mismo mapa en tres dimensiones"></a><br><b>Globo 3D</b><br>El mismo mapa en tres dimensiones</td></tr>
</table>

## Centros de transporte y alertas

**Transporte:** trenes, retrasos, incidencias y aviones en una sola pantalla.

![Centro de transporte](capturas/transporte.jpg)

**Alertas:** avisos vigentes, terremotos, incendios y cortes de carretera.

![Centro de alertas](capturas/alertas.jpg)

*Capturas de Otea 1.1.1 con datos reales del 28 de diciembre de 2026.*

## Cómo funciona

1. Otea consulta por ti fuentes públicas: servicios meteorológicos, organismos oficiales y proyectos de datos abiertos.
2. Guarda lo recibido en tu equipo, y así va creando tu propio historial.
3. Tú lo ves todo desde el navegador, en el ordenador o en el móvil.

Funciona sin registrarse en ningún servicio. Algunas fuentes, como las estaciones de AEMET, piden una clave gratuita
que puedes añadir después.

<a id="instalar"></a>

## Instalar

Necesitas un equipo con [Docker](https://docs.docker.com/get-started/get-docker/), con procesador Intel/AMD (amd64) o ARM de 64 bits (arm64).

1. Descarga [`docker-compose.yml`](docker-compose.yml) en una carpeta y, desde ella, ejecuta:

   ```bash
   docker compose up -d
   ```

   Si usas un gestor de contenedores, pega en él el contenido de ese fichero.
2. Abre `http://IP-DE-TU-EQUIPO:8321` y **crea tu contraseña**. Hazlo nada más instalar: por seguridad solo se puede
   durante los primeros 30 minutos. Si se pasan, reinicia el contenedor.
3. Busca tu ciudad y guárdala. El historial desde 1940 tarda unos minutos en descargarse.

**Actualizar:**

```bash
docker compose pull
docker compose up -d
```

## Ajustes

Todos son opcionales. Los de las tres primeras filas se ponen en un fichero `.env` junto a `docker-compose.yml`; los demás, en su apartado `environment`.

| Ajuste | Por defecto | Para qué |
|---|---|---|
| `OTEA_PORT` | 8321 | Puerto de la web |
| `OTEA_PASSWORD` | vacío | Contraseña inicial (10 caracteres o más), si no quieres crearla en la web |
| `PUID`, `PGID`, `TZ` | 1000, 1000, `Europe/Madrid` | Dueño de los datos y zona horaria |
| `DT_SECRET_AEMET_API_KEY` | vacío | Clave gratuita de AEMET OpenData |
| `DT_DISABLED_PLUGINS` | `["modelos"]` | Fuentes apagadas. Con `[]` activas también los mapas detallados de los modelos: unos 500 MB por descarga |

Tus datos están en dos volúmenes: `otea_data` (historial y copias diarias) y `otea_config` (claves y complementos).

**¿Has olvidado la contraseña?** Cámbiala con `docker exec -it -u 1000:1000 otea otea user set-password`.

**No abras Otea directamente a internet.** Úsala en tu red, por VPN o detrás de un proxy con HTTPS.

## Verlo sin instalar nada

| Edición web | Qué muestra |
|---|---|
| [Otea Tiempo](https://jjstudio-dev.github.io/Otea-tiempo/) | Previsión, aire, nieve, mar y satélite de 54 ciudades |
| [Otea Transporte](https://jjstudio-dev.github.io/Otea-transporte/) | Trenes, carreteras, cámaras y alertas que afectan al viaje |

Se actualizan aproximadamente cada 30 minutos. La versión instalable añade tus propios lugares, tu historial y el resto de temas.

## Ten en cuenta

Otea es un proyecto personal e informativo. Los datos pueden llegar tarde o faltar: ante una emergencia, sigue siempre a
los servicios oficiales y llama al **112**.

## Licencia

Otea se distribuye bajo [PolyForm Noncommercial 1.0.0](LICENSE.md): uso personal, educativo, de investigación y sin ánimo de
lucro. Los datos son para uso **personal y no comercial**, y cada fuente mantiene su atribución, visible en la web.
Avisos de terceros en [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
