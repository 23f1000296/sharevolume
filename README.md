# SEC Entity Common Stock Shares Outstanding Viewer

This project provides a single-file, responsive HTML application to view the number of common stock shares outstanding for a given company, fetching data directly from the U.S. Securities and Exchange Commission (SEC) EDGAR API.

## Features

*   **Dynamic Data Fetching**: Retrieves `EntityCommonStockSharesOutstanding` data for a specified CIK (Central Index Key).
*   **Max/Min Values**: Highlights the maximum and minimum share counts for fiscal years after 2020.
*   **Responsive Design**: Built with Tailwind CSS for a modern, mobile-friendly interface.
*   **Client-side Updates**: Updates content without a full page reload when a CIK is provided via a URL parameter.

## Usage

To use this application, simply open `index.html` in your web browser.

### Default View (Autodesk)

Upon opening `index.html` without any parameters, it will default to displaying data for Autodesk, Inc. (CIK: 0000769397).

### Custom CIK

You can view data for any other publicly traded company by appending a `CIK` parameter to the URL. For example:

`index.html?CIK=0001018724`

Replace `0001018724` with the 10-digit CIK of the company you wish to view.

## Data Source

Data is fetched from the SEC EDGAR API:
`https://data.sec.gov/api/xbrl/companyconcept/CIK{CIK_NUMBER}/dei/EntityCommonStockSharesOutstanding.json`

**Important Note on User-Agent**: When accessing the SEC API, it is crucial to set a descriptive `User-Agent` header for your requests as per SEC guidance. For client-side `fetch` requests originating from a browser, direct control over the `User-Agent` header is typically not allowed. The provided `index.html` uses a CORS proxy (`https://api.allorigins.win/raw?url=`) to bypass CORS restrictions. If you are deploying this application, ensure your proxy or server-side component (if you adapt this to a full-stack solution) correctly sets the `User-Agent` for requests to the SEC.

## Technologies

*   **HTML5**: Structure
*   **Tailwind CSS**: Styling
*   **JavaScript (ES6+)**: Dynamic content and API interaction
