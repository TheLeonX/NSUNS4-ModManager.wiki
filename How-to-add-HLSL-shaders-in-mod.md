Well, for extracting HLSL shader from nuccMaterial_dx11.nsh file, you need to copy paste in new file vertex and pixel shaders (with their name) like that:
![image](https://user-images.githubusercontent.com/92672927/198893715-f494483f-bcc4-4c15-b5c9-8c18c5612293.png)

1st DXBC is vertex shader
2nd DXBC is pixel shader 

(pixel shaders doesnt have shader name, so it's easier to understand which one is which)

Named file should have .hlsl extension and it can be stored anywhere in mod (you can create specific folder for it and call it like "shaders"):

![image](https://user-images.githubusercontent.com/92672927/198893796-2c42fe62-1ada-4570-af54-6bdc4493a2b1.png)
![image](https://user-images.githubusercontent.com/92672927/198893804-8e438e01-89ea-412e-a4f9-e627bbdb1736.png)

There is [example](https://drive.google.com/file/d/17mJmTGt5kIpZp0M-0WcUQhxWDeTKiHFk/view?usp=share_link) of shader and how it should look.