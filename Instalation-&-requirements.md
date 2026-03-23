# Minimum Requirements for playing in singleplayer:

- Intel i5 12450

- 12 GB of ram

- Win11 or anything that supports jdk 21 from adoptium

- you can do 40+ gb on a nvme, what matters is that you can have both storage for the OS and storage for the singleplayer world

- any graphics card that performs good or if you're too broke for an nvidia/radeon/arc, you can do integrated graphics, js use smth recent if ur doing integrated graphics



# Minimum requirements for selfhosting:

- same as the minimum requirements for singleplayer but instead of 12gb ram its 16gb ram



## Installation steps for selfhosting (for Windows 11)
1. Download and install CPU-Z and HWMonitor (for checking specs + temps)
1. Open the apps, and make sure that your processor meets the minimum requirements if it doesn't meet the minimum requirements, continue, idc, js make it work, but beware of performance in the server going down
1. After checking that your device at LEAST meets the minumum requirements
1. Go to http://files.minecraftforge.net/net/minecraftforge/forge/index_1.20.1.html and make sure you search for 47.4.10
1. Open the .jar file and select server section and select for the folder YOU want to use
1. Select "OK"
1. Wait until it finishes
1. Use "run.bat"
1. Open "EULA.txt" and modify the 3rd line from "eula=false" to "eula=true"
1. Add the mods to the "mods" folder and if you wish, modify server.properties so you can set certain configurations
1. Do whatever the fuck you want now, cuz from now? You can modify the mod configs, server configs, and all, and make sure you installed the clientside version of the modpack so you can enter the server, and yes, you'll have to use localhost:(port you placed at server.properties) or any method you want, but if you're hosting AND playing in the same device? Just use Localhost method, and if YOU want someone to join the server? There are various methods, some are static IPs, some are port forwarding, whatever, just do what works best for you

## Installation steps for selfhosting in an Alpine Linux WSL container (Win11 host)
1. Do the same process as the windows selfhosting steps
1. After you do that, install the WSL container (skip this if you have installed it already)
1. Open 1 tab of the WSL instance (\\wsl.localhost\ or \\wsl.localhost\Alpine\) and the other with the server files
1. Drag n' drop the files of the server you done in Windows
1. Open the WSL settings (If you can, make/modify a file called .wslconfig, but whatever)
1. Modify both "Memory Size" and "Swap Size" to 13312 (it works for me, js do the way you want if it doesn't work for you)
1. Disable "Hyper-V Firewall"
1. Open a pwsh7 or legacy pwsh terminal as admin (It will be super useful for the networking part)
1. Run `alpine config --default-user root` (It will be useful for package management)
1. After you drag n' drop the files into the directory (inside WSL) that you want, just cd to the directory
1. Inside the WSL terminal, kill it and start another one
1. Use cd (alias for "change directory") to enter the directory where the files are at
1. Run `chmod +x run.sh` so the run.sh can be used for running the server
## WARNING!!
**From the 13th step I assume you done static IPs or something!!**

14. In the WSL settings app, open it, disable the option called "Hyper-V Firewall" and set networking mode as "Mirrorred"
15. In the terminal, execute "apk add openjdk17-jdk" and "apk add "openjdk17"
16. Execute the run.sh via running the command "./run.sh"

## Installation steps for selfhosting in an Alpine Linux WSL container (Win11 host) but we use arclight (yes, that unstable server type)
1. Do all the steps in the native forge steps for the alpine linux WSL container
1. Drag n' Drop the latest snapshot of Arclight, Trials version (you can get it from the official github or the website)
1. Change the filename of the Arclight .jar, to something simple (eg: air.jar)
1. Delete the original run.bat of doing the past steps
1. Run "chmod +x (nameofyourjar)"
1. Run "java (jvm args of your choice) -jar (nameofthe.jar)
1. Make a file named "run.bat"
1. In the terminal run "apk add bash"
1. (OPTIONAL) use the same run.bat code as me:

```java \
  -Xmx6G \
  -XX:MaxDirectMemorySize=3G \
  -XX:+UnlockExperimentalVMOptions \
  -XX:+UseG1GC \
  -XX:G1NewSizePercent=20 \
  -XX:G1ReservePercent=20 \
  -XX:MaxGCPauseMillis=50 \
  -XX:G1HeapRegionSize=16M \
  -Djava.net.preferIPv4Stack=true \
  -XX:+ExplicitGCInvokesConcurrent \
  -jar air.jar \
  nogui
```
1. Run "chmod +x run.bat"  
1. Please don't use servercore on this kind of servers with the modlist 🥀 

### *OPTIONAL*
Use the same JVM args I used for making this modpack, it works like a charm.
[user_jvm_args.txt](https://github.com/user-attachments/files/25474913/user_jvm_args.txt)
also, a small warning, if YOU have an older CPU that is 8 or 4 thread one, lower the -XX:ConcGCThreads and -XX:ParallelGCThreads

*[POSTDATA]*

Why didn't I mention abt installing forge? cuz why tf would YOU install a modpack WITHOUT installing the modloader? there's yt tutorials for installing modloaders for mc anyway