# ¿Fue la Yuumi? 🐱

Análisis de datos + League of Legends, para responder con estadística las preguntas que normalmente se resuelven a gritos en el chat.

Aquí están las notebooks detrás de los videos de TikTok [@fuelayuumi](https://www.tiktok.com/@fuelayuumi). El video es el chiste; esto es el fundamento, para quien dude de mí.

## Los casos

| Notebook | Pregunta | Veredicto |
|---|---|---|
| [culpa_70_30](culpa_70_30.ipynb) | Cuando perdemos, ¿el 70 % de la culpa es del equipo y el 30 % mía, la ADC? | **Se rechaza el 70/30.** Mi parte es del 18.2 % (IC 95 %: 13.7 a 22.6) en 41 derrotas. |
| [signos_de_pregunta](signos_de_pregunta.ipynb) | ¿Quién manda más "?", mi support o yo? | **Yo.** 256 contra 0 en 42 partidas juntos: 5.4 por cada 30 minutos (IC 95 %: 4.3 a 6.6). |
| [mapa_muertes](mapa_muertes.ipynb) | ¿En qué parte del mapa me muero siempre? | **En mi propio lado del carril de abajo.** Ahí ocurre el 35.7 % de mis 454 muertes (IC 95 %: 31.2 a 40.2). |

### ¿De quién es la culpa? (70/30)

"Culpa" significa aquí qué parte de la desventaja del equipo frente a sus rivales directos corresponde a la ADC. La definición completa y las limitaciones están en la notebook.

### ¿Quién manda más "?"

Comparo mis pings de "?" con los de Mastblue, mi support (siempre Yuumi), en las partidas de reclutamiento que jugamos juntos en 2026.

- **Mastblue no registra ni un solo ping**, de ningún tipo, en las 42 partidas. Los datos no dicen por qué.
- **No se detecta que mande más "?" cuando perdemos:** 5.8 por cada 30 minutos en derrotas y 4.8 en victorias (p = 0.41).
- **Mi récord:** 20 "?" en una derrota de 51 minutos con Miss Fortune.

Un "?" también puede ser un aviso legítimo de que falta un rival. Esto mide quién manda más, no quién es más tóxico.

### ¿Dónde me muero siempre?

Ubico en el mapa mis 454 muertes en 81 partidas como ADC, divididas en diez zonas que se fijaron antes de ver el resultado.

- **Fallé mi predicción:** aposté por el lado rival del carril de abajo, que quedó en segundo lugar con 18.3 %.
- **También es donde paso más tiempo:** 36.9 % de la partida, así que muero ahí más o menos lo que toca. Donde muero más de la cuenta es en mi propia jungla (1.8 veces lo que corresponde al tiempo que paso ahí) y en el lado rival del carril (1.4 veces).
- **Al ADC rival le pasa menos:** solo el 25.4 % de sus muertes ocurre en su lado del carril.
- **¿Fue la Yuumi?** No se nota: 35.2 % con ella y 36.1 % sin ella.

El mapa muestra dónde muero, no por qué. La notebook también incluye dónde consigo mis kills y a qué minuto termino mis objetos.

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

3. Empieza por `culpa_70_30.ipynb`, que descarga las partidas y sus líneas de tiempo. En la sección A.1, pon la cuenta en `YO` y cambia `YA_GRABE` a `True`. Para revisar mis números, usa `xLamirie#LAN`; también puedes poner la tuya.

4. Ejecútala completa. La primera vez tarda unos minutos.

5. Ya con las partidas descargadas, ejecuta las demás en el orden que quieras. No necesitan la clave y ya traen puesta mi cuenta. Para usar la tuya, cambia `YO` y `PREDICCION` en la sección A.1 (y `DUO` en `signos_de_pregunta.ipynb`). Los textos de conclusiones describen mis partidas y no se actualizan solos.

Los números pueden cambiar un poco si la cuenta ha jugado más partidas desde que se publicó. Los análisis solo cuentan partidas de reclutamiento como ADC en LAN, NA, BR o LAS.

Los datos crudos no están en el repo porque incluyen información de otros jugadores.

¿Encontraste un error? Abre un [issue](https://github.com/lhdz12/fue-la-yuumi/issues). Se aceptan reclamos con evidencia.

---

fue-la-yuumi isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
