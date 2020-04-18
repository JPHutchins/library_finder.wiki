### Complete a thorough search
library_finder is intended to be run on the root of drives.
* `library_finder C: --tolerance 50 --html`
  * `--tolerance 50` allows for there to be up to 50 non-target file types (eg not audio) per subfolder before that particular subfolder is discounted as a potential album.  The higher the tolerance the longer library_finder will take to complete.  Default tolerance is 2.
  * `--html` directs the output to an HTML file to be opened with browser rather than printing the results to the terminal.
### Open library_explorer
After library_finder has finished its search it will indicate that it has created an HTML file and will exit.
* Use a file explorer like **Windows Explorer** to navigate to your library_finder install folder.
  * For example, `C:\Program Files\libary_finder`
* Right-click on **library_explorer.html** and select "**Open With >**" and from the drop-down select a browser like **Google Chrome** or **Firefox**.