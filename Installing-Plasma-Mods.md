# Setup Plasma for Modding
<ol>
<li>Make sure you have plasma installed on your computer</li>
<li>Download [Unity Mod Manager](https://www.dropbox.com/s/wz8x8e4onjdfdbm/UnityModManager.zip?dl=1) ([Repository](https://github.com/newman55/unity-mod-manager))</li>
<li>Unzip the download into any folder and replace `UnityModManagerConfigLocal.xml` with [this file](https://cdn.discordapp.com/attachments/1027680408210513990/1029487885537259560/UnityModManagerConfigLocal.xml) or if you already have settings in that file you can add:
` 	<GameInfo Name="Plasma Demo">`
		`<Folder>Plasma Demo</Folder>`
		`<ModsDirectory>Mods</ModsDirectory>`
		`<ModInfo>Info.json</ModInfo>`
		`<GameExe>Plasma.exe</GameExe>`
		`<EntryPoint>[UnityEngine.UI.dll]UnityEngine.EventSystems.EventSystem.cctor:After</EntryPoint>`
		`<StartingPoint>[Assembly-CSharp.dll]Visor.Visor.Awake:Before</StartingPoint>`
		`<UIStartingPoint>[Assembly-CSharp.dll]Visor.Visor.Awake:After</UIStartingPoint>`
		`<GameVersionPoint>[Assembly-CSharp.dll]Plasma.localBuild</GameVersionPoint>`
		`<Comment>created by Cit#7971 before release</Comment>`
	`</GameInfo>`
To `UnityModManagerConfigLocal.xml`</li>
<li>Run `UnityModManager.exe`</li>
<li>Set the game to be "Plasma Demo" and the folder to be the folder of the game if it doesn't automatically find it and **make sure to select Assembly as the installation method**![image](https://user-images.githubusercontent.com/15696741/195190812-fe5f3f94-ec05-4480-83a4-b8ed35c77c6d.png)</li>
<li>Press the Install button on the top to install the the mod manager</li>

