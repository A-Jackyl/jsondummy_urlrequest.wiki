## DisplayLoadingScreen()
    Dependencies: local HTML
    Display DOM element - loading screen

## RequestPopularItems()
    Dependencies: URL
    Request JSON data from external URL

        "fetch('https://dummyjson.com/products/1')
        .then(res => res.json())
        .then(console.log);"

    Request only data for key products for the front page (possible to request items by popularity?)

## ConvertExtractedData()
    Dependencies: URL
    Convert data extracted from JSON into display-able metadata
    Apply it into HTML code

## DisplayErrorScreen()
    Dependencies: URL and local HTML
    Detect if data is readable
    If it is unreadable, display error screen from DOM element
    (be sure to refer them back to the site again)

## RemoveLoadingScreen()
    Dependencies: URL and local HTML
    If data is readable and ready to be displayed, the loading screen will be removed
    Data is displayed onto screen through HTML