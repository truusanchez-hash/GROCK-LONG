# Bot YC LONG – Altcoins de bajo-medio volumen (BingX)

Escanea perpetuos cripto USDT de BingX y avisa por Telegram. **No abre órdenes.**

Enfocado en **altcoins de bajo-medio volumen** (fáciles de mover hacia arriba) según la estrategia YC adaptada a cripto.

## Características principales

- Ruptura de máximos recientes con volumen fuerte + funding bajo/negativo (LONG)
- Filtro de volumen 24h: entre `YC_MIN_VOLUME` y `YC_MAX_VOLUME` (por defecto 0.5M – 15M USDT)
- Prioriza las monedas de menor volumen dentro del rango (más fáciles de mover)
- Ventana horaria configurable + parada tras 2 pérdidas seguidas
- Tamaño de posición calculado para arriesgar una cantidad fija de USDT

## Railway

1. Sube el contenido de esta carpeta a un repositorio privado de GitHub.
2. New Project → Deploy from GitHub repo.
3. Settings → Deploy → Custom Start Command: `python main.py`
4. Añade un Volume en `/data` y deja una sola réplica.
5. Variables: las de `.env.example`. **No subas tokens a GitHub.**

Chat ID: escribe a tu bot y abre `https://api.telegram.org/bot<TOKEN>/getUpdates`.

## Variables recomendadas (alts fáciles de mover)

```
YC_MIN_VOLUME=500000
YC_MAX_VOLUME=15000000
YC_SORT_LOW_VOL=1
RISK_USDT=8
YC_MAX_OPEN=3
YC_HOURS=7-17
```

## Backtest (en tu ordenador)

```bash
pip install -r requirements.txt
python yc.py long --top 50 --days 14
```

## Comandos en Telegram

- `/stats` – resultados y acierto
- `/abiertas` – posiciones abiertas
- `/ping` – estado del bot

## Notas importantes

- El bot **solo avisa**. Tú decides si abres la orden.
- En alts de bajo volumen el slippage puede ser alto → usa tamaño pequeño.
- Revisa manualmente unlocks / rugs de monedas muy nuevas.
