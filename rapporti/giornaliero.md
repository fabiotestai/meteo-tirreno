# Raccolta e verifica giornaliera

Data UTC: 2026-12-02

Quota stimata: 8280 chiamate/giorno (senza retry o corse manuali).

I punteggi sono dei modelli grezzi. Nessun riallenamento MOS.

Direzione -1 = non disponibile: conta fra le assenze, senza avvisi di fuori scala.

| Stazione | Ultima velocità UTC | Ritardo h | Direzione N/D nel campione QC | Ore valide 30 / 365 giorni |
|---|---|---|---|---|
| Genova - Porto Antico | 2026-12-01T22:00:00+00:00 | 2.5 | 305 | 709 / 8454 |
| La Spezia | 2026-12-01T22:00:00+00:00 | 2.5 | 357 | 699 / 8402 |
| Portovenere | 2026-12-01T22:00:00+00:00 | 2.5 | 323 | 703 / 8436 |
| Luni - Provasco | 2026-12-01T22:00:00+00:00 | 2.5 | 213 | 698 / 8546 |

## Avvisi

- Genova - Porto Antico AROME HD: previsioni non aggiornate (The read operation timed out); uso della cache
- La Spezia ICON-2I: previsioni non aggiornate (The read operation timed out); uso della cache

## Punteggi sul campione comune

