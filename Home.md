##How to create an executable on Windows 7 to open up your programs##

```
@echo off
cd "C:\Users\jcolby\AppData\Local\Google\Chrome\Application\"
start chrome.exe --profile-directory="Profile 6"
cd "C:\Users\jcolby\AppData\Local\Google\Chrome\Application\"
start chrome.exe --profile-directory="Profile 3"
cd "C:\Program Files (x86)\Git\bin\"
start sh.exe --login -i
cd "C:\Program Files (x86)\Evernote\Evernote\"
start Evernote.exe
cd "C:\Program Files (x86)\Prepros"
start Prepros.exe
cd "C:\Program Files (x86)\Brackets\"
start Brackets.exe
cd "C:\xampp2\"
start xampp-control.exe
cd "C:\Windows\system32\"
start notepad.exe
exit
```