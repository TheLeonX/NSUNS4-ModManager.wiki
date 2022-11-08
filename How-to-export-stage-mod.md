First of all you need to get StageInfo.bin.xfbin file. Open it with StageInfo Editor and select stage which you want to export:
![image](https://user-images.githubusercontent.com/92672927/200576696-ceceb013-ddd0-4411-a2fb-7021058c38c1.png)

In case if you want to edit stage from stage select menu, just pick any of this stage and it will replace exist stage, otherwise if you want to add new stage to roster, you need to pick stage which aren't in free battle stage select menu. 

When you picked stage, press on "Export stage" button in menu tab and select folder where you want to store stage mod. It will create mod folder for it, so you don't really need to mess with it. 

When you exported stage, open folder where you saved your stage:

![image](https://user-images.githubusercontent.com/92672927/200577154-1d33b349-253b-4a41-90cc-125c0609540c.png)
![image](https://user-images.githubusercontent.com/92672927/200577170-02c916fc-11eb-4901-a36f-110282104c7d.png)

Change information in Description.txt, Author.txt and change icon for your mod (it will be used for mod manager view).

After that, you need to open folder with actual stage and find BGM_ID.txt. This txt file stored ID of BGM for your future stage. If you want to check some BGMs, you need to extract adx2.cpk in game assets and get BGM.awb and BGM.acb files and open them with [ACE Editor](https://github.com/LazyBone152/ACE).
With that tool, you will be able to see IDs for BGMs so you can check them. 

**In case if you want to add new BGMs, you need to edit this files with ACE Editor and pack this files in .CPK archive, then just store this cpk file in moddingAPI folder in your stage mod folder:**

![image](https://user-images.githubusercontent.com/92672927/200577976-a093ca1f-bac1-48b7-a3eb-eb0a454cfcf9.png)

Also, you need to edit stageMessage.txt file. It was used for names in stage select menu!
And for big preview of stage you need to change stage_tex.png:

![image](https://user-images.githubusercontent.com/92672927/200578197-c2e7858f-7274-4867-8e8d-0bf2fbde37de.png)


For getting work stage in mod manager, you need to add icon for stage select menu (otherwise stage will not work).
For that, you need to get [XFBIN Parser](https://github.com/SutandoTsukai181/xfbin_lib/releases),[sample](https://drive.google.com/file/d/1EP5LuJFnLJL5E4ydNGjhLzbxDQKHeFb4/view?usp=share_link) for icon and [file](https://drive.google.com/file/d/1C9E3h27RO3PVPqVoeugr7zWHwGg2m0IN/view?usp=share_link), where you will save your icon.

For icon, you need to edit it in Photoshop/Paint.net and save it in DDS Extension (just any format, but DDS extension).
When you will get you icon in DDS extension, drag and drop base file (aka stagesel_image_STAGE_CATHEDRAL.xfbin file) on xfbin_parser.exe
It will unpack all data from it. Find this files:

![image](https://user-images.githubusercontent.com/92672927/200580168-0a762a46-bd68-431b-b5b7-0387572b9934.png)

Open **stagesel_image_STAGE_CATHEDRAL.binary** file and open your new DDS texture in HxD or any other hex editor:
Copy paste all data from your new texture and paste itin **stagesel_image_STAGE_CATHEDRAL.binary** file where "DDS" string starts like that:

![image](https://user-images.githubusercontent.com/92672927/200580671-17a56f72-1a98-48fd-b87f-eb04d8301c5b.png)

Now you need to find length of your texture. Select whole data in your texture with hex editor and wind length value. In my case it has 0x1970 length:

![image](https://user-images.githubusercontent.com/92672927/200580996-4c180cdf-fa7b-4187-aebe-f485b0484f57.png)

Back to your edited **stagesel_image_STAGE_CATHEDRAL.binary** file and put your length in 1st 4 bytes:

![image](https://user-images.githubusercontent.com/92672927/200581162-f595f51b-4b7f-44d7-ad05-35b5912a94d3.png)

Now you can save file. Rename your file into name of exported stage (for example, in this tutorial you can see i messed with STAGE_TEST_01, that means im gonna rename file into **stagesel_image_STAGE_TEST_01.binary**:

![image](https://user-images.githubusercontent.com/92672927/200581602-7069908b-585e-4e87-921a-026fb6257c3d.png)

Now you have to edit _page.json file. Open that file in Notepad++ and rename all "STAGE_CATHEDRAL" on name of your stage (in my case, it's "STAGE_TEST_01"):

![image](https://user-images.githubusercontent.com/92672927/200581833-894ce6aa-0860-44ba-ade8-da6ea7feab38.png)

![image](https://user-images.githubusercontent.com/92672927/200581865-99c42953-64a2-49d1-9d5e-71c19679fe4e.png)

Save file and then, rename folder from **[000] stagesel_image_STAGE_CATHEDRAL (nuccChunkBinary)** to new name (in my case, like **[000] stagesel_image_STAGE_TEST (nuccChunkBinary)**.
Don't forget to rename stagesel_image_STAGE_CATHEDRAL folder on your new name (in my case, like **stagesel_image_STAGE_TEST_01**):

![image](https://user-images.githubusercontent.com/92672927/200582218-27e65d9b-65ce-4584-b49d-567438f862bc.png)

Now you can drag and drop this folder into xfbin_parser.exe and it will create new file which you can use for stage select menu.
But you need to pack it.

Create new directory like that: (random name)/data/ui/flash/OTHER/stagesel. And put here your new file:
![image](https://user-images.githubusercontent.com/92672927/200582539-9c0eddef-1c2b-497b-8881-2226005d9fc6.png)

Download [YaCPKTool](https://github.com/Brolijah/YACpkTool/releases/tag/v1.1b), extract it. Drag and drop your folder with random name into YaCPKTool.exe and it will create for you new CPK archive. 
Put this archive into stage mod folder in moddingapi/mods/(name of your stage) like that:
![image](https://user-images.githubusercontent.com/92672927/200582978-c061b7d3-de61-4d47-8548-46459b0bd64c.png)

For that cpk archive you also need to create extra file. Open hex editor and make new file. Put in that file bytes like that:
![image](https://user-images.githubusercontent.com/92672927/200583156-b39948e6-fa7d-4dd4-8a58-163ee75b7b41.png)

Where 0x20 is priority value for loading, but you can use any value there. Save that file as name of cpk and add ".info" at the end of name, like that:
![image](https://user-images.githubusercontent.com/92672927/200583364-6f69a899-ffbf-4a3a-8f21-a59b515c8787.png)


Now your mod is ready for mod manager. Pack your mod folder into ZIP archive (and if you want, you can rename .ZIP extension to .NUS4 extension, so it would give less confusion for new users of mod manager, lmao)

