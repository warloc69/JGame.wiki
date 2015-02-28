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

## Engine side (C++)
1. Download [Visual Studio](http://rutracker.org/forum/viewtopic.php?t=4156770) and install;
2. Download [Boost](http://sourceforge.net/projects/boost/files/boost/1.57.0/boost_1_57_0.zip/download) and unpack;
3. Setup global variables %BOOST_HOME%, %MYSQL_DRIVER% = full path to DatabaseDriver folder;
4. Build boost libs:
   - run command line for vc11 compiler (%VS110COMNTOOLS%\VsDevCmd.bat")
   - cd %BOOST_HOME%
   - bootstrap
   - .\b2 link=static --build-type=complete
5. Run `project_root > Engine > Engine > Engine.sln`

## Database side (MySQL)
1. [Download](http://downloads.mysql.com/archives/community/) and install
2. Configuration:
  - DB_CONNECTION "tcp://localhost:3306"
  - DB_USER_NAME "spaceman"
  - DB_PASSWORD "fyutkjxtr27"
  - DB_SCHEMA "space"
