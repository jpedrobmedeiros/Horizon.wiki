!!! EXAMPLES !!!

For a better foundation on building plugins, check out the examples at `Horizon/plugin_examples/` in this repository.

### 1. Configuring IPED

Open IPED and create a New Project.

![image](https://user-images.githubusercontent.com/42000783/190926231-37374b1a-9652-4a71-bc80-ca0fc6a637b1.png)

Configure the project and click to Create.

![image](https://user-images.githubusercontent.com/42000783/190926350-2db3a947-ed40-4bf4-83d0-6fcf4948f1b0.png)

Right Click on src and Left Click on Open Module Settings.

![image](https://user-images.githubusercontent.com/42000783/190926441-10b9f9dd-91ac-4cca-a9cc-1d7aaad1bb26.png)

In the tab Modules click on Dependencies then on plus button and JARs or Directories...

![image](https://user-images.githubusercontent.com/42000783/190926593-a28c902d-a6be-4abc-8bf9-7080ba974845.png)

Select all jars in `IPED\target\release\iped-4.1-snapshot\lib\` folder, then press OK.

![image](https://user-images.githubusercontent.com/42000783/190926655-eaa32794-71cc-449c-b418-55d5ae692fb3.png)

Press OK again to confirm the changes.

![image](https://user-images.githubusercontent.com/42000783/190926789-e0ea4be2-5186-4e0a-b166-eb4892d63134.png)

### 2. Editing the Class File

Right Click on Main File, select Refactor then Rename... option.

![image](https://user-images.githubusercontent.com/42000783/190926913-37b1dfa0-c977-433f-9b79-b6f9cb2dcab0.png)

Rename your plugin class as you wish then click Refactor.

![image](https://user-images.githubusercontent.com/42000783/190926949-92ce1f6e-7ac9-41ac-8f65-ecbd5d0db2f5.png)

Wipe the class body content.

![image](https://user-images.githubusercontent.com/42000783/190927020-d92d0fc6-5e3a-4683-b8ab-124d8b8098f9.png)

Click on the arrow aside Red Bulb then select Implement methods.

![image](https://user-images.githubusercontent.com/42000783/190927053-c2c0ea8b-5557-459b-95cf-8fa5fe57c7d0.png)

Select the two methods and click OK to confirm.

![image](https://user-images.githubusercontent.com/42000783/190927087-8682f816-96e9-491b-a4e4-07b42b3c3aa7.png)

Your class file should be this way.

![image](https://user-images.githubusercontent.com/42000783/190927114-0d005c9f-bdae-40b6-a81f-8ce27ebdb153.png)

In runOS() method body, replace null at the return statement for one of OSystems.{LINUX,MACOS,WINDOWS}.

![image](https://user-images.githubusercontent.com/42000783/190927174-d3689937-b17a-4f70-9876-14158fbec8d0.png)

So then, write the statements of your plugin at the runPlugin() method body.

![image](https://user-images.githubusercontent.com/42000783/190927233-3b4af1af-074b-4aff-9a1a-01bca47a8f98.png)

### 3. Generating a JAR File

Again, Right Click on src and select Open Module Settings.

![image](https://user-images.githubusercontent.com/42000783/190927965-e83e4009-7230-4283-8d94-a66fb8abef56.png)

This time, go to Artifacts tab, click on the plus button then select JAR > Empty.

![image](https://user-images.githubusercontent.com/42000783/190927996-50ad540b-bac9-4f92-93d6-81916f36057f.png)

Rename your JAR file as you wish and double click on 'plugin_name' compile output element at the Available Elements list.

![image](https://user-images.githubusercontent.com/42000783/190928049-02af51c0-474d-4cc2-8304-945ae97db355.png)

Click OK to confirm the changes.

![image](https://user-images.githubusercontent.com/42000783/190928104-3b3bf604-f47f-4736-a219-fb60301fc7b1.png)

Now click on Build top menu and select Build Artifacts...

![image](https://user-images.githubusercontent.com/42000783/190928126-4c3c211d-99d5-4808-a9a8-7a789dc3330d.png)

Select your JAR's file name that you've created and click Build.

![image](https://user-images.githubusercontent.com/42000783/190928176-0c129372-5ca2-4df3-b79f-83406579db46.png)

Now, inside out/artifacts/{your_jar_file_name}/ you can found you JAR file!

![image](https://user-images.githubusercontent.com/42000783/190928212-92a6ed17-ac54-4ec4-a8bc-ad5119f16964.png)

### 4. Installing the Plugin

Go to your JAR folder in your file manager and copy the JAR file.

![image](https://user-images.githubusercontent.com/42000783/190928305-0fe6dabb-0adf-442a-9986-c7e7b5d15f6d.png)

Paste the JAR file in IPED\target\release\plugins\ folder.

![image](https://user-images.githubusercontent.com/42000783/190928285-6ec9e6be-c53e-451e-b923-f69b9c942038.png)

Edit the IPED\target\release\iped-4.x-snapshot\conf\MemoryAnalysisConfig.txt file, adding your plugin class name in the list that corresponds to the system that you've choosed and save the file.

![image](https://user-images.githubusercontent.com/42000783/190928349-b8e41c6b-4d3a-4573-98f8-f855cbbafc8a.png)

Now your plugin is sucessfuly installed!

![image](https://user-images.githubusercontent.com/42000783/190928522-c04f939b-97bd-410e-9aa4-6411138b6d60.png)





