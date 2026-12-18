# Vivaldi Style

Adds more transparency and color gradients to vivaldi tabs to optimize them visually for background images and still not loose the ability to see which tabs are hibernated and which are selected.

![image](https://github.com/user-attachments/assets/d0e3008f-722a-44f1-b317-78762f376005)

Stock vivaldi with a standard background image for comparison:

![image](https://github.com/user-attachments/assets/676776e6-2f22-42e7-9d0b-3efb472e89b8)

### Installation

1. **Enable Custom CSS Modification:**

   - Navigate to `vivaldi://experiments/` in the Vivaldi browser.
   - Enable "Allow CSS modifications."

2. **Configure Custom UI Modifications:**

   - Go to `vivaldi://settings` and click on "Appearance."
   - Under "CUSTOM UI MODIFICATIONS," select the folder where you cloned the repository.

3. **Restart Your Browser:**
   - Type `vivaldi://restart` in the address bar to restart your browser to apply the changes.
  
4. **Add Theme:**
   - In `vivaldi:settings/themes/` click `Import Theme...` and import `customDark.zip` from this repo.

#### Optional

- **Install Extension**
  - Go to `vivaldi:extensions`
  - Enable developer mode
  - Drag the `Extension` folder into the tab
  - Includes a Twitter/X split-image merger: posts with 2+ photos get a 🔗 button (hover for controls, ↔ toggles horizontal/grid when 4 images)
- **Page Actions**
  - Copy action css to `%LocalAppData%\Vivaldi\Application\${CurrentVivaldiVersion}\resources\vivaldi\user_files` / equivalent linux path
  - Yes, you have to do this every update :)
- **uBlock origin**
  - Copy into settings
