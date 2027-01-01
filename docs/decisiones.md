# Decisiones y análisis

## Cómo se construyó
1. Ternas guardadas a mano y análisis de sus relaciones.
2. Agrupación en cuatro familias y cuatro categorías de contraste.
3. Skill con encuesta y rondas de muestras.
4. Fórmulas nuevas: Fibonacci en HSB, ángulo áureo, triángulo, cuadrado y pentágono.
5. Rediseño: fuera la encuesta, la skill abre directamente la herramienta.
6. Ternas dentro de la herramienta, con círculo cromático.
7. Figuras de 4 colores a partir de ejemplos.

## Por qué estas ternas
Se eligieron a mano y se ordenaron por la relación entre sus colores (familia) y por su contraste (categoría). No quedó anotado el motivo de cada terna por separado.

## Familias y categorías
Las reglas completas, las proporciones y la posición de cada color están en [analisis.md](../skills/colorea/references/analisis.md).

| Familia | Significado |
|---|---|
| N | Un color con neutros |
| M | Neutros con metal |
| V | Colores vecinos |
| O | Opuestos |

La asignación de familia de algunas ternas es aproximada (la 50 y la 53, por ejemplo, son mixtas).

## Ángulos de las fórmulas (sobre el tono H del color elegido)
| Fórmula | Ángulos |
|---|---|
| Vecinos | H ± 35 |
| Opuesto | H + 180 |
| Vecinos del opuesto | H + 180 ± 30 |
| Suma | H + 120 y H − 45 |
| Triángulo, Cuadrado, Pentágono | Figura de radio medio que se desplaza con el color |
| Áureo 1 | H + 137,5 |
| Áureo 2 | H − 137,5 |
| Fibonacci | H + 144 |
| Abanico con negro | H + 53 y H + 33, con negro fijo |
| Terracota y bosque | H + 113, H + 17 y H + 30 |
| Colorea (6 colores, paleta de la marca) | H + 66.2, H + 244.1, H + 289.0, H + 195.1 |

El reparto 60/25/10/5 (4 colores) 55/23/11/7/4 (5 colores) y 55/18/10/8/5/4 (Colorea) es propuesta propia, sin estudio que lo respalde.

## Análisis de las 63 ternas
Colores en orden 60 / 30 / 10. «—» indica un color casi neutro (croma menor de 0,15), sin tono útil. La categoría es la asignada en el catálogo; los contrastes (WCAG) se han calculado desde los HEX.

