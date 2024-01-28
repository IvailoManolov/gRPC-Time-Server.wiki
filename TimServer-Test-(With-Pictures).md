# TimeServer Test

Once the time server is installed, you will be able to find a folder under C:\ ProgramFiles

![image](https://github.com/IvailoManolov/gRPC-Time-Server/assets/55989101/50dcf9e2-a692-4c5f-9f2e-cc118dce3a88)

Inside, you can run the exe file.

![image](https://github.com/IvailoManolov/gRPC-Time-Server/assets/55989101/2ee090be-aacb-41bc-8ce6-deec44e16d0f)


![image](https://github.com/IvailoManolov/gRPC-Time-Server/assets/55989101/c957e142-43d5-424a-92a8-b637bd1b050a)


# Testing
Currently testing is done through Postman.

![image](https://github.com/IvailoManolov/gRPC-Time-Server/assets/55989101/3d309ddd-aed6-4322-a12c-fb60517d5bcd)

Here, you can query (http://localhost:5000) that you can log the currentTime. You will not be able to run the QueryTimeDatabase procedure, until you switch to https.

![image](https://github.com/IvailoManolov/gRPC-Time-Server/assets/55989101/78f10cad-8e6a-4085-a69a-34ad4efcc95e)

![image](https://github.com/IvailoManolov/gRPC-Time-Server/assets/55989101/449d4dda-7f10-4683-9b59-bdbbd707df92)

But you will be able to do that, once you switch to https:

![image](https://github.com/IvailoManolov/gRPC-Time-Server/assets/55989101/9a0b39b3-f2ef-4dfb-970a-5f7a570d840f)


# NOTE
The server is allowing for a custom certificate initialization. Not only the integrated certificate that comes when the build is ready.
