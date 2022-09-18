### !! WARNING !!

Before install Horizon, make suke that IPED can run in your machine.
We recommend more than 4 GB of RAM to that.

### 1. Installing Volatility 3 Library

With Python 3.x installed, run: `pip3 install volatility3`

### 2. Clone IPED Repository

You can now download IPED. Go to [IPED repository](https://github.com/sepinf-inc/IPED) and clone the repository **4.0.x** into your machine.

![image](https://user-images.githubusercontent.com/42000783/190870641-4799acb6-d8bb-4712-b07e-278e9eb48bce.png)

![image](https://user-images.githubusercontent.com/42000783/184276785-ff2c91b4-3a65-48b1-bfd3-ca0fad70d04c.png)

### 3. Installing IntelliJ

Install [IntelliJ IDEA Community Edition](https://www.jetbrains.com/pt-br/idea/download).

![image](https://user-images.githubusercontent.com/42000783/184276185-bc187b6a-4045-4a8c-81bf-92aed2bb64ae.png)

### 4. Open IPED as a IntelliJ Project

Launch IntelliJ and open IntelliJ as a Project.

![image](https://user-images.githubusercontent.com/42000783/184276491-21d5af5c-255a-4e87-9acf-68d820d3637c.png)

![image](https://user-images.githubusercontent.com/42000783/184276612-434b749f-0c44-4a6b-a766-3980bf708a88.png)

![image](https://user-images.githubusercontent.com/42000783/184276661-3d31f04c-33ac-4b01-a0a4-4b311c7fe031.png)

### 5. Setup IntelliJ Environment

Once at IntelliJ's screen, you must to do some actions to secure that the project will run properly.

#### 5.1 Open the Project's Structure

![image](https://user-images.githubusercontent.com/42000783/184278023-637902d3-7730-4834-a517-163174266655.png)

#### 5.2 Download SDK

![image](https://user-images.githubusercontent.com/42000783/184278400-85557dfe-aded-49f0-9a2f-7e5b68eae99e.png)

We recommend these configurations.

![image](https://user-images.githubusercontent.com/42000783/190862866-6d3710a6-ccd6-4e8d-8fb8-f8230c06abc7.png)

Confirm the changes

![image](https://user-images.githubusercontent.com/42000783/190863075-ae8bcc49-ae07-4714-ad07-8c08914e88b5.png)

Wait to download and install... The progess is showed on right-bottom corner.

### 6. Inserting Files

Once you've downloaded SDK, you'll need to insert some files from Horizon repository into the opened project.

#### 6.1 MemoryAnalysisConfig.txt
From Horizon Repository:<br>
`Horizon/horizon/conf/MemoryAnalysisConfig.txt`<br>
Into Downloaded IPED Repository:<br>
`IPED\iped-app\resources\config\conf\`

#### 6.2 MemoryAnalysisConfig.java
From Horizon Repository:<br>
`Horizon/horizon/conf/MemoryAnalysisConfig.java`<br>
Into Downloaded IPED Repository:<br>
`IPED\iped-engine\src\main\java\iped\engine\config\`

#### 6.3 MemoryParser.java
From Horizon Repository:<br>
`Horizon/horizon/parser/MemoryParser.java`<br>
Into Downloaded IPED Repository:<br>
`IPED\iped-parsers\iped-parsers-impl\src\main\java\iped\parsers\misc\`

#### 6.4 MemoryPlugin.java
From Horizon Repository:<br>
`Horizon/horizon/parser/util/MemoryPlugin.java`<br>
Into Downloaded IPED Repository:<br>
`IPED\iped-parsers\iped-parsers-impl\src\main\java\iped\parsers\util\`

#### 6.5 MemoryPluginBase.java
From Horizon Repository:<br>
`Horizon/horizon/parser/util/MemoryPluginBase.java`<br>
Into Downloaded IPED Repository:<br>
`IPED\iped-parsers\iped-parsers-impl\src\main\java\iped\parsers\util\`

### 7. Editing Files

After that, you have to edit some files that are already present into IPED's repository.

#### 7.1 Configuration.java
This snippet must be appended after `configManager.addObject(new AnalysisConfig());` inside the method `loadConfigurables()`.

File to be Edited:<br>
`IPED/iped-engine/src/main/java/iped/engine/config/Configuration.java`
Edit:<br>
```
configManager.addObject(new MemoryAnalysisConfig());
```

#### 7.2 ParserConfig.xml
This snippet must be appended in the tag `<parsers>...</parsers>`

File to be Edited:<br>
`IPED/iped-app/resources/config/conf/ParserConfig.xml`<br>
Edit:<br>
```
<parser class="iped.parsers.misc.MemoryParser"></parser>
```

#### 7.3 CustomSignatures.xml
This snippet must be inserted at the end of the tag body <mime-info>...</mime-info>

File to be Edited:<br>
`IPED/iped-app/resources/config/conf/CustomSignatures.xml`<br>
Edit:<br>
```
<mime-type type="application/x-memory">
    <glob pattern="*.horizon"/>
</mime-type>
```

#### 7.4 CategoriesConfig.json
This snippet must be inserted at the end of the file before the last "]", remember to put a "," after the last entry of file before insert this snippet.

File to be Edited:<br>
`IPED\iped-app\resources\config\conf\CategoriesConfig.json`<br>
Edit:<br>
```
{"name": "Memory Files", "mimes": ["application/x-memory"]}
```

#### 7.5 CategoriesToExpand.txt
This snippet must be inserted at the end of the list of uncommented categories.

File to be Edited:<br>
`IPED/iped-app/resources/config/conf/CategoriesToExpand.txt`<br>
Edit:<br>
```
Memory Files
```

### 8. Compiling IPED

Finally you have to use maven in IntelliJ platform to compile IPED. This will generate a new "release" of IPED with Horizon in it.

![image](https://user-images.githubusercontent.com/42000783/184519206-175f5627-f880-4fea-b508-9ba80a29d0e5.png)

![image](https://user-images.githubusercontent.com/42000783/184519287-ce2cf5ee-9e7c-4932-b06b-288a411ad5ea.png)

### 9. Adding Volatility 3 Symbols

After that, you must to add in `C:\Users\<USER>\AppData\Local\Programs\Python\Python3xx\Lib\site-packages\volatility3\symbols` the symbols that you'll need to work.

### 10. Adding and Activating Horizon Plugins

Finishing, you must to add in `IPED\target\release\plugins\` the jars founded in `Horizon\plugins\` folder present in this repository. So then, you must to activate the plugins that you need, for that edit the file `IPED\target\release\iped-4.x-snapshot\conf\MemoryAnalysisConfig.txt` setting to true the property `EnableMemoryAnalysis` and the plugins as you wish.