| N.º | Familia | Categoría | HEX | Tonos | Separación 60-30 / 60-10 / 30-10 | Contraste 60/30, 60/10, 30/10 |
|---|---|---|---|---|---|---|
| 1 | O | A | `EFE7DA` `1B2A45` `E8A020` | — / 219° / 38° | — / — / 179° | 11.7 / 1.8 / 6.5 |
| 2 | N | B | `232526` `4A5563` `8FE3C0` | — / — / 155° | — / — / — | 2.0 / 10.2 / 5.0 |
| 3 | O | D | `BFE3F5` `0F5E7C` `FF6F59` | 200° / 197° / 8° | 3° / 168° / 171° | 5.3 / 2.0 / 2.6 |
| 4 | O | A | `F3EEE2` `1F3D32` `D9A21B` | — / — / 43° | — / — / — | 10.2 / 2.0 / 5.2 |
| 5 | O | A | `E9DCC6` `3D2645` `EE8434` | — / — / 26° | — / — / — | 9.9 / 1.9 / 5.1 |
| 6 | N | B | `1E2126` `465366` `B5E655` | — / — / 80° | — / — / — | 2.1 / 11.1 / 5.4 |
| 7 | V | B | `171A2B` `444A6D` `B9A7FF` | — / 231° / 252° | — / — / 21° | 2.0 / 8.2 / 4.1 |
| 8 | O | D | `CDEFE8` `11615F` `FF5C74` | — / 178° / 351° | — / — / 173° | 5.9 / 2.4 / 2.4 |
| 9 | O | A | `E6DDF7` `4B3A8F` `FF8A4C` | — / 252° / 21° | — / — / 129° | 7.0 / 1.8 / 3.9 |
| 10 | O | D | `FFFFFF` `006039` `A37E2C` | — / 156° / 41° | — / — / 115° | 7.7 / 3.8 / 2.0 |
| 11 | N | B | `81D8D1` `DCE2E1` `000000` | 175° / — / — | — / — / — | 1.3 / 12.7 / 16.0 |
| 12 | V | C | `F7F1E6` `8C7048` `2A2016` | — / 35° / — | — / — / — | 4.1 / 14.2 / 3.4 |
| 13 | N | C | `121314` `0070CC` `FFFFFF` | — / 207° / — | — / — / — | 3.7 / 18.6 / 5.0 |
| 14 | N | C | `000000` `107C10` `FFFFFF` | — / 120° / — | — / — / — | 3.9 / 21.0 / 5.4 |
| 15 | N | D | `000000` `FFFFFF` `FFAB00` | — / — / 40° | — / — / — | 21.0 / 11.1 / 1.9 |
| 16 | N | B | `F4EADE` `F37021` `000000` | — / 23° / — | — / — / — | 2.5 / 17.7 / 7.2 |
| 17 | M | A | `FFFFFF` `000000` `C69B3C` | — / — / 41° | — / — / — | 21.0 / 2.6 / 8.2 |
| 18 | V | D | `F4EDE4` `7E2E35` `A68852` | — / 355° / 39° | — / — / 44° | 7.8 / 2.9 / 2.7 |
| 19 | V | A | `553729` `E6D3A3` `000000` | 19° / 43° / — | 24° / — / — | 7.2 / 2.0 / 14.2 |
| 20 | O | D | `F4EADE` `204030` `8F1010` | — / — / 0° | — / — / — | 9.6 / 7.9 / 1.2 |
| 21 | M | C | `FFFFFF` `111111` `916E27` | — / — / 40° | — / — / — | 18.9 / 4.7 / 4.0 |
| 22 | N | A | `F7F4EF` `2B2B2B` `C9C2B6` | — / — / — | — / — / — | 12.9 / 1.6 / 8.0 |
| 23 | M | A | `F5F0E6` `2A2A28` `C9A227` | — / — / 46° | — / — / — | 12.7 / 2.1 / 5.9 |
| 24 | M | A | `F4F4F6` `23262E` `C0C4CC` | — / — / — | — / — / — | 13.8 / 1.6 / 8.7 |
| 25 | V | A | `EAF1F8` `1E3A5F` `8FC1E8` | — / 214° / 206° | — / — / 8° | 10.1 / 1.7 / 6.0 |
| 26 | V | A | `F7E9E4` `6E2F3A` `F2A38F` | — / 350° / 12° | — / — / 22° | 8.3 / 1.7 / 4.9 |
| 27 | O | A | `EFF3E4` `3B2A57` `B7D44A` | — / 263° / 73° | — / — / 170° | 11.2 / 1.5 / 7.6 |
| 28 | N | B | `101820` `263442` `FF7A1A` | — / — / 25° | — / — / — | 1.4 / 6.9 / 4.9 |
| 29 | M | B | `141414` `2C2A27` `D8C08A` | — / — / 42° | — / — / — | 1.3 / 10.4 / 8.1 |
| 30 | M | B | `F3F1EC` `D9D4CA` `6E532B` | — / — / 36° | — / — / — | 1.3 / 6.3 / 4.8 |
| 31 | M | B | `1B1D22` `363A43` `D9A08B` | — / — / 16° | — / — / — | 1.5 / 7.5 / 5.1 |
| 32 | V | B | `0E2323` `1C4440` `5FE0C0` | — / 174° / 165° | — / — / 9° | 1.5 / 10.1 / 6.6 |
| 33 | V | B | `FBEFE6` `F3D3C0` `8A2D12` | — / 22° / 14° | — / — / 8° | 1.2 / 7.5 / 6.0 |
| 34 | O | B | `1D1233` `33245C` `FFC233` | — / 256° / 42° | — / — / 146° | 1.3 / 11.0 / 8.4 |
| 35 | N | C | `0A0A0A` `6B6B6B` `F5F5F5` | — / — / — | — / — / — | 3.7 / 18.2 / 4.9 |
| 36 | N | C | `FFFFFF` `1F5FD1` `0B1026` | — / 218° / — | — / — / — | 5.8 / 18.8 / 3.2 |
| 37 | M | C | `0B0B0C` `7A5C2E` `F1E3BC` | — / 36° / 44° | — / — / 8° | 3.2 / 15.4 / 4.8 |
| 38 | M | C | `FAF7F0` `8C6A3F` `17130E` | — / 34° / — | — / — / — | 4.6 / 17.3 / 3.7 |
| 39 | M | C | `111317` `646B78` `E9ECF2` | — / — / — | — / — / — | 3.5 / 15.7 / 4.5 |
| 40 | V | C | `0C0A1F` `6A45D9` `E6DDFF` | — / 255° / — | — / — / — | 3.2 / 15.0 / 4.7 |
| 41 | V | C | `FFF5E6` `B23A10` `2A0B02` | — / 16° / 14° | — / — / 2° | 5.5 / 17.0 / 3.1 |
| 42 | O | C | `06141A` `0F7C8C` `FFD9C7` | — / 188° / 19° | — / — / 169° | 3.8 / 14.3 / 3.7 |
| 43 | N | D | `FFFFFF` `333A45` `1E6B52` | — / — / 161° | — / — / — | 11.5 / 6.4 / 1.8 |
| 44 | M | D | `F6F1E7` `1C1C1C` `6B5427` | — / — / 40° | — / — / — | 15.1 / 6.4 / 2.4 |
| 45 | M | D | `14171C` `D5D8DF` `D9BE7A` | — / — / 43° | — / — / — | 12.6 / 9.9 / 1.3 |
| 46 | V | D | `F1F6EE` `24523B` `3F7D4E` | — / 150° / 135° | — / — / 15° | 8.2 / 4.5 / 1.8 |
| 47 | V | D | `101935` `F2D0A4` `F4B183` | — / 34° / 24° | — / — / 10° | 11.8 / 9.5 / 1.3 |
| 48 | O | D | `F8F1E4` `1F4E8C` `B8432F` | — / 214° / 9° | — / — / 155° | 7.4 / 4.8 / 1.5 |
| 49 | O | D | `1034A6` `7491A3` `E3261B` | 226° / 203° / 3° | 23° / 137° / 160° | 3.1 / 2.2 / 1.4 |
| 50 | O | D | `EAD9B8` `6B7A2F` `F4546A` | 40° / 72° / 352° | 32° / 48° / 80° | 3.4 / 2.4 / 1.4 |
| 51 | O | D | `F79AAB` `8A3A63` `0A4DFF` | 349° / 329° / 224° | 20° / 125° / 105° | 3.5 / 2.9 / 1.2 |
| 52 | O | D | `F0DCCB` `E9385F` `078673` | — / 347° / 171° | — / — / 176° | 3.0 / 3.4 / 1.1 |
| 53 | V | D | `0C0A1F` `3FDDFD` `E873ED` | — / 190° / 298° | — / — / 108° | 12.0 / 7.5 / 1.6 |
| 54 | O | A | `CFC8F5` `2E1A5E` `B8F03C` | 249° / 258° / 79° | 9° / 170° / 179° | 9.3 / 1.2 / 10.9 |
| 55 | N | C | `070707` `D8D2C8` `E0142F` | — / — / 352° | — / — / — | 13.4 / 4.1 / 3.2 |
| 56 | V | A | `E4DCD3` `33421F` `FF5B14` | — / — / 18° | — / — / — | 8.0 / 2.3 / 3.5 |
| 57 | N | A | `FAF8F3` `08090B` `CDF22B` | — / — / 71° | — / — / — | 18.8 / 1.2 / 15.5 |
| 58 | O | D | `F3EEE8` `17645F` `FF6845` | — / 176° / 11° | — / — / 165° | 6.0 / 2.5 / 2.4 |
| 59 | V | D | `000000` `6D8F63` `39FF88` | — / 106° / 144° | — / — / 38° | 5.8 / 15.8 / 2.7 |
| 60 | O | A | `39F0AE` `000000` `FF0000` | 158° / — / 0° | — / 158° / — | 14.2 / 2.7 / 5.3 |
| 61 | O | D | `D8E2EB` `134371` `DB0D75` | — / 209° / 330° | — / — / 121° | 7.7 / 3.7 / 2.1 |
| 62 | V | A | `F4EFEB` `4D3E37` `FF7C80` | — / — / 358° | — / — / — | 8.9 / 2.2 / 4.1 |
| 63 | O | D | `E2006E` `FFFDFF` `00FFC5` | 331° / — / 166° | — / 165° / — | 4.7 / 3.6 / 1.3 |
