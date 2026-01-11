# How to Add Your Content

## Journals
1. Go to the **Journals** directory.
2. Inside the **"📜 Custom Quick Rules"** folder, add any journals you want. 
3. Everything you place there will automatically appear within **Quick Rules**.

---

## Actors and Items
1. Execute the command: `QuickRules.AddMyContent();`
2. A window will open where you can select folders from your world that contain **Actors** or **Items**.
<p align="center"><img width="800" src="https://github.com/brunocalado/daggerheart-quickrules/blob/main/docs/addcontent1.webp?raw=true"></p>
3. Select the desired folders and click **Build**.
4. All selected Actors and Items will be added to a journal inside the **"📜 Custom Quick Rules"** folder and will be accessible via Quick Rules.
<p align="center"><img width="800" src="https://github.com/brunocalado/daggerheart-quickrules/blob/main/docs/addcontent2.webp?raw=true"></p>

> [!IMPORTANT]
> * **Folder Requirement:** You can only add Actors or Items that are organized inside a folder.
> * **Warning:** Do **not** manually edit the journal **"📜 My Custom Content"**. It is created automatically and will be overwritten if you run the command again.

---

## Permissions
Everything inside the **"📜 Custom Quick Rules"** folder follows standard **Foundry VTT permissions**:

* If content is restricted, your players will not see it in Quick Rules.
* If permission is granted, they will be able to view it.
* When adding content via `AddMyContent`, the system automatically inherits the permissions already set on the source Actors or Items.