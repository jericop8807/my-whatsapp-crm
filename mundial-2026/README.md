# ⚽ Seguimiento de Apuestas · Mundial 2026

Sistema de bajo riesgo con gestión por unidades, basado en modelos (Elo + Poisson + cuotas de mercado).

## Archivos

| Archivo | Para qué |
|---|---|
| `seguimiento-apuestas.html` | **Hoja interactiva.** Ábrela en el móvil o el PC (doble clic). Calcula sola beneficio, ROI, % de acierto y banca. Guarda tus cambios en el dispositivo. Botón para exportar a CSV. |
| `seguimiento-apuestas.csv` | Misma info para Excel / Google Sheets si prefieres hoja de cálculo. |

## Cómo usarla (HTML)

1. Pon tu **banca inicial** (€) y el **tamaño de unidad** (recomendado 1–2 % de la banca).
2. Cada apuesta tiene un desplegable de **Estado**: cámbialo a *Ganada* / *Perdida* / *Nula* cuando se resuelva.
3. Las tarjetas de arriba se actualizan solas: Banca actual, Beneficio (uds y €), ROI, % de acierto y dinero en juego.
4. Usa **"+ Añadir apuesta"** para registrar nuevas jornada a jornada.

## Reglas de gestión (lo que de verdad baja el riesgo)

- **1 unidad = 1–2 % de la banca.** Nunca más por apuesta.
- **Máximo 1 combinada por jornada.** El grueso del dinero, a simples de valor.
- **No persigas pérdidas** (no subas el stake tras perder).
- **Cierra cuota:** las cuotas precargadas son aproximadas; verifica en tu casa antes de apostar y descarta si bajó mucho (se fue el valor).

## Combinadas precargadas

| Combinada | Patas | Cuota aprox. | Prob. conjunta |
|---|---|---|---|
| **Conservadora** | Alemania gana Curazao · España gana Cabo Verde · Uruguay o empate vs Arabia S. · Brasil gana Haití | ~1.37 | ~72 % |
| **Equilibrada** | España gana · Argentina 1X · Francia 1X · Bélgica 1X · Inglaterra 1X | ~2.05 | ~53 % |
| **6 potencias a octavos** | España + Argentina + Brasil + Inglaterra + Francia + Portugal clasifican | ~1.30 | ~88 % |

## Metodología

- **Elo** → probabilidad de resultado 1X2: `P = 1 / (1 + 10^(-(EloA−EloB)/400))`.
- **Poisson / Dixon-Coles** → líneas de goles (Más/Menos, ambos marcan).
- **Mercado (cuotas)** → consenso de referencia; solo me separo de él con un dato que lo justifique (lesión, motivación, formato 32/48 clasifican).

> Los pronósticos NO son garantía: el fútbol tiene azar irreducible. Esto mejora tu valor esperado a largo plazo. Apuesta solo lo que puedas permitirte perder.
