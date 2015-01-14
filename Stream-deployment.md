## Server side (for Idea)
1. обновили стрим;
2. File > Import Project > указываете путь к build.gradle > **OK** > **OK**;
3. в проекте нажимаете на Gradle перспективу, тыцаете на кнопку Synchronize (подтянет зависимости).

   Дальше проект можете собирать батником (`Server/build.bat`), ну или в Idea настроить раннер для gradle и указать цели clean build. Результаты тестов можно смотреть в `project_root/build/reports/index.html`

## Client side (Unity)
1. Download [Unity](https://unity3d.com/ru/unity/download);
2. Setup via next > next > finish;
3. Start Unity > registered & login;
4. Navigate into `project_root > Client > Assets` and open `Client2.unity`.