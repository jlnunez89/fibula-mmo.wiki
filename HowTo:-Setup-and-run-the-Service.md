## 1) Clone using Git

1) Open your command prompt window with **Git** support installed.

1) Use **Git** to clone this repository:
    
    `git clone https://github.com/jlnunez89/opentibiacore.git`

1) The resulting folder will contain this structure (or similar):

   [[https://github.com/jlnunez89/fibula-mmo/blob/master/docs/readme/folderstructure.PNG|alt="Image of folder structure"]]

## 2) Build the solution

1) You have some options to do this, but you'll need to:
   - Install .NetCore SDK 3.X from https://dotnet.microsoft.com/download.
   - Use Visual Studio (the included solution is for 2019 Community edition) 
   OR
   - Using a command line interface to build: 

        `dotnet build --configuration Release`

1) After you build it, the project you want to focus on is `OpenTibia.Server.Standalone`. Go into the bin folder created, and it should look something like this:

   [[https://github.com/jlnunez89/fibula-mmo/blob/master/docs/readme/standaloneBinFolder.PNG|alt="Image of Bin folder structure"]]

## 3) Extract the Map sector files.

> These take a lot of space uncompressed, so I only included them as a zipped archive.

1) Look for the file named `map.zip` in the main repository folder.

1) Decompress the archive into the `OpenTibia.Server.Standalone` folder:
   
   [[https://github.com/jlnunez89/fibula-mmo/blob/master/docs/readme/standaloneBinFolderWithMap.PNG|alt="Image of Bin folder structure with Map folder"]]

## 4) Run the binary: 

Running the server is simple:

1) From the `OpenTibia.Server.Standalone`'s bin folder, execute dotnet on the standalone's DLL:

    `dotnet .\OpenTibia.Server.Standalone.dll`

   [[https://github.com/jlnunez89/fibula-mmo/blob/master/docs/readme/standaloneExecution.PNG|alt="Image of running service"]]

> This server is designed to only load the sector files surrounding players as they approach them, making it start _**really fast**_ and requiring just a few memory: usually hovering around **~60 MB** so far. This will change of course as we add up a non-in memory database, monsters, their behavior and NPCs.

## 5) Log in:

1) Use you favorite `7.72` client to connect to `localhost` / `127.0.0.1` (per vanilla configuration). In my case, I use Tibia Loader:

   [[https://github.com/jlnunez89/fibula-mmo/blob/master/docs/readme/ipchanger.PNG|alt="Image of IP Changer"]]

1) Use the credentials for the In-Memory database:

``` 
Account Number:     1
Password:           1
```

> NOTE: These are currently seeded on the database model creation method, under  `OpenTibia.Data.InMemoryDatabase\OpenTibiaInMemoryDatabaseContext.cs`
