# Create the Dockerfile

References:
* https://learn.microsoft.com/en-us/dotnet/core/docker/build-container?tabs=windows&pivots=dotnet-9-0
* https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu-install?tabs=dotnet9&pivots=os-linux-ubuntu-2404
* https://github.com/tkanos/dotnetCoreWebApiDocker

## Build and run Project in Windows using Visual Studio Code
```
dotnet build
dotnet run
```

## Build and run image in ubuntu
Using Proxmox VM Id 104 (ubuntu-plex-server).

Run the following command to install sdk and runtime

See https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu-install?tabs=dotnet9&pivots=os-linux-ubuntu-2404
```
sudo add-apt-repository ppa:dotnet/backports
sudo apt-get update && \
  sudo apt-get install -y dotnet-sdk-9.0
sudo apt-get update && \
  sudo apt-get install -y aspnetcore-runtime-9.0
```
To check what sdk and runtime are installed
```
dotnet --list-sdks
dotnet --list-runtimes
```

You should have the same install sdk and runtime as below

![Screenshot 2025-01-19 151842](https://github.com/user-attachments/assets/c401403d-bc63-4b71-a454-68f0dffd0f7a)

Create a self signed certificate for .NET Core development in Ubuntu.
* https://github.com/BorisWilhelms/create-dotnet-devcert
* https://github.com/BorisWilhelms/create-dotnet-devcert

Do not skip this step to avoid issues accessing the application using https.
```
sudo apt install libnss3-tools
./scripts/ubuntu-create-dotnet-devcert
```

From your home directory, clone the project from github. In the project's root directory run
```
mkdir src
cd src
git clone https://github.com/ejbaling/WebhookApi.git
git pull
sudo docker build -t webhookapi-image -f Dockerfile .
sudo docker run -d -p 5133:8080 --name core-webhookapi webhookapi-image
```
Note: Set remote url if you are always being asked of your git credentials
```
git remote set-url origin git@github.com:CoderSaty/FirstProjects.git
```

Enter the following URL to check that it is working
```
http://10.0.0.121:5133/weatherforecast
```

Note: .NET Core project port when run in ubuntu is always 8080.

## Pushing and Pulling to and from Docker Hub - Pushing and Pulling to and from Docker Hub
Login to your Docker Hub web account

Create a new repository (DO NOT SKIP THIS STEP)
```
sudo docker login --username=yourhubusername
sudo docker tag local-image:latest your-username/repository-name:latest
sudo docker push repository-name:latest
```

Pull and run image in image in background
```
sudo docker pull your-username/repository-name:latest
sudo docker run -d -p 5133:8080 --name core-webhookapi your-username/repository-name:latest
```

Enter the following URL to check that it is working
```
http://10.0.0.121:5133/weatherforecast
```

## To remove container and docker image
```
sudo docker stop core-webhookapi
sudo docker remove core-webhookapi
sudo docker rmi webhookapi-image
```

##RabbitMQ Interactive mode fix
```
sudo docker-compose up --build -d
```

## Check Docker Container Logs
```
sudo docker logs <container-name>
```

## Docker build cleanup command
Run this command from time to time as it could quickly make your system out of disk space
```
sudo docker system df
sudo docker build prune
```
Other commands to free up space
```
sudo docker container prune
sudo docker image prune
sudo docker system prune -a (will prune everything)
```

## docker-compose.yaml file
If the the user that is configured to run the image is not a root user then follow the following steps
* Create the "logs" directory in the directory where you are running the docker-compose
* Execute `chmod 777 logs`
* Ensure that the volume mapping is correct `- ./logs:/logs`

## Troubleshooting

![Screenshot 2025-01-19 150512](https://github.com/user-attachments/assets/3a895e58-9147-4067-a627-0c3660ce39b4)
* Make sure that "WebhookApi.dll" is the file in your \bin\Debug\net9.0 folder
```
ENTRYPOINT ["dotnet", "WebhookApi.dll"]`
```
not
```
ENTRYPOINT ["dotnet", "Dotnet.Docker.dll"]`
```

## Add Unit Test to the project
* https://www.c-sharpcorner.com/article/the-ultimate-guide-to-writing-nunit-unit-tests-in-net-9/
* https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-with-dotnet-test

## sonarqube
In your project's root directory run
```
dotnet tool install --global dotnet-sonarscanner
```
Execute the Scanner

Running a SonarQube analysis is straightforward. You just need to execute the following commands at the root of your solution.
```
dotnet sonarscanner begin /k:"WebhookApi" /d:sonar.host.url="https://your-server.your-domain.ts.net"  /d:sonar.token="your-token"

dotnet build

dotnet sonarscanner end /d:sonar.token="your-token"
```

If you are having issues with the following
![Screenshot 2025-01-20 210423](https://github.com/user-attachments/assets/2e1e6490-7f49-4ed9-a7f6-c50a13e6f5f7)

Then remove
```
<PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.11.1" />
```
from the project file that causes it (e.g. NUnitExample.Tests.csproj)
