## Java Server side (for Idea)
1. Install [gradle](https://www.gradle.org/downloads);
2. Check out/update for stream;
3. File > Import Project > specify path to `.../Server/build.gradle` > **OK** > **OK**;

   Дальше проект можете собирать батником (`Server/build.bat`), ну или в Idea настроить раннер для **gradle** и указать цели `clean check build`.
- Результаты тестов находятся в `./build/reports/tests/index.html`
- PMD отчет находится в `./build/reports/pmd/main.html` 
   
## Client side (Unity)
1. Download [Unity](https://unity3d.com/ru/unity/download);
2. Setup via next > next > finish;
3. Start Unity > register & login;
4. Navigate into `project_root > Client > Assets` and open `Client2.unity`.