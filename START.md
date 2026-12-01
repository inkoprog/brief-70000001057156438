# START HERE: бриф на генерацию сайта
Внешняя инструкция: работай СТРОГО в этом порядке, забирая файлы по ссылкам
(ссылки отдают чистый текст и картинки без авторизации).

1. Прочитай инженерные правила и требования к полному выводу:
https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/SKILL_1.md
https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/SKILL_2.md

2. Прочитай индивидуальную дизайн-спецификацию (АРХИТЕКТУРА, ПАЛИТРА, ШРИФТЫ, HERO, ПОРЯДОК СЕКЦИЙ):
https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/DESIGN_SPEC.md

3. Прочитай основной бриф и проверенные данные компании:
https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/PROMPT_FINAL.txt

4. Список фото с описаниями:
https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/photos_manifest.json
Фотографии клиента. Используй ТОЛЬКО эти URL, подбирая слотам по смыслу описания; вставляй их напрямую в `<img src="...">` (никаких фотостоков и placeholder-сервисов):
   - https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/photos/fasad_zdaniya_avtoservisa_s_vyveskoy_i_steklyannoy_vhodnoy_g.jpg  —  Фасад здания автосервиса с вывеской и стеклянной входной группой.
   - https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/photos/stend_dlya_regulirovki_uglov_ustanovki_koles_technovector_7_.jpg  —  Стенд для регулировки углов установки колес TechnoVector 7 в автосервисе.
   - https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/photos/oborudovanie_dlya_shinomontazha_v_avtoservise.jpg  —  Оборудование для шиномонтажа в автосервисе
   - https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/photos/kanistry_s_motornym_maslom_i_instrumenty_v_avtoservise.jpg  —  Канистры с моторным маслом и инструменты в автосервисе.
   - https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/photos/krasnyy_sportivnyy_avtomobil_na_podemnike_v_avtoservise.jpg  —  Красный спортивный автомобиль на подъемнике в автосервисе
   - https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/photos/avtomobil_v_avtoservise_i_korobki_s_novymi_zapchastyami.jpg  —  Автомобиль в автосервисе и коробки с новыми запчастями.
   - https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/photos/kollazh_s_fotografiyami_avtomobilnyh_radiatorov_i_detaley_v_.jpg  —  Коллаж с фотографиями автомобильных радиаторов и деталей в мастерской.
   - https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/photos/belyy_vnedorozhnik_v_avtoservise_posle_provedeniya_rabot.jpg  —  Белый внедорожник в автосервисе после проведения работ.
   - https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/photos/siniy_krossover_v_avtoservise_posle_obsluzhivaniya.jpg  —  Синий кроссовер в автосервисе после обслуживания.
   - https://raw.githubusercontent.com/inkoprog/brief-70000001057156438/main/photos/avtomobili_v_avtoservise_vo_vremya_remontnyh_rabot.jpg  —  Автомобили в автосервисе во время ремонтных работ.

5. Формат выдачи и пути:
- Верни проект строго ИЗ ТРЁХ ФАЙЛОВ: `index.html`, `style.css`, `script.js` (без React/Vite/Tailwind внутри готового сайта).
- В `index.html` подключай относительные пути БЕЗ начального слэша `/` и БЕЗ `type="module"`:
  `<link rel="stylesheet" href="style.css" />` и `<script src="script.js"></script>`.
- Сайт должен в точности следовать `DESIGN_SPEC.md` (не откатывайся к стандартному Split 50/50 + Tabs + Bento + Carousel).
- Код не сокращай и не обрывай.
