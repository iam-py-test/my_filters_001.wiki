If you use the default firewall on Windows 10 and 11, there is a PowerShell script you can use to add rules from the Malicious Website Blocklist.<br>
**This has been deprecated and is no longer updated**<br>

## How it can be used
First, download the latest version from https://raw.githubusercontent.com/iam-py-test/my_filters_001/main/Alternative%20list%20formats/antimalware_firewall_script.ps1<br>
Then, open PowerShell as admin (this can be done on Windows 10 via _Windows key-X_ and then clicking _Windows PowerShell (Admin)_).
Type `cd ` and then the directory where you saved the script. Then type `.\[the name of the file]`.<br>
If you see this error, then PowerShell is not configured to allow scripts:<br>
![image](https://user-images.githubusercontent.com/84232764/167117086-d059c2af-655f-4067-8d92-ac0163ff4e50.png) <br>
You can type `Get-ExecutionPolicy` to see what the policy is set as:<br>
![image](https://user-images.githubusercontent.com/84232764/167118057-3889782e-1cd8-4ebc-8f50-b5bbf7a5aa60.png) <br>
If you wish to **completely disable** this protection, you can run `Set-ExecutionPolicy -ExecutionPolicy Bypass`:<br>
![image](https://user-images.githubusercontent.com/84232764/167117967-fbcb4c9f-c842-4ff6-b0e4-4acde0769445.png)



