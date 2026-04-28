## Steps to copy command/text **to** the Guacamole virtual machine browser

### All system users

For most users, copying commands from GitHub is straightforward. Use the clipboard icon on the right-hand side of a command block, as shown below:

<img width="108" height="83" alt="Screenshot 2026-04-20 at 10 31 29" src="https://github.com/user-attachments/assets/484d947a-fecd-462a-a2a1-671aad683ef4" />

After clicking the icon, it will change to indicate the content has been copied:

<img width="143" height="98" alt="Screenshot 2026-04-20 at 10 32 00" src="https://github.com/user-attachments/assets/71e11789-8960-4419-906d-f0746bf297fc" />


You can then paste the copied command or text into the terminal by **right-clicking** inside the Guacamole session.


For example, try the command below:
```console
cd /home/train/Pre_meet && ll
```


#### :warning: Note for Windows users:
Copying multi-line commands from GitHub may introduce extra blank lines in Guacamole, which breaks commands using `\` line continuation.  
Please use the **single-line commands** provided under **"Windows users"** sections.


***


### Mac users:

From Host :	First copy the command/text, `Cmd + C`

Guacamole :	Open Clipboard, `Ctrl + Shift + Cmd` (you should see the copied content in the Clipboard. If not, please copy again)

Guacamole :	Close Clipboard, `Ctrl + Shift + Cmd`

Guacamole :	`Right-click` to paste the command/text

***

### Windows users:

From Host :	First copy the command/text, `Ctrl + C`

Guacamole :	Open Clipboard, `Ctrl + Shift + Alt` (you should see the copied content in the Clipboard. If not, please paste what you have copied inside the `Clipboard` area, `Ctrl + V` and copy again `Ctrl + C` from the `Clipboard` what you have just pasted)

Guacamole :	Close Clipboard, `Ctrl + Shift + Alt`

Guacamole :	`Right-click` to paste the command/text

***

### Ubuntu users:

From Host :	First copy the command/text, `Ctrl + C`

Guacamole :	Open Clipboard, `Ctrl + Shift + Alt` (you should see the copied content in the Clipboard. If not, please paste what you have copied inside the `Clipboard` area, `Ctrl + V` and copy again `Ctrl + C` from the `Clipboard` what you have just pasted)

Guacamole :	Close Clipboard, `Ctrl + Shift + Alt`

Guacamole :	`Right-click` OR `Ctrl + Shift + V` to paste the command/text

***

## Steps to copy command/text **within** the Guacamole virtual machine browser

### Mac/Windows/Ubuntu users:

Guacamole :	Drag across the command/text (it is now copied to the Clipboard)

Guacamole :	`Right-click` to paste the command/text

***

## How to clear the Guacamole Browser Cache

If you encounter issues pasting commands into the Guacamole terminal, clearing the site-specific browser cache often resolves the problem. Follow these steps to clear the data for the Guacamole URL without affecting your other browser tabs.

### Step-by-Step Instructions

#### 1. Open Site Settings
Click the **tune/options icon** located immediately to the left of the URL in your browser address bar.

![Options icon](https://github.com/user-attachments/assets/88943275-64fd-470c-ad02-3dc69d69c42a)

*Refer to the red box in the image below for the exact location:*

![Address bar highlighting site settings](https://github.com/user-attachments/assets/f22023a8-ed13-4021-a2f2-f8a80e49793b)

#### 2. Access Site Data
From the dropdown menu, select **Cookies and site data**.

![Cookies and site data menu option](https://github.com/user-attachments/assets/b13f0fb0-d3d2-454a-a75b-7ceb0bfdc049)

#### 3. Manage On-Device Data
Click on **Manage on-device site data**.

![Manage on-device site data option](https://github.com/user-attachments/assets/8357529f-1be9-484b-ae1e-a402d18dcc2b)

#### 4. Delete Stored Data
Click the **trash bin icon** next to the site entries. If multiple entries exist for the domain, delete all of them.

![Deleting site data entries](https://github.com/user-attachments/assets/86748f30-9489-423d-b098-91f64210dca7)

### :warning: Final Step
After completing these steps, **close the current browser tab**. Open a new tab and navigate back to your Guacamole instance. Clipboard functionality should now be restored.


