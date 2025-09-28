>>>>>>             MassModz            <<<<<<
>>>>>>   SpotX -Spotify for Windows-   <<<<<<
>>>>>>    v1.2.18.999.g9b38fc27-20     <<<<<<
>>>>>>        Spicetify v2.30.0        <<<<<<
>>>>>>      Spicetify Marketplace      <<<<<<


Ok here it is... The cream of the crop of all Spotify's in existence for Windows. You wanna customize Spotify your way? No problem!
Perfectly crafted for all of you music enthusiasts! You want it all? Here is EVERYTHING you could want, and MORE! 

It's my hope to bring joy to people that love listening to music as much as I do, without having to pay every month for it. 
I have enough bills to pay as it is! I'm sure my fellow pirates know exactly what I'm saying!

SpotX is a modified version of the official Spotify client. Designed for unlimited evaluation/Premium use with no ads. 
Spicetify is a tweak that enables a vast selection of customizable options via the Spicetify Marketplace - everything is free/open source. 
You need to make/use a Spotify account to use with this.


Whats Included:
- Modified Spotify for Windows v1.2.18.999.g9b38fc27-20 (SpotX) - Latest as of 9.10.2023 (last version that supports the funny progress bar).
- DevTools
- PowerShell
- ncs-visualizer
- Spicetify v2.30.0 as of 1.19.23 
- Spicetify Marketplace
- README


*** BEFORE INSTALLING I RECOMMEND DISABLING YOUR AV/MALWARE PROGRAMS AS IT MIGHT RETURN A FALSE POSITIVE! RE-ENABLE AFTER INSTALLING. ***

*** EXTRACT TO FOLDER ON DESKTOP FIRST BEFORE INSTALLING. ***



:: Instructions ::


>>>>>>>   To Install the latest SpotX Spotify    <<<<<<<

1. Uninstall Spotify completely from your computer if you have it installed. (Add or Remove Program - Uninstall Spotify)

2. Right Click "Spotify Install" and choose Run as Administrator, it will download and install Spotify v1.2.18.999.g9b38fc27-20 (SpotX) client automatically.

3. When it's done installing it should prompt you with "Log in" or "Sign up free", pick whichever one suits you.

You'll notice it has a funny/cool progress bar icon when playing music :D 




>>>>>>>   To Install Spicetify   <<<<<<<

1. Double Click "PowerShell-7.3.4-win-x64", it may take a minute to prompt to install - be patient. 
Click Next, install to default location, click Next. Click Next again (don't uncheck or check anything), next step uncheck Enable updating & uncheck Use Microsoft Update. Click Next, Then Install. It might take a minute to install. Tick Launch PowerShell box, then click Finish. A prompt box should appear. If it doesn't, look for PowerShell and open it.

2. Copy the text below (with no spaces) then in the prompt box press Ctrl + V, it should paste exactly as shown below:


iwr -useb https://raw.githubusercontent.com/spicetify/spicetify-cli/master/install.ps1 | iex


3. Press Enter. It will install Spicetify Marketplace. All should say OK. Be patient as it might take a minute to finish.

4. Copy the text below (with no spaces) then in the prompt box press Ctrl + V, it should paste exactly as shown below:


iwr -useb https://raw.githubusercontent.com/spicetify/spicetify-marketplace/main/resources/install.ps1 | iex


Press Enter. It will install Spicetify Marketplace. This will also take a minute, be patient.

5. Double Click the Spotify icon on your desktop to open Spotify (SpotX), if it isn't already open.

6. On the left hand top panel you should see Marketplace, click it. Navigate to "Themes", find "Blossom" or "Comfy", then click the install tab at the bottom to install. It will automatically switch to that theme. (Comfy Theme in the screenshots)

7. Navigate to: Marketplace > Extensions > Spicetify-Hide-Podcasts > Install > Reload Now.
                Marketplace > Extensions > Play On YouTube > Install > Reload Now.
                Marketplace > Extensions > Volume Percentage > Install > Reload Now.


Those are my personal favorites, however you can customize it however you personally like with whatever you want. Endless themes to choose from. The Blossom theme is visually appealing because when you scroll it has the blur gradient on top which is a nice clean touch. Also, when clicking something with this theme the movement is very nice. Blossom is a win for a theme. Try it.




>>>>>>>   To Install NCS Visualizer   <<<<<<<

Open the Spicetify config directory by running "spicetify config-dir" in the PowerShell terminal
Navigate to CustomApps and copy/paste the ncs-visualizer folder into that directory (e.g. This PC > (C:) > Users > COMPUTER NAME > AppData > Roaming > spicetify > CustomApps) You should see a folder named marketplace already in the CustomApps folder.
Add the app to the Spicetify config by running "spicetify config custom_apps ncs-visualizer" in the PowerShell terminal
Re-apply Spicetify by running "spicetify apply" in the PowerShell terminal

Open the Spicetify config directory by running "spicetify config-dir" in the PowerShell terminal
Re-apply Spicetify by running "spicetify apply" in the PowerShell terminal




>>>>>>>   To Install Developer Tools   <<<<<<<

1. Right Click "DevTools", Run as Administrator. It should close and re-open Spotify, congratulations developer tools are added to your options. (You might need to redo this step each time you close Spotify).




>>>>>>>   IF YOU HAVE A PROBLEM AND NEED TO UNINSTALL/REINSTALL SPICETIFY   <<<<<<<

1. Open PowerShell 
2. CTRL+C or copy text below (with no spaces) then in the prompt box press Ctrl + V, it should paste exactly as shown below:

spicetify restore
rmdir -r -fo $env:APPDATA\spicetify
rmdir -r -fo $env:LOCALAPPDATA\spicetify

Press Enter - it will remove Spicetify completely - Leaving only Spotify (SpotX) installed. To re-install follow the steps above same as before.




IF YOU LIKE THIS RELEASE, PLEASE LEAVE A COMMENT ON TGx! 

My recommendation to anyone: Search for and listen to La Boquilla (Dixone remix), Third Eye (Morten Granau + Emok).

Credits: FC Portables, Hal47, wepiotrek, asd9176506911298, honigbrai, jinoo2005609, romefalls, bzzrak, EDM115, MassModz, va1dee, adrianbiro.
