# Přibalené knihovny

Načítají se až ve chvíli, kdy je appka potřebuje (mapa ve Statistice, skener čárových kódů v Katalogu), aby nezpomalovaly start. Přibalené kvůli nezávislosti na CDN.

| soubor | balíček (npm) | verze | licence | použití |
|---|---|---|---|---|
| `chartjs-chart-geo.min.js` | chartjs-chart-geo | 4.3.4 | MIT | mapa zemí (plugin pro Chart.js 4) |
| `countries-50m.json` | world-atlas | 2.0.2 | ISC (data Natural Earth, public domain) | hranice států pro mapu |
| `barcode-detector-ponyfill.js` | barcode-detector | 3.0.8 | MIT | čtení čárových kódů tam, kde prohlížeč nemá vlastní BarcodeDetector (iPhone) |
| `zxing_reader.wasm` | zxing-wasm | 2.2.4 | MIT (zxing-cpp: Apache-2.0) | jádro čtečky pro ponyfill výše |

Aktualizace: `npm install <balíček>@<verze>` mimo repo a zkopírovat stejné soubory z `node_modules`.
