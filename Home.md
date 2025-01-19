# Create the Dockerfile

References:
* https://learn.microsoft.com/en-us/dotnet/core/docker/build-container?tabs=windows&pivots=dotnet-9-0
* https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu-install?tabs=dotnet9&pivots=os-linux-ubuntu-2404
* https://github.com/tkanos/dotnetCoreWebApiDocker
* https://github.com/BorisWilhelms/create-dotnet-devcert

## Troubleshooting

![Screenshot 2025-01-19 150512](https://github.com/user-attachments/assets/3a895e58-9147-4067-a627-0c3660ce39b4)
* Make sure that "WebhookApi.dll" is the file in your \bin\Debug\net9.0 folder
```
ENTRYPOINT ["dotnet", "WebhookApi.dll"]`
```
not
```
```
ENTRYPOINT ["dotnet", "Dotnet.Docker.dll"]`
```
