![image](https://github.com/IvailoManolov/gRPC-Time-Server/assets/55989101/8362a4b5-ff50-47a7-9ba5-ee96cfcfd295)

The whole project (once cloned) will be placed in a folder, chosen by you.

Since the installer is searching for a published project, to gather the dlls, you need to first publish it.

![image](https://github.com/IvailoManolov/gRPC-Time-Server/assets/55989101/80a97cfc-31d7-4f12-9dfa-ce5e244bf1f3)

Command : **"dotnet publish -r win-x64"**

![image](https://github.com/IvailoManolov/gRPC-Time-Server/assets/55989101/3207774e-af83-4901-8e39-2a271ef4538b)


This command will produce a folder. In my case this is the path : "C:\Users\iamma\OneDrive\Desktop\gRPC Time Server\gRPC Time Server\bin\x64\Debug\net6.0\win-x64"

There, we have all of the dlls that are required to be pulled by the Installer.

Once the installer is build, it will gather all of the DLLs and produce the MSI.

![image](https://github.com/IvailoManolov/gRPC-Time-Server/assets/55989101/97362429-5956-40f9-af69-64fdeda40672)


# Running the installer

![image](https://github.com/IvailoManolov/gRPC-Time-Server/assets/55989101/4a0abc88-179b-4cfc-908d-367059acd452)

![image](https://github.com/IvailoManolov/gRPC-Time-Server/assets/55989101/02feca18-b00a-44f1-aa3f-00a16fb79a90)

After that, the TimeServer is installed (64bit) and you can also uninstall it as you would, any other program.

![image](https://github.com/IvailoManolov/gRPC-Time-Server/assets/55989101/924772ea-49c8-493a-958e-4c62b45c92e8)