| Stazione | Finestra | Modello | Giorno | N | MAE kn | MAE direzione ° |
|---|---|---|---|---|---|---|
| Genova - Porto Antico | 30 | icon2i | 0 | 709 | 1.83 | 15.5 |
| Genova - Porto Antico | 30 | iconeu | 0 | 709 | 3.22 | 13.2 |
| Genova - Porto Antico | 30 | ecmwf | 0 | 709 | 2.87 | 19.5 |
| Genova - Porto Antico | 30 | icon2i | 1 | 709 | 2.06 | 15.8 |
| Genova - Porto Antico | 30 | iconeu | 1 | 709 | 3.5 | 14.1 |
| Genova - Porto Antico | 30 | ecmwf | 1 | 709 | 3.04 | 19.0 |
| Genova - Porto Antico | 30 | icon2i | 2 | 709 | 2.33 | 18.7 |
| Genova - Porto Antico | 30 | iconeu | 2 | 709 | 3.59 | 15.4 |
| Genova - Porto Antico | 30 | ecmwf | 2 | 709 | 3.23 | 19.9 |
| Genova - Porto Antico | 30 | aromehd | 0 | 662 | 2.23 | 13.2 |
| Genova - Porto Antico | 30 | icon2i | 0 | 662 | 1.81 | 16.0 |
| Genova - Porto Antico | 30 | aromehd | 1 | 662 | 2.34 | 14.9 |
| Genova - Porto Antico | 30 | icon2i | 1 | 662 | 2.07 | 16.4 |
| Genova - Porto Antico | 365 | icon2i | 0 | 8454 | 1.74 | 21.9 |
| Genova - Porto Antico | 365 | iconeu | 0 | 8454 | 2.2 | 23.9 |
| Genova - Porto Antico | 365 | ecmwf | 0 | 8454 | 2.06 | 28.0 |
| Genova - Porto Antico | 365 | icon2i | 1 | 7364 | 1.86 | 22.1 |
| Genova - Porto Antico | 365 | iconeu | 1 | 7364 | 2.4 | 25.5 |
| Genova - Porto Antico | 365 | ecmwf | 1 | 7364 | 2.19 | 28.4 |
| Genova - Porto Antico | 365 | icon2i | 2 | 7252 | 1.99 | 23.9 |
| Genova - Porto Antico | 365 | iconeu | 2 | 7252 | 2.51 | 27.1 |
| Genova - Porto Antico | 365 | ecmwf | 2 | 7252 | 2.25 | 28.3 |
| Genova - Porto Antico | 365 | aromehd | 0 | 2686 | 1.87 | 20.8 |
| Genova - Porto Antico | 365 | icon2i | 0 | 2686 | 1.72 | 22.7 |
| Genova - Porto Antico | 365 | aromehd | 1 | 2679 | 2.06 | 23.9 |
| Genova - Porto Antico | 365 | icon2i | 1 | 2679 | 1.87 | 23.7 |
| La Spezia | 30 | icon2i | 0 | 655 | 2.22 | 51.0 |
| La Spezia | 30 | iconeu | 0 | 655 | 2.15 | 37.7 |
| La Spezia | 30 | ecmwf | 0 | 655 | 4.75 | 46.2 |
| La Spezia | 30 | icon2i | 1 | 655 | 2.21 | 51.7 |
| La Spezia | 30 | iconeu | 1 | 655 | 2.25 | 43.4 |
| La Spezia | 30 | ecmwf | 1 | 655 | 4.7 | 49.0 |
| La Spezia | 30 | icon2i | 2 | 655 | 2.44 | 52.0 |
| La Spezia | 30 | iconeu | 2 | 655 | 2.26 | 41.8 |
| La Spezia | 30 | ecmwf | 2 | 655 | 4.94 | 51.6 |
| La Spezia | 30 | aromehd | 0 | 655 | 1.9 | 34.8 |
| La Spezia | 30 | icon2i | 0 | 655 | 2.22 | 51.0 |
| La Spezia | 30 | aromehd | 1 | 655 | 2.08 | 39.2 |
| La Spezia | 30 | icon2i | 1 | 655 | 2.21 | 51.7 |
| La Spezia | 365 | icon2i | 0 | 8358 | 2.18 | 35.7 |
| La Spezia | 365 | iconeu | 0 | 8358 | 2.25 | 39.5 |
| La Spezia | 365 | ecmwf | 0 | 8358 | 3.93 | 53.3 |
| La Spezia | 365 | icon2i | 1 | 7264 | 2.1 | 39.4 |
| La Spezia | 365 | iconeu | 1 | 7264 | 2.2 | 40.7 |
| La Spezia | 365 | ecmwf | 1 | 7264 | 3.88 | 55.6 |
| La Spezia | 365 | icon2i | 2 | 7149 | 2.15 | 40.1 |
| La Spezia | 365 | iconeu | 2 | 7149 | 2.23 | 41.7 |
| La Spezia | 365 | ecmwf | 2 | 7149 | 3.9 | 57.7 |
| La Spezia | 365 | aromehd | 0 | 2656 | 1.84 | 32.1 |
| La Spezia | 365 | icon2i | 0 | 2656 | 2.04 | 39.1 |
| La Spezia | 365 | aromehd | 1 | 2648 | 1.91 | 37.5 |
| La Spezia | 365 | icon2i | 1 | 2648 | 2.03 | 41.6 |
| Portovenere | 30 | icon2i | 0 | 703 | 2.78 | 35.0 |
| Portovenere | 30 | iconeu | 0 | 703 | 4.06 | 35.5 |
| Portovenere | 30 | ecmwf | 0 | 703 | 3.59 | 42.4 |
| Portovenere | 30 | icon2i | 1 | 703 | 2.99 | 38.1 |
| Portovenere | 30 | iconeu | 1 | 703 | 4.02 | 37.9 |
| Portovenere | 30 | ecmwf | 1 | 703 | 3.55 | 44.2 |
| Portovenere | 30 | icon2i | 2 | 703 | 3.22 | 39.3 |
| Portovenere | 30 | iconeu | 2 | 703 | 4.11 | 39.2 |
| Portovenere | 30 | ecmwf | 2 | 703 | 3.78 | 48.3 |
| Portovenere | 30 | aromehd | 0 | 703 | 2.84 | 36.2 |
| Portovenere | 30 | icon2i | 0 | 703 | 2.78 | 35.0 |
| Portovenere | 30 | aromehd | 1 | 703 | 3.07 | 37.5 |
| Portovenere | 30 | icon2i | 1 | 703 | 2.99 | 38.1 |
| Portovenere | 365 | icon2i | 0 | 8436 | 2.3 | 32.2 |
| Portovenere | 365 | iconeu | 0 | 8436 | 2.87 | 36.1 |
| Portovenere | 365 | ecmwf | 0 | 8436 | 2.92 | 44.5 |
| Portovenere | 365 | icon2i | 1 | 7346 | 2.36 | 33.6 |
| Portovenere | 365 | iconeu | 1 | 7346 | 2.97 | 36.6 |
| Portovenere | 365 | ecmwf | 1 | 7346 | 2.86 | 44.9 |
| Portovenere | 365 | icon2i | 2 | 7221 | 2.42 | 34.0 |
| Portovenere | 365 | iconeu | 2 | 7221 | 3.0 | 37.6 |
| Portovenere | 365 | ecmwf | 2 | 7221 | 2.94 | 46.2 |
| Portovenere | 365 | aromehd | 0 | 2718 | 2.24 | 32.9 |
| Portovenere | 365 | icon2i | 0 | 2718 | 2.33 | 30.9 |
| Portovenere | 365 | aromehd | 1 | 2709 | 2.35 | 34.8 |
| Portovenere | 365 | icon2i | 1 | 2709 | 2.38 | 33.9 |
| Luni - Provasco | 30 | icon2i | 0 | 698 | 1.63 | 34.9 |
| Luni - Provasco | 30 | iconeu | 0 | 698 | 1.71 | 49.4 |
| Luni - Provasco | 30 | ecmwf | 0 | 698 | 1.92 | 55.7 |
| Luni - Provasco | 30 | icon2i | 1 | 698 | 1.78 | 41.2 |
| Luni - Provasco | 30 | iconeu | 1 | 698 | 1.73 | 51.7 |
| Luni - Provasco | 30 | ecmwf | 1 | 698 | 2.02 | 57.6 |
| Luni - Provasco | 30 | icon2i | 2 | 698 | 1.86 | 39.1 |
| Luni - Provasco | 30 | iconeu | 2 | 698 | 1.86 | 51.1 |
| Luni - Provasco | 30 | ecmwf | 2 | 698 | 1.95 | 57.5 |
| Luni - Provasco | 30 | aromehd | 0 | 698 | 2.44 | 41.8 |
| Luni - Provasco | 30 | icon2i | 0 | 698 | 1.63 | 34.9 |
| Luni - Provasco | 30 | aromehd | 1 | 698 | 2.83 | 46.1 |
| Luni - Provasco | 30 | icon2i | 1 | 698 | 1.78 | 41.2 |
| Luni - Provasco | 365 | icon2i | 0 | 8546 | 1.35 | 31.1 |
| Luni - Provasco | 365 | iconeu | 0 | 8546 | 1.52 | 44.6 |
| Luni - Provasco | 365 | ecmwf | 0 | 8546 | 2.03 | 52.5 |
| Luni - Provasco | 365 | icon2i | 1 | 7435 | 1.37 | 33.0 |
| Luni - Provasco | 365 | iconeu | 1 | 7435 | 1.54 | 46.2 |
| Luni - Provasco | 365 | ecmwf | 1 | 7435 | 1.99 | 52.2 |
| Luni - Provasco | 365 | icon2i | 2 | 7318 | 1.43 | 34.3 |
| Luni - Provasco | 365 | iconeu | 2 | 7318 | 1.61 | 48.7 |
| Luni - Provasco | 365 | ecmwf | 2 | 7318 | 2.0 | 53.7 |
| Luni - Provasco | 365 | aromehd | 0 | 2753 | 1.7 | 35.2 |
| Luni - Provasco | 365 | icon2i | 0 | 2753 | 1.31 | 31.8 |
| Luni - Provasco | 365 | aromehd | 1 | 2745 | 1.83 | 37.9 |
| Luni - Provasco | 365 | icon2i | 1 | 2745 | 1.32 | 34.3 |
