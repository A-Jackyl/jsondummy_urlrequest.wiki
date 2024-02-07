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

## RemoveLoadingScreen()
    Dependencies: URL and local HTML
    Check if data is readable
    Remove DOM element - loading screen
    if readable,
    Display data onto screen through HTML
    if not,
    Show error message