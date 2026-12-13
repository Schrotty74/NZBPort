# NZBPort userscript for iPhone

[Deutsch](README.de.md)

Download [NZBPort.user.js 0.1.4](https://github.com/Schrotty74/NZBPort/releases/download/v1.0/NZBPort.user.js) from the NZBPort 1.0 release and install it in Safari with the Userscripts extension. The script runs independently of the Mac app. If you have a JSON backup from the previous script, you can import it under **Import / Export** in the script settings and save it.

## What it does

- Tap an NZBlnk to look up the release. With category selection enabled, the script opens the menu after a match and sends the NZB to SABnzbd when you choose a category.
- On NewzBay, select **Download → Send to SABnzbd**. The script uses your NewzBay sign-in in Safari. When automatic detection is on and a matching SABnzbd category is available, it sends the job directly. Otherwise, it opens the category menu.
- In **Indexers**, you can change the search order and disable individual services. In **SABnzbd**, you can set custom title rules and target categories. The standalone word “Complete” counts as a TV series marker, and `UHDBD` counts as a movie marker.
- The script checks each NZB it retrieves and tries the next enabled indexer if the download fails or the NZB is invalid. Choose **Save NZB file** to keep a local copy.
- Add API keys for Treasure Maps, NewzBay, NinjaCentral, DrunkenSlug, NZBFinder or Videothek in the settings. Videothek requires API access and approval for the tool. Exported settings include the API keys, so keep the backup private.
