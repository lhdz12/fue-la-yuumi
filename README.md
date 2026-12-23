# ¿Fue la Yuumi? 🐱

Análisis de datos + League of Legends, para responder con estadística las preguntas que normalmente se resuelven a gritos en el chat.

Aquí están las notebooks detrás de los videos de TikTok [@fuelayuumi](https://www.tiktok.com/@fuelayuumi). El video es el chiste; esto es el fundamento, para quien dude de mí.

## Los casos

| Notebook | Pregunta | Veredicto |
|---|---|---|
| [culpa_70_30](culpa_70_30.ipynb) | Cuando perdemos, ¿el 70 % de la culpa es del equipo y el 30 % mía, la ADC? | **Se rechaza el 70/30.** Mi parte es del 18.2 % (IC 95 %: 13.7 a 22.6) en 41 derrotas. |
| [signos_de_pregunta](signos_de_pregunta.ipynb) | ¿Quién manda más "?", mi support o yo? | **Yo.** 256 contra 0 en 42 partidas juntos: 5.4 por cada 30 minutos (IC 95 %: 4.3 a 6.6). |

### ¿De quién es la culpa? (70/30)

"Culpa" significa aquí qué parte de la desventaja del equipo frente a sus rivales directos corresponde a la ADC. La definición completa y las limitaciones están en la notebook.

### ¿Quién manda más "?"

Comparo mis pings de "?" con los de Mastblue, mi support (siempre Yuumi), en las partidas de reclutamiento que jugamos juntos en 2026.

- **Mastblue no registra ni un solo ping**, de ningún tipo, en las 42 partidas. Los datos no dicen por qué.
- **No se detecta que mande más "?" cuando perdemos:** 5.8 por cada 30 minutos en derrotas y 4.8 en victorias (p = 0.41).
- **Mi récord:** 20 "?" en una derrota de 51 minutos con Miss Fortune.

Un "?" también puede ser un aviso legítimo de que falta un rival. Esto mide quién manda más, no quién es más tóxico.

## ¿No me crees?

Puedes leer cada notebook aquí mismo, en GitHub, con sus resultados y gráficas. Para correrla:

1. Descarga el repo e instala las dependencias (yo uso Python 3.11):

   ```
   git clone https://github.com/lhdz12/fue-la-yuumi.git
   cd fue-la-yuumi
   pip install -r requirements.txt
   ```

2. Consigue una clave gratuita en el [portal de desarrolladores de Riot](https://developer.riotgames.com/) y guárdala en un archivo `.env` en la carpeta del repo:

   ```
   RIOT_API_KEY=tu-clave
   ```

3. Empieza por `culpa_70_30.ipynb`, que descarga las partidas. En la sección A.1, pon la cuenta en `YO` y cambia `YA_GRABE` a `True`. Para revisar mis números, usa `xLamirie#LAN`; también puedes poner la tuya.

4. Ejecútala completa. La primera vez tarda unos minutos.

5. Ya con las partidas descargadas, ejecuta `signos_de_pregunta.ipynb`. No necesita la clave y ya trae puestas las cuentas; si usas la tuya, cambia `YO`, `DUO` y `PREDICCION`.

Los números pueden cambiar un poco si la cuenta ha jugado más partidas desde que se publicó. Los análisis solo cuentan partidas de reclutamiento como ADC en LAN, NA, BR o LAS.

Los datos crudos no están en el repo porque incluyen información de otros jugadores.

¿Encontraste un error? Abre un [issue](https://github.com/lhdz12/fue-la-yuumi/issues). Se aceptan reclamos con evidencia.

---

fue-la-yuumi isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
