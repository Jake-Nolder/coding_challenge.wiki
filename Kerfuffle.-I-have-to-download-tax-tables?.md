If you are on on this page you are probably wondering why you need to do this. If not skip to the [Tell me how to do this!](https://github.com/Jake-Nolder/coding_challenge/wiki/Kerfuffle.-I-have-to-download-tax-tables%3F#tell-me-how-to-do-it).

## Is this necessary?
Yes it sure is. Most of the tax tables have already been downloaded however there may be changes, updates, revisions, new additions, etc that have been done or added.

In order to keep your package up to date, we recommend speaking with your system administrator to use the following instructions to download the tax tables required. Please be sure to send them this page link and the specific tax tables that you want to use.

***

## Tell me how to do it!
Alrighty, the instruction below assume that you know or are familiar with Google Chrome extensions and have access to the coding_challenge/client/public/tax_tables folder.

1. Open the Extension Management page by navigating to chrome://extensions. 

Please note:
The Extension Management page can also be opened by clicking on the Chrome menu, hovering over More Tools then selecting Extensions.

2. Enable Developer Mode by clicking the toggle switch next to Developer mode.

![Google Image For Loading Custom Chrome Extensions](https://developer.chrome.com/static/images/get_started/load_extension.png)

3. Click the LOAD UNPACKED button and select the extension directory.

Please note: The extension you want to load is located in the coding_challenge/chrome-extension folder.

Ta-da! The extension has been successfully installed. Because no icons were included in the manifest, a generic toolbar icon will be created for the extension.

***

## How do I use it?

<img src="https://github.com/Jake-Nolder/coding_challenge/blob/master/wiki_images/misc_extension_loaded.png" alt="Loaded extension example image" width="500" />

Once you can see this has been loaded on your extensions page similar to above you can go to one of the two pages below ... pick the one that's relevant or choose both if you are unsure. Then click the blue download button at the top-right of the tax table that you require.

<img src="https://github.com/Jake-Nolder/coding_challenge/blob/master/wiki_images/misc_tax_table_download_button.png" alt="Download button example" width="500" />

Current Payroll Year
https://www.ato.gov.au/Rates/Individual-income-tax-rates/

Previous Payroll Years
https://www.ato.gov.au/Rates/Individual-income-tax-for-prior-years/

***

## Where do I put the downloaded file?
Once you have downloaded the tax table file you can go ahead and move this file to its new home. This is the above mentioned coding_challenge/client/public/tax_tables folder. Once the file is snug and mingled with the other friends it is time to restart the server and run payslips till your hearts content.