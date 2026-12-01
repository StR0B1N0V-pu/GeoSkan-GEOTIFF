# Геоскан · GeoTIFF в CesiumJS

Трёхмерный просмотрщик GeoTIFF. Снимки открываются на глобусе по координатам из файла, а модели высот отображаются как объёмный рельеф. В каталоге 15 готовых демослоёв.

## Для экспертов

### Открыть в браузере

[**GeoSkan-GEOTIFF**](https://str0b1n0v-pu.github.io/GeoSkan-GEOTIFF/). Можно открыть без учётной записи в актуальном Chrome, Edge или Firefox с поддержкой WebGL2.

1. Поверните глобус перетаскиванием. Меняйте масштаб колесом или ползунком справа. Кнопка «Вся Земля» возвращает стартовый вид.
2. Раскройте «Демослои» и выберите **«Дворцовая площадь»**. Карта перелетит в Санкт-Петербург. В карточке видны размер снимка, каналы, система координат и источник. Кнопка «Спутник» переключает подложку. Ползунок в карточке меняет прозрачность снимка.
3. Выберите **«3bands · весь снимок»**, чтобы увидеть полный охват съёмки, затем **«3bands · фрагмент»**, чтобы приблизиться к деталям. Откройте **«Рельеф · 111»** и наклоните камеру, удерживая Ctrl при перетаскивании.
4. Для проверки импорта скачайте [тестовый снимок RGB.byte.tif](https://str0b1n0v-pu.github.io/GeoSkan-GEOTIFF/example/RGB.byte.tif), нажмите **«Добавить GeoTIFF»** и выберите скачанный файл. После обработки карта перелетит к Багамам. Файл обрабатывается в браузере.

### Запустить локально

Установите Git и Node.js 22.12 или новее. Для клонирования нужен доступ к командному репозиторию. В командной строке выполните:

```sh
git clone --single-branch --branch feat/defense-map-cities https://github.com/KiritoTomohoki/GeoskanHackathon.git
cd GeoskanHackathon
npm ci
npm run build
npm run preview -- --host 127.0.0.1 --port 4188 --strictPort
```

[Откройте локальную карту](http://127.0.0.1:4188/) и оставьте терминал открытым на время показа. Интернет нужен для клонирования и установки зависимостей. После установки глобус, встроенные снимки, модели высот и импорт TIFF работают локально. Для импорта тестового снимка можно выбрать файл [fixtures/import/RGB.byte.tif](https://str0b1n0v-pu.github.io/GeoSkan-GEOTIFF/example/RGB.byte.tif) из клона.

### Какие TIFF открываются

Браузер поддерживает снимки и модели высот со встроенной аффинной геопривязкой, в том числе WGS 84, Web Mercator и зоны UTM WGS 84. Один вещественный канал интерпретируется как высота. Для снимков сначала строится обзор, а при приближении браузер читает видимые области исходного файла в фоновом потоке. Области NoData остаются прозрачными. [Контракт импорта](https://github.com/KiritoTomohoki/GeoskanHackathon/blob/feat/defense-map-cities/src/contracts/README.md)

## Источники данных

NASA Earth Observatory, NASA GIBS и Natural Earth используются для глобуса. OpenFreeMap использует картографическую схему OpenMapTiles и данные © участники OpenStreetMap. Contains modified Copernicus Sentinel data 2024 and 2025. Тестовый TIFF взят из набора Rasterio. [Подробности и атрибуция](https://github.com/KiritoTomohoki/GeoskanHackathon/blob/feat/defense-map-cities/README.md) · [Исходный тестовый TIFF](https://github.com/rasterio/rasterio/blob/main/tests/data/RGB.byte.tif)
