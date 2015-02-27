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
1. Download [Visual Studio](http://tltorrent.ru/viewtopic.php?t=245850) and install;
2. Download [Boost](http://sourceforge.net/projects/boost/files/boost/1.57.0/boost_1_57_0.zip/download) and unpack;
3. Setup global variables %BOOST_HOME%, %JAVA_HOME%, %JAVA_HOME_X64%;
4. Build boost libs:
   - run command line for vc11 compiler (%VS110COMNTOOLS%\VsDevCmd.bat")
   - cd %BOOST_HOME%
   - bootstrap
   - .\b2 link=static --build-type=complete
5. Run `project_root > Engine > Engine > Engine.sln`

## Mongo DB (NOSQL database)
1. Download [Mongo DB](https://www.mongodb.org/downloads). Unzip and set global variable %MONGODB_HOME%
2. Download [Python](https://www.python.org/ftp/python/2.7.9/python-2.7.9.msi). Install and config global PATH variable.
3. Download [Scons](http://prdownloads.sourceforge.net/scons/scons-2.3.4-setup.exe) and install to Python. Config global PATH variable for scons.exe
4. Download sources for C++ [driver](https://github.com/mongodb/mongo-cxx-driver/archive/legacy-0.0-26compat-2.6.7.zip) for Mongo DB. Unzip into %MONGODB_HOME%.
4. Compile the C++ driver:
   - run command line for vc11 compiler (%VS110COMNTOOLS%\VsDevCmd.bat")
   - cd %MONGODB_HOME%\mongodb-cxx-driver
   - scons --32 --sharedclient --use-system-boost --cpppath=%BOOST_HOME% --libpath=%BOOST_HOME%\stage\lib