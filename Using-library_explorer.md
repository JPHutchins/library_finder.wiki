### Complete a thorough search
library_finder is intended to be run on the root of drives.
* `library_finder C: --tolerance 50 --html`
  * `--tolerance 50` allows for there to be up to 50 non-target file types (eg not audio) before the folder is discounted as a potential album.  The higher the tolerance the longer library_finder will take to complete.  Default tolerance is 2.
  * `--html` directs the output to an HTML file to be opened with browser rather than printing the results to the terminal.
### Open library_explorer
Any library_finder command with the `--html` flag will create a a library_explorer.html file intended to be opened with an internet browser like Chrome or Firefox.
After library_finder has finished its search it will indicate that it has created an html file and will exit.
* Using a file explorer like Windows Explorer to navigate to your library_finder install folder.
  * For example, `C:\Program Files\libary_finder`
* Right-click on library_finder.html and select "Open With >" and from the drop-down select a browser like Google Chrome or Firefox.