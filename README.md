This is a standard Visual Studio InteractiveAuto Template where I am trying to get a Blazoorise Layout working interactively.

If you pull this project and run it, it renders properly and interactively the first time. Then if you refresh the page it reverts to static server side rendering (SSR) even though it tries to pull the WASM components from the cache.

Working interactively:
<img width="854" height="509" alt="Start situation with it working" src="https://github.com/user-attachments/assets/844116af-a32f-499b-86ce-a9190275db54" />

No longer:
<img width="851" height="338" alt="After a refresh no longer interactive" src="https://github.com/user-attachments/assets/e1df677e-8795-4331-a538-4d546fccfd53" />

I you remove the blazor-resource-hash using the browser dev window, it will reload fine, which I guess makes sense as it forces a full re-load.

Note it uses a layout derived from the Blazorise Template because this has some interactivity built in, but it doesn't use the Blazorise Template.


