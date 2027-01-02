# Security

Some people asked if PZCreator could contain Lumma Stealer. That is a fair question: criminals do use new GitHub pages with a zip download to spread it. Here is what was checked, and how you can check it yourself.

**This is not an independent audit.** The developer did it with an AI assistant that also helps with PZCreator's code. Please do not rely on it alone: scan the file yourself (see below).

## The file that was checked

`PZCreator-0.9.249-release.zip`

SHA-256: `16eeec648123b9feff9883be8721d08d839fc738fd071eec3b14bc0185ff17cc`

GitHub shows this same number next to the download. If your copy has a different one, do not run it.

## What was found

- **No stealer code.** The source was searched for code that reads browser logins, cookies, crypto wallets, Discord or Telegram data, or SSH keys. There is none.
- **It does not start itself with your computer.** It adds no startup entry, scheduled task or service.
- **One internet connection.** It reads `https://pzcreator.com/version.txt` to see if there is a newer version. It sends only its own name and version (as with any website, the server also sees your IP address). Only a version number is accepted back. It never downloads or installs anything. Web pages open only when you click a link.
- **The libraries are the official ones.** The library files were downloaded again from Maven Central, and every class and native file from them in the jar is identical.
- **A recorded run.** Every file, program and connection was recorded while it started on Linux, with fake browser logins, SSH keys and wallet files placed in the home folder. It touched none of them, started no other program, and connected only to pzcreator.com. This covers start-up, not every button.

## Known security problems in libraries (CVEs)

PZCreator uses Assimp to read 3D models. Version 0.9.248 came with Assimp 5.4.3, which has 60 published CVEs. They are bugs, not malware. They matter when you open a 3D model that someone made on purpose to cause harm, also as part of a mod. Thank you to the user who pointed this out.

Fixed in 0.9.249:

- Assimp is now 6.0.5, the newest version that LWJGL offers (LWJGL 3.4.3).
- Most Assimp CVEs are in readers for file types PZCreator does not use. A model file is now checked first: if the inside is not a real `.fbx`, `.glb` or `.x`, Assimp never gets it.
- A `.glb` that tries to read other files from your computer is refused.

- Models that are not part of the game are read by a separate Java process with a limit on time and memory. If a bad file hangs or crashes it, or uses too much memory, that process is ended, its memory is given back, and the file is refused. PZCreator keeps running.

Still open: Assimp 6.0.5 also has published CVEs, and a scanner will still list them. The one known to affect the files PZCreator reads is CVE-2026-134867, where a harmful `.fbx` uses up the memory. There is no fixed version of Assimp yet. A test file made for this CVE was stopped by the separate process. The separate process limits crashes, it is not a full sandbox, so still be careful with models and mods from people you do not know.

The other libraries were updated to their newest versions on 2027-01-01: FlatLaf 3.8.1, RSyntaxTextArea 4.2.1, AutoComplete 4.0.0. The OSV database listed no CVEs for the versions used of FlatLaf, RSyntaxTextArea, AutoComplete, Vineflower and J-Ogg.

## What it does do on your computer

- Keeps its settings, profiles and logs in a folder named `.pzcreator` in your user folder.
- Reads your Project Zomboid files, and reads and writes your mods.
- Starts Steam or the game when you press play, and your file manager when you open a folder.
- Starts a second Java for the built-in decompiler, and one to read 3D models.
- On Windows, looks up where Steam is installed in the registry. It only reads that one value.
- Keeps a log for bug reports: which buttons you click, which windows open, and keys such as Enter, Delete, F1 to F12 and Ctrl shortcuts. It sees only PZCreator's own windows, and letters you type are never saved. The log stays on your computer and is never sent anywhere.
- On Linux, after a crash, looks in the system log for the reason.
- Holds `.dll`, `.so` and `.dylib` files. They belong to LWJGL, Assimp, Draco, GLFW and FlatLaf (3D viewer, gamepads and window look).

## Check it yourself

1. Upload the zip to [VirusTotal](https://www.virustotal.com), which scans it with many antivirus programs.
2. Compare the SHA-256. Windows: `certutil -hashfile PZCreator-0.9.249-release.zip SHA256`. Linux: `sha256sum` and the file name. macOS: `shasum -a 256` and the file name.
3. Open the jar with any Java decompiler. The code is not obfuscated.
4. Run it in a virtual machine or sandbox first.

PZCreator will never ask you to turn off your antivirus. Download it only from this page or from pzcreator.com.
